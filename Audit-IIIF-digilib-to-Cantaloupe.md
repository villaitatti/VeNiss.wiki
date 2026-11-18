> **Status (2026-11-18):** historical. Cantaloupe is live in production and now reads from MinIO (`S3Source`, bucket `veniss-images`) instead of the filesystem folder described below. The live definition is in `/home/ubuntu/veniss/docker-compose.yml`. The list of fixes Cantaloupe needs (Java2D, `LANG=C.UTF-8`, `MAX_SCALE=0`, format conversions) is still valid.

# Audit: IIIF image server — Digilib → Cantaloupe

**Date:** 2026-10-23
**Scope:** The IIIF image server behind `https://veniss.net/proxy/IIIF/…`, the existing
runbook in `deploy/cantaloupe/`, and what a switch costs.
**Method:** Read-only checks on production plus a throwaway Cantaloupe container
(`uclalibrary/cantaloupe:5.0.7-2`, images mounted read-only, no host port, never wired
into Traefik, removed after the test). Timings are uncached and measured from the host.

---

## Verdict

- **Effort:** about one working day: half a day to stand it up and switch, half a day
  to verify and clean up. No Java build and no template changes.
- **Digilib is not broken today.** The main premise of `deploy/cantaloupe/README.md`
  ("Digilib 2.9.1 has no TIFF reader") no longer holds. Production runs **digilib
  2.13.0** and serves **all 140 TIFFs**.
- **Switching alone won't make images faster.** On large flat JPEGs, Cantaloupe was
  as slow as digilib or slower. Speed comes from converting large images to **pyramidal
  TIFF**. With that, Cantaloupe is 10–80× faster (see F5).
- **The real reason to switch is the MinIO plan.** Digilib can only read a local
  filesystem. Cantaloupe has an `S3Source` (see `AUDIT_MINIO_S3_IMAGE_STORAGE.md`).
  Cantaloupe also adds a derivative cache, IIIF 3, and matches upstream RS 4.

---

## Current state (evidence)

| Item | Value |
|---|---|
| Image server | `robcast/digilib:latest` (unpinned), runs **digilib 2.13.0**, 3 GB limit, ~755 MB used |
| Public route | Traefik router `digilib` matches `Host(veniss.net) && PathPrefix(/proxy/IIIF/)`, **priority 100**, rewrites to `/digilib/Scaler/IIIF/$1` |
| RS proxy | RS default `config.proxy.IIIF.targetUri=http://digilib:8080/digilib/Scaler/IIIF`. Traefik answers first, so **browsers never hit the RS proxy** |
| Image store | `veniss/researchspace/data/images/file`, flat, **2,274 files, 18 GB** |
| Stored data | No literal or IRI in Blazegraph contains `/proxy/IIIF` or `digilib`. URLs are built only in templates and `ui.prop`, so stored data is unaffected by a switch |

**Image census** (Pillow, 2,245 readable files):

| Pixels | Files |
|---|---|
| < 10 MP | 1,062 |
| 10–50 MP | 1,031 |
| 50–100 MP | 97 |
| ≥ 100 MP | **55** (largest 41,594 × 9,976 = 415 MP) |

Formats: JPEG 1,631 · PNG 370 · TIFF 144 · MPO 96 · WebP 3 · AVIF 1 · **29 HEIC files
named `.jpeg`** (iPhone photos). Overall, 46 files named `.jpg/.jpeg` aren't JPEGs, and
50 JPEGs are progressive.

---

## Findings

### F1 — Digilib serves TIFF today
I requested a 640 px thumbnail of every `.tif/.tiff` from the origin, bypassing
Cloudflare: **140/140 returned 200**, the slowest in 2.8 s (a 62 MB orthophoto).
"TIFFs don't render" is no longer a reason to migrate. TIFFs that still fail in the UI
are a data problem (the filename resolves to an IRI; see `audit/2026-06-15`).

### F2 — Digilib handles large images reasonably
All 55 images ≥ 100 MP: thumbnail **median 1.3 s** (min 0.2, max 14.5); 256 px
deep-zoom tile **median 0.19 s** (max 4.1). The one outlier is the 415 MP Lido
drawing, which is the only **progressive** JPEG among the 55. A progressive JPEG can't
be partially decoded: GDAL reported it needs about 2.5 GB just for libjpeg.

### F3 — Cantaloupe cannot read HEIC or WebP (regression risk)
| File | digilib | Cantaloupe 5.0.7 |
|---|---|---|
| `…_IMG_8606.jpeg` (really HEIC) | 200 | **501** |
| `…_IN_Logo_claim2024.webp` | 200 | **501** |
| TIFF (`RAF_1945_…tif`) | 200 (0.6 s) | 200 (0.29 s) |
| 415 MP progressive JPEG, thumbnail | 200 (14.5 s) | 200 (**32.8 s**) |

Cantaloupe 5 dropped ImageMagick and GraphicsMagick support, so it has no HEIC or WebP
reader. **Before switching, convert the 29 HEIC, 3 WebP and 1 AVIF files to JPEG
(keeping the same filenames)**, or they'll break on the site.

### F4 — The existing runbook would not work as written
`deploy/cantaloupe/README.md` and `docker-compose.snippet.yml` have these defects:
1. **Wrong lever.** The runbook says to uncomment `config.proxy.IIIF.targetUri` in
   `config/proxy.prop`. Traefik sends `/proxy/IIIF/*` straight to digilib, so this
   change does nothing for browsers. The Traefik router has to move.
2. **Wrong mount path.** The snippet mounts `./runtime-data/images/file`; the real
   path is `./researchspace/data/images/file`.
3. **Wrong `@id` in info.json.** Tested with `X-Forwarded-Proto/Host/Port/Path`
   headers, Cantaloupe returns
   `https://veniss.net/proxy/IIIF/iiif/2/<id>`. It always appends `/iiif/2/`. Viewers
   then request tiles under `/proxy/IIIF/iiif/2/<id>/…`, so the Traefik rewrite has to
   accept both forms (see Plan step 3). Digilib returns `https://veniss.net/proxy/IIIF/<id>`.
4. **Config mechanism.** The UCLA image builds its config from `CANTALOUPE_*`
   environment variables (template `/etc/cantaloupe/cantaloupe.properties.tmpl`).
   Mounting the properties file at `/etc/cantaloupe/cantaloupe.properties` collides
   with that generator. Use environment variables.
5. **Unbounded cache.** `FilesystemCache` with a 30-day TTL and no cleanup worker will
   keep growing. It needs `cache.server.worker.enabled=true` and either a disk quota or
   a dedicated volume.
6. **Processor choice.** The snippet uses Java2d for everything. The image ships
   `libturbojpeg`, so use `TurboJpegProcessor` for JPEG.

### F5 — Pyramidal TIFF is where the speed comes from
Test image: 376 MP baseline JPEG (`…Cartografia_del_Lido…dis.63…jpg`, 69 MB), and the
same image converted to a tiled (512 px), JPEG-q90, 6-level pyramidal TIFF (109 MB,
converted in 33 s). All requests uncached:

| Request | digilib, JPEG | Cantaloupe, JPEG | **Cantaloupe, pyramidal TIFF** |
|---|---|---|---|
| thumbnail `!640,480` | 2.58 s | 3.01 s | **0.17 s** |
| tile at origin, 256 px | 0.39 s | 1.76 s | **0.02 s** |
| tile mid-image, 512 px | 2.16 s | 1.57 s | **0.04 s** |
| `!2000,2000` | 3.31 s | 2.72 s | **0.28 s** |

**Trade-off:** the pyramid file is about **1.6× larger** than the source JPEG. Only
convert images above a threshold (≥ 50 MP, about 150 files). Keep the original as the
download/master copy, ideally in MinIO.

### F6 — Minor
- Digilib logs show `NullPointerException … ImageSize … size is null` (4×) and many
  requests for `…jpeg(1)` / `…jpg(1)` that don't exist. Some template or data value
  appends `(1)`. This is worth its own look and isn't related to the switch.
- `robcast/digilib:latest` is unpinned. Pin it while digilib remains the rollback target.

---

## Plan (ordered)

1. **Pre-clean the formats** (F3): convert 29 HEIC, 3 WebP and 1 AVIF to JPEG in place
   (same filename, real JPEG content). Back up the originals first.
2. **Add the service** to `veniss/docker-compose.yml`, on the default network
   (`veniss-network`):
   ```yaml
   cantaloupe:
     image: uclalibrary/cantaloupe:5.0.7-2      # pin; checked 2026-10-23
     restart: always
     mem_limit: 4g
     environment:
       CANTALOUPE_ENDPOINT_IIIF_2_ENABLED: "true"
       CANTALOUPE_ENDPOINT_IIIF_3_ENABLED: "true"
       CANTALOUPE_SOURCE_STATIC: FilesystemSource
       CANTALOUPE_FILESYSTEMSOURCE_BASICLOOKUPSTRATEGY_PATH_PREFIX: /imageroot/
       CANTALOUPE_PROCESSOR_SELECTION_STRATEGY: ManualSelectionStrategy
       CANTALOUPE_MANUAL_PROCESSOR_JPG: TurboJpegProcessor
       CANTALOUPE_MANUAL_PROCESSOR_TIF: Java2dProcessor
       CANTALOUPE_PROCESSOR_FALLBACK: Java2dProcessor
       CANTALOUPE_MAX_PIXELS: "0"
       CANTALOUPE_CACHE_SERVER_DERIVATIVE_ENABLED: "true"
       CANTALOUPE_CACHE_SERVER_DERIVATIVE: FilesystemCache
       CANTALOUPE_CACHE_SERVER_DERIVATIVE_TTL_SECONDS: "2592000"
       CANTALOUPE_CACHE_SERVER_INFO_ENABLED: "true"
       CANTALOUPE_CACHE_SERVER_WORKER_ENABLED: "true"
       CANTALOUPE_FILESYSTEMCACHE_PATHNAME: /var/cache/cantaloupe
     volumes:
       - ./researchspace/data/images/file:/imageroot:ro
       - cantaloupe-cache:/var/cache/cantaloupe
   ```
3. **Move the Traefik labels** from `digilib` to `cantaloupe`. Use a single regex that
   accepts both the template form and the `@id` form (F4.3), and pass the public base
   path through:
   ```yaml
   - "traefik.enable=true"
   - "traefik.http.routers.iiif.rule=Host(`veniss.net`) && PathPrefix(`/proxy/IIIF/`)"
   - "traefik.http.routers.iiif.entrypoints=websecure"
   - "traefik.http.routers.iiif.priority=100"
   - "traefik.http.routers.iiif.tls.certresolver=cloudflareresolver"
   - "traefik.http.routers.iiif.middlewares=iiif-rewrite,iiif-fwd,iiif-cache"
   - "traefik.http.middlewares.iiif-rewrite.replacepathregex.regex=^/proxy/IIIF/(?:iiif/2/)?(.*)"
   - "traefik.http.middlewares.iiif-rewrite.replacepathregex.replacement=/iiif/2/$1"
   - "traefik.http.middlewares.iiif-fwd.headers.customrequestheaders.X-Forwarded-Path=/proxy/IIIF"
   - "traefik.http.middlewares.iiif-fwd.headers.customrequestheaders.X-Forwarded-Port=443"
   - "traefik.http.middlewares.iiif-cache.headers.customResponseHeaders.Cache-Control=public, max-age=86400"
   - "traefik.http.services.iiif.loadbalancer.server.port=8182"
   ```
   Also set `config.proxy.IIIF.targetUri=http://cantaloupe:8182/iiif/2` in
   `config/proxy.prop` so server-side RS calls agree.
4. **Verify** through `https://veniss.net`: a JPEG thumbnail, a TIFF thumbnail,
   `info.json` (`@id` = `https://veniss.net/proxy/IIIF/iiif/2/<id>`), deep zoom in the
   Preview modal and Mirador/side-by-side, and the `List_Sources` and `Map` templates.
   Purge the Cloudflare cache for `/proxy/IIIF/*` afterwards, because cached
   `info.json` files still contain digilib's ids.
5. **Rollback:** put the labels back on `digilib`. Keep digilib running, pinned, for
   two weeks.
6. **Then:** convert images ≥ 50 MP to pyramidal TIFF (F5) as a batch job. That is
   when the speed gain arrives.

## Open items
- [ ] Check that annotation and region features (`rs-iiif-*`, Mirador) accept the
      `/iiif/2/` `@id` form.
- [ ] Decide the pyramidal TIFF threshold and quality (≥ 50 MP, q90 suggested).
- [ ] Find the source of the `(1)` suffixed requests (F6).

---

## Addendum — 2026-11-09: full-collection test

**Method:** every file in the image folder (2,310 by then) was thumbnailed
(`!640,480`) through a throwaway `uclalibrary/cantaloupe:5.0.7-2` container (`--network
none`, images read-only, removed afterwards) using the processor settings from the
plan. Then each failure was re-tested with candidate fixes.

**First pass:** 2,157 × 200, **71 × 403, 49 × 500, 33 × 501**. Three problems were
not in the original findings:

- **F7 — No upscaling (403, 71 files).** Cantaloupe's default `max_scale = 1.0` rejects
  `!640,480` for any image smaller than that. Digilib upscales; for example, a 428×149
  logo comes back at 640×223. Fix: `CANTALOUPE_MAX_SCALE=0`.
- **F8 — Non-ASCII filenames (500, 48 files).** The image runs Java with
  `sun.jnu.encoding=ANSI_X3.4-1968`, so it can't open names such as `NicoloÌ_…` or
  `SanitaÌ_…`. Fix: `LANG=C.UTF-8` / `LC_ALL=C.UTF-8`, which gives `sun.jnu.encoding=UTF-8`.
- **F9 — Gray+alpha PNG (500, 1 file).** `2535285908372903580_img.png` (8-bit LA)
  throws `ArrayIndexOutOfBoundsException` in Java2dProcessor. Fix: rewrite it as an
  RGBA PNG.

**With the fixes:** all 119 failures from F7–F9 return 200. The 33 HEIC/AVIF/WebP
files (F3) plus the F9 PNG were converted on copies and all returned 200 afterwards.
The result is **2,310 / 2,310** expected after step 1 of the runbook. Uncached thumbnail
time was median 0.15 s, p95 1.1 s, max 5.9 s.

**Also confirmed:**
- 21 files have a misleading extension (`.jpg`/`.jpeg` that are PNG or TIFF, `.tif`
  that are JPEG, a `.png` that is WebP). Cantaloupe detects the format from the
  contents, so these are fine unless the format itself is unsupported.
- The IIIF 3 `info.json` id is `…/proxy/IIIF/iiif/3/<id>`, so the Traefik routing
  must accept `/iiif/3/` as well as `/iiif/2/`.
- `robcast/digilib` has no `2.13.0` tag. Pin it by digest instead.

**F4 is resolved in `deploy/cantaloupe/`.** The runbook, compose snippet, converter
and smoke test were rewritten. Cutover and rollback are now two `.env` switches
(`IIIF_CANTALOUPE_PREFIX`, `IIIF_DIGILIB_PUBLIC`), with a staging path at
`/proxy/IIIF-next`. The old `cantaloupe.properties` was removed, because the UCLA
image builds its configuration from environment variables.

**Open items, updated:**
- [ ] The `/iiif/2/` id form in `rs-iiif-side-by-side` / `rs-iiif-overlay`: test on
      staging (runbook step 3).
- [ ] New uploads can reintroduce HEIC/WebP. Schedule the converter (runbook step 7),
      or transcode on upload.
- [ ] Pyramidal TIFF threshold (≥ 50 MP, q90 suggested), and where pyramids live.
- [ ] Source of the `(1)` suffixed requests (F6).

### Addendum 2 — 2026-11-09 (afternoon): deep zoom on large JPEGs

Reported in the cookie-routed browser test: the map on
`https://veniss.net/resource/source/6c583cbb-3cd3-44e7-8953-247ac23ec356` (filename
`3943266958219030722_1570_Andrea_Fisaro-…_barcode0124681.jpg`, 21,591 × 9,331 =
201 MP baseline JPEG) did not load. Single requests worked, but the viewer's tile
burst did not.

- **F10 — TurboJPEG runs out of memory on deep zoom.** The test container logged 94
  `OutOfMemoryError: Java heap space`. TurboJpegProcessor can't decode just part of
  a JPEG; each tile allocates ~240 MB of heap. Replaying 36 tiles at once (scale
  factors 1/2/4, as OpenSeadragon does) gave **TurboJPEG 2/36 OK**, while
  **Java2dProcessor gave 36/36 OK, 2.8 s, 0.6 GB**. Fix: `CANTALOUPE_MANUAL_PROCESSOR_JPG=Java2dProcessor`.
  This supersedes F4.6. Trade-off: the largest JPEG thumbnails take ~2.6 s instead of
  ~1.3 s, uncached.
- **F11 — Progressive JPEG under Java2D.** The 415 MP progressive drawing takes 160 s
  per thumbnail, because a progressive file can't be decoded region by region. Fix: a
  lossless `jpegtran -copy all` rewrite to baseline (DCT coefficients unchanged). After
  it: thumbnail 5.3 s, 36/36 burst OK. **53 files** (Pillow count).
- **F12 — JPEGs Java's reader rejects.** A full Java2D sweep found 8 files answering
  501 "Unsupported source format": 3 Fuji S2 Pro JPEGs and 5 MPO camera files.
  TurboJPEG had served them. No marker rule separates them from working files, so
  the converter now asks Cantaloupe (`--probe-url`, `info.json` per JPEG). A lossless
  `jpegtran -copy all` rewrite fixes all 8.

**Verification:** the converter was run end to end on copies of all 95 flagged files
(33 HEIC/WebP/AVIF, 1 gray+alpha PNG, 53 progressive, 8 rejected). Result: 95/95
thumbnails OK (max 4.7 s); 36/36 burst on the converted 415 MP file; no OOM. All 61
`jpegtran` rewrites were pixel-identical to their originals. Full Java2D sweep of the
unconverted collection: 2,266 OK. Every failure is in the converter's list except one
transient 500 (`…SCHEDATA.jpeg`, under load from the progressive file), which returned 200 on retry. The live `cantaloupe-test` now runs Java2D,
and the 201 MP map's burst through `veniss.net` with the cookie returns 36/36.
