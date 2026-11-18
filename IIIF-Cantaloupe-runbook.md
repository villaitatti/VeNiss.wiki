> **Status (2026-11-18):** historical. Cantaloupe is live in production and now reads from MinIO (`S3Source`, bucket `veniss-images`) instead of the filesystem folder described below. The live definition is in `/home/ubuntu/veniss/docker-compose.yml`. The list of fixes Cantaloupe needs (Java2D, `LANG=C.UTF-8`, `MAX_SCALE=0`, format conversions) is still valid.

# IIIF server migration: digilib → Cantaloupe

Runbook, last checked **2026-11-09** against production. Background and timings
are in `audit/2026-10-23/AUDIT_IIIF_DIGILIB_TO_CANTALOUPE.md`; the 2026-11-09
addendum there explains the new findings this runbook accounts for.

| File | Purpose |
|---|---|
| `docker-compose.snippet.yml` | `cantaloupe` service, Traefik labels, and the two `digilib` edits |
| `convert-unsupported-formats.py` | Rewrites the 95 files Cantaloupe can't serve well; keeps filenames |
| `verify-iiif.sh` | Smoke test for a public IIIF prefix (`--all` checks every file) |
| `test-container.sh` | Throwaway Cantaloupe, routed only for browsers with a test cookie |

## How images work today

- **Upload:** ResearchSpace writes each file into
  `/home/ubuntu/veniss/researchspace/data/images/file/` as `<random-long>_<original name>`.
  The folder is flat (2,310 files, 19 GB on 2026-11-09).
- **Data:** Blazegraph stores only that bare filename, in `rso:PX_has_file_name`.
  No triple contains `/proxy/IIIF` or `digilib`, so **no data changes are needed**.
- **URLs:** they're built at display time as `/proxy/IIIF/<filename>/…`, in
  `config/ui.prop` (`preferredThumbnails`) and the templates (`IIIFConfig.html`,
  `ResourcePreview`, `ResourceContent`, `ItemCardMedia`, `ThinkingFrames`,
  `List_Sources`, `Map`). Only standard IIIF Image API syntax is used, so **no template
  changes are needed**.
- **Serving:** the Traefik router `digilib` (priority 100) catches
  `veniss.net/proxy/IIIF/*` before ResearchSpace and rewrites it to
  `/digilib/Scaler/IIIF/*`. The ResearchSpace proxy (`config/proxy.prop`) is not
  on the browser's path.

## What has to be different under Cantaloupe

Each item was found by thumbnailing all 2,310 files through a test Cantaloupe
5.0.7. Every fix is already in the snippet or the script.

| Problem with default Cantaloupe | Files | Fix |
|---|---|---|
| HEIC (named `.jpeg`), AVIF, WebP: no reader → 501 | 33 | `convert-unsupported-formats.py` |
| Gray+alpha PNG crashes Java2D → 500 | 1 | `convert-unsupported-formats.py` |
| Deep zoom on big JPEGs → 500, `OutOfMemoryError` (TurboJPEG can't decode just part of a JPEG; ~240 MB per tile) | all ≥ ~100 MP | JPEG processor = **Java2D** in the snippet |
| Progressive JPEG under Java2D: whole image decoded per request (415 MP: 160 s) | 53 | converter: lossless `jpegtran` to baseline (identical pixels) |
| JPEGs Java's reader rejects → 501 "Unsupported source format" (Fuji S2 Pro, some MPO camera files) | 8 | converter with `--probe-url`: lossless `jpegtran` rewrite |
| Non-ASCII filenames → 500 (Java runs in an ASCII locale) | 48 | `LANG=C.UTF-8` in the snippet |
| Image smaller than the requested thumbnail → 403 (no upscaling) | 71 | `CANTALOUPE_MAX_SCALE=0` |
| `info.json` id is `…/proxy/IIIF/iiif/2/<id>` (digilib: `…/proxy/IIIF/<id>`) | all | second Traefik router for `/iiif/[23]/` |

With these fixes, all 2,310 files return a thumbnail: median 0.22 s uncached,
p95 1.2 s, max about 5 s. That was checked by a full sweep, plus an end-to-end run of
the converter on copies of all 95 files. Every lossless rewrite (61) was confirmed
pixel-identical. `jpegtran` may print "quantization tables are too coarse for
baseline JPEG" for 3 files; this is harmless.
Files with a wrong extension (`.jpg` that is really TIFF or PNG, etc.) are fine,
because Cantaloupe detects the format from the contents.

## Runbook

All commands run on the host as `ubuntu`, from `/home/ubuntu/veniss` unless noted.

### 1. Back up and convert the 95 files (digilib keeps working)

Digilib reads the converted files too, so this step is safe on its own. The probe
needs a Java2D Cantaloupe on `veniss-network`. Before cutover, start the test
container (`./test-container.sh up`) and probe `http://cantaloupe-test:8182/iiif/2`.
After cutover, probe `http://cantaloupe:8182/iiif/2`.

```bash
BK=/home/ubuntu/veniss-backups/iiif-convert-$(date +%F); mkdir -p "$BK"
PROBE=http://cantaloupe-test:8182/iiif/2
run() { docker run --rm --network veniss-network \
  -v /home/ubuntu/veniss/researchspace/data/images/file:/images \
  -v "$BK":/backup \
  -v /home/ubuntu/veniss-app/deploy/cantaloupe:/scripts:ro \
  python:3.12-slim sh -c 'apt-get update -qq >/dev/null && apt-get install -y -qq libjpeg-turbo-progs >/dev/null 2>&1 && pip install -q --disable-pip-version-check --root-user-action=ignore "pillow>=11.3" pillow-heif >/dev/null 2>&1 && python /scripts/convert-unsupported-formats.py /images --probe-url '"$PROBE $*"; }

run                                     # dry run: expect "95 file(s) Cantaloupe cannot serve"
run --apply --backup-dir /backup        # originals go to $BK, log in $BK/manifest.csv
run                                     # expect "0 file(s)"
```

Spot-check a few converted files on the live site (still digilib), e.g.
`https://veniss.net/proxy/IIIF/8136165918210550579_IMG_8606.jpeg/full/!640,480/0/default.jpg`.

### 2. Add Cantaloupe in staging mode (digilib stays live)

1. Back up the compose file: `cp docker-compose.yml docker-compose.yml.pre-cantaloupe`.
2. Paste the snippet into `docker-compose.yml`: the `cantaloupe` service, the
   `traefik.enable=${IIIF_DIGILIB_PUBLIC:-true}` line on `digilib`, and the top-level
   `volumes:`.
3. Add to `.env`:
   ```
   CANTALOUPE_MEMORY=6g
   IIIF_CANTALOUPE_PREFIX=/proxy/IIIF-next
   IIIF_DIGILIB_PUBLIC=true
   DIGILIB_IMAGE=robcast/digilib@sha256:b6a9a37a8ff24392e3db3e67030b578f15d1d90746b00152e372aa4e01d2c290
   ```
4. Check the resolved config, then start only the new service:
   ```bash
   docker compose config -q && docker compose up -d cantaloupe
   docker compose ps cantaloupe     # wait for "healthy"
   ```

Cantaloupe now answers at `https://veniss.net/proxy/IIIF-next/…`. Nothing on the
site uses that path, so users are unaffected. (Memory: limits now add up to 39 GB
on a 31 GB host, but actual use is about 9 GB. Watch `docker stats` during step 3.)

### 3. Test staging

```bash
/home/ubuntu/veniss-app/deploy/cantaloupe/verify-iiif.sh https://veniss.net/proxy/IIIF-next
/home/ubuntu/veniss-app/deploy/cantaloupe/verify-iiif.sh https://veniss.net/proxy/IIIF-next --all   # ~15 min
```

Expect `0 failure(s)`. To check the viewers inside real ResearchSpace pages, use the
cookie-routed test container below.

### Test inside ResearchSpace, for one browser only (any time)

`test-container.sh up` starts a throwaway `cantaloupe-test` on `veniss-network`. Its
Traefik routers (priority 120/130) take `/proxy/IIIF/*` **only for requests that carry
the cookie `iiif_backend=cantaloupe`**. Everyone else stays on digilib. No compose or
`.env` changes are made, and `test-container.sh down` removes everything. Cloudflare
doesn't cache `/proxy/IIIF` (`cf-cache-status: DYNAMIC`), so test responses never
reach other users.

```bash
/home/ubuntu/veniss-app/deploy/cantaloupe/test-container.sh up
IIIF_COOKIE=iiif_backend=cantaloupe /home/ubuntu/veniss-app/deploy/cantaloupe/verify-iiif.sh https://veniss.net/proxy/IIIF
/home/ubuntu/veniss-app/deploy/cantaloupe/test-container.sh down
```

In the browser, open the DevTools console on `https://veniss.net` and run
`document.cookie = "iiif_backend=cantaloupe; path=/; max-age=86400; secure"`.
Tick **Disable cache** in the Network tab, then reload. Responses from Cantaloupe carry
`X-IIIF-Backend: cantaloupe`, and `info.json` ids contain `/iiif/2/`. Go through the
checklist in step 5. To switch back, run
`document.cookie = "iiif_backend=; path=/; max-age=0"`.
Until step 1 has run, 42 unconverted files fail here (501/500), as expected: 33
HEIC/WebP/AVIF, 1 gray+alpha PNG, and 8 rejected JPEGs. The 53 progressive JPEGs are
slow; the 415 MP one can take minutes per request.

### 4. Cut over

In `.env`:
```
IIIF_CANTALOUPE_PREFIX=/proxy/IIIF
IIIF_DIGILIB_PUBLIC=false
```
In `docker-compose.yml`, change `researchspace` → `depends_on` from `digilib` to
`cantaloupe`. This is only start order and doesn't restart ResearchSpace.
```bash
docker compose config -q && docker compose up -d cantaloupe digilib
```
Only those two containers are recreated, which takes about 30 s. Digilib keeps running
without a public route.

### 5. Verify production

```bash
/home/ubuntu/veniss-app/deploy/cantaloupe/verify-iiif.sh https://veniss.net/proxy/IIIF
```
In the browser, check:
- Thumbnails on search, lists (`List_Sources`), and map popups (`Map`).
- The Preview modal (hero image + "More images").
- Deep zoom, and the side-by-side and overlay actions (`rs-iiif-side-by-side`, `rs-iiif-overlay`).
- A new upload: a JPEG, and a TIFF.

No Cloudflare purge is needed: `/proxy/IIIF` isn't cached at the edge
(`cf-cache-status: DYNAMIC`, checked 2026-11-09). Browsers may still hold digilib
responses for up to 24 h (`max-age=86400`). That's harmless, because old-style ids
(`/proxy/IIIF/<id>`) still work: router A maps them to `/iiif/2/`.

### 6. Align the ResearchSpace proxy (optional; via PR)

Uncomment `config.proxy.IIIF.targetUri` and `preserveHost` in `config/proxy.prop`,
then open a PR. Browsers never use this path, so it can wait for the next ResearchSpace restart.

### 7. After two stable weeks

- Remove the `digilib` service and its `.env` lines. Remove `IIIF_DIGILIB_PUBLIC`.
- Schedule the converter so new uploads don't reintroduce HEIC/WebP, progressive
  or rejected JPEGs. ResearchSpace stores uploads as-is. For example, a nightly cron
  entry running step 1's `run --apply --backup-dir /backup` with
  `PROBE=http://cantaloupe:8182/iiif/2`.

## Rollback (any time after step 4)

In `.env`, set `IIIF_DIGILIB_PUBLIC=true` and `IIIF_CANTALOUPE_PREFIX=/proxy/IIIF-next`,
then run `docker compose up -d cantaloupe digilib`. The converted images stay
converted; digilib serves them too. To also undo step 1, copy the files from the
backup folder back over.

## Later: speed (phase 2)

Switching alone doesn't make the large images faster; pyramidal TIFFs do (10–80×,
audit F5). That's a separate job. Technically a pyramid could replace the original
under the same name, because Cantaloupe ignores the extension (a `.jpg` that is a
TIFF serves fine). But it would replace the master download with a file about 1.6×
larger. Better options are a parallel `pyramids/` folder chosen by a Cantaloupe
delegate script, or the planned MinIO/S3 source (`audit/2026-10-23/AUDIT_MINIO_S3_IMAGE_STORAGE.md`).
