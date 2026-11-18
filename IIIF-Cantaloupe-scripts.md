> **Status (2026-11-18):** historical. Cantaloupe is live in production and now reads from MinIO (`S3Source`, bucket `veniss-images`) instead of the filesystem folder described below. The live definition is in `/home/ubuntu/veniss/docker-compose.yml`. The list of fixes Cantaloupe needs (Java2D, `LANG=C.UTF-8`, `MAX_SCALE=0`, format conversions) is still valid.


## convert-unsupported-formats.py

````python
#!/usr/bin/env python3
"""Rewrite in place the images Cantaloupe 5.0.7 cannot serve.

  * HEIC/HEIF, AVIF, WebP: no reader in Cantaloupe 5, answered with 501.
  * Gray+alpha PNG: Java2dProcessor crashes on it, answered with 500.
  * Progressive JPEG: Java2dProcessor (used for JPEG, see README) must decode the
    whole image for every tile; the 415 MP one takes 160 s per request.
  * JPEGs that Cantaloupe's Java JPEG reader rejects ("Unsupported source format",
    e.g. Fuji S2 Pro and some MPO camera files). There's no reliable marker rule,
    so these are only found with --probe-url, which asks a running Cantaloupe for
    each JPEG's info.json.

Digilib serves all of these, so they have to be rewritten before the switch.

Each file keeps its exact filename, because Blazegraph stores that name in
rso:PX_has_file_name and every IIIF URL is built from it. Only the bytes change.
Cantaloupe detects the format from the content, so it doesn't matter that a JPEG
is still called `.webp` or a PNG `.jpeg`.

  * Progressive or rejected JPEG -> rewritten by `jpegtran -copy all` as a baseline
                                 JPEG. This is lossless (same DCT coefficients,
                                 identical pixels, metadata kept; extra MPO frames
                                 are dropped).
  * Image with transparency   -> PNG
  * Anything else             -> JPEG, quality 92, ICC profile + EXIF kept
  * For re-encoded images, EXIF orientation is applied to the pixels (as phones expect).

Writes are atomic (temp file + rename in the same folder) and keep the original
owner, group and mode. Originals are copied to --backup-dir first. Running it
again only touches files that are still in an unsupported format.

Dependencies: Pillow >= 11.3 (AVIF), pillow-heif, and jpegtran (libjpeg-turbo-progs). Run it with the Docker
one-liner in README.md so nothing has to be installed on the host.

Usage:
  convert-unsupported-formats.py IMAGES_DIR                        # dry run
  convert-unsupported-formats.py IMAGES_DIR --apply --backup-dir B  # convert
  ... --probe-url http://cantaloupe-test:8182/iiif/2               # also ask Cantaloupe
"""
import argparse
import csv
import os
import shutil
import subprocess
import sys
import tempfile
import urllib.error
import urllib.parse
import urllib.request
from datetime import datetime, timezone

from PIL import Image, ImageOps

try:
    from pillow_heif import register_heif_opener

    register_heif_opener()
except ImportError:
    sys.exit("pillow-heif is required (pip install pillow-heif)")

UNSUPPORTED = {"HEIF", "AVIF", "WEBP"}
JPEG_QUALITY = 92

# Local, trusted archive scans go up to ~415 MP; don't treat them as bombs.
Image.MAX_IMAGE_PIXELS = None


def needs_conversion(im):
    """Return a reason string if Cantaloupe 5.0.7 can't serve this image."""
    if im.format in UNSUPPORTED:
        return im.format
    # Gray+alpha PNGs crash Java2dProcessor (ArrayIndexOutOfBoundsException).
    if im.format == "PNG" and im.mode in ("LA", "La"):
        return "PNG-LA"
    if im.format in ("JPEG", "MPO") and im.info.get("progressive"):
        return "PROGRESSIVE"
    return None


def has_alpha(img):
    if img.mode in ("RGBA", "LA", "PA"):
        return img.getchannel("A").getextrema()[0] < 255
    return img.mode == "P" and "transparency" in img.info


def replace_atomically(path, st, write):
    """Write via write(fileobj_path) to a temp file next to path, then rename."""
    fd, tmp = tempfile.mkstemp(prefix=".convert-", dir=os.path.dirname(path))
    os.close(fd)
    try:
        write(tmp)
        os.chown(tmp, st.st_uid, st.st_gid)
        os.chmod(tmp, st.st_mode & 0o7777)
        os.replace(tmp, path)
    except BaseException:
        if os.path.exists(tmp):
            os.unlink(tmp)
        raise


LOSSLESS = {"PROGRESSIVE": "JPEG-progressive", "JAVA-READ": "JPEG-rejected"}


def probe(base, name, cookie=None):
    """HTTP status of Cantaloupe's info.json for this file (0 = no answer)."""
    url = f"{base.rstrip('/')}/{urllib.parse.quote(name, safe='')}/info.json"
    req = urllib.request.Request(url, headers={"Cookie": cookie} if cookie else {})
    try:
        with urllib.request.urlopen(req, timeout=120) as resp:
            return resp.status
    except urllib.error.HTTPError as exc:
        return exc.code
    except Exception:  # noqa: BLE001 - timeouts, connection errors
        return 0


def lossless_rewrite(path, backup_dir, reason):
    st = os.stat(path)
    with Image.open(path) as im:
        size = im.size
    shutil.copy2(path, os.path.join(backup_dir, os.path.basename(path)))
    replace_atomically(path, st, lambda tmp: subprocess.run(
        ["jpegtran", "-copy", "all", "-optimize", "-outfile", tmp, path], check=True))
    return LOSSLESS[reason], "JPEG-baseline", size


def convert(path, backup_dir, reason=None):
    if reason in LOSSLESS:
        return lossless_rewrite(path, backup_dir, reason)
    st = os.stat(path)
    with Image.open(path) as src:
        src_format = src.format
        icc = src.info.get("icc_profile")
        exif = src.getexif()
        img = ImageOps.exif_transpose(src)  # applies + clears orientation
        img.load()

    if has_alpha(img):
        out_format, save_kwargs = "PNG", {"optimize": True}
        img = img.convert("RGBA")
    else:
        out_format = "JPEG"
        save_kwargs = {"quality": JPEG_QUALITY, "subsampling": 0}
        img = img.convert("RGB")
        if exif:
            exif.pop(0x0112, None)  # orientation already applied
            save_kwargs["exif"] = exif.tobytes()
    if icc:
        save_kwargs["icc_profile"] = icc

    shutil.copy2(path, os.path.join(backup_dir, os.path.basename(path)))

    replace_atomically(path, st, lambda tmp: img.save(tmp, out_format, **save_kwargs))
    return src_format, out_format, img.size


def main():
    ap = argparse.ArgumentParser(description=__doc__.split("\n\n")[0])
    ap.add_argument("images_dir")
    ap.add_argument("--apply", action="store_true", help="convert (default: dry run)")
    ap.add_argument("--backup-dir", help="where originals are copied (required with --apply)")
    ap.add_argument("--manifest", help="CSV log (default: <backup-dir>/manifest.csv)")
    ap.add_argument("--probe-url", help="Cantaloupe IIIF 2 base URL; JPEGs it rejects are rewritten losslessly")
    ap.add_argument("--probe-cookie", help="Cookie header for --probe-url (e.g. iiif_backend=cantaloupe)")
    args = ap.parse_args()

    if args.apply and not args.backup_dir:
        ap.error("--apply needs --backup-dir")
    if args.apply:
        os.makedirs(args.backup_dir, exist_ok=True)
        if not shutil.which("jpegtran"):
            sys.exit("jpegtran is required (apt-get install libjpeg-turbo-progs)")

    todo, unreadable, unfixable = [], [], []
    for name in sorted(os.listdir(args.images_dir)):
        path = os.path.join(args.images_dir, name)
        if name.startswith(".") or not os.path.isfile(path):
            continue
        try:
            with Image.open(path) as im:
                reason = needs_conversion(im)
                fmt = im.format
        except Exception as exc:  # noqa: BLE001 - report and continue
            unreadable.append((name, str(exc)))
            continue
        if not reason and args.probe_url:
            status = probe(args.probe_url, name, args.probe_cookie)
            if status != 200:
                if fmt in ("JPEG", "MPO"):
                    reason = "JAVA-READ"
                else:
                    unfixable.append((name, f"{fmt}, Cantaloupe answered {status}"))
        if reason:
            todo.append((name, reason))

    print(f"{len(todo)} file(s) Cantaloupe cannot serve")
    for name, fmt in todo:
        print(f"  {fmt:11} {name}")
    if unreadable:
        print(f"{len(unreadable)} file(s) Pillow cannot open (left untouched):")
        for name, err in unreadable:
            print(f"  {name}: {err}")
    if unfixable:
        print(f"{len(unfixable)} non-JPEG file(s) Cantaloupe rejects, no automatic fix:")
        for name, err in unfixable:
            print(f"  {name}: {err}")

    if not args.apply:
        if todo:
            print("\nDry run. Re-run with --apply --backup-dir DIR to convert.")
        return 0

    manifest = args.manifest or os.path.join(args.backup_dir, "manifest.csv")
    new_file = not os.path.exists(manifest)
    failures = 0
    with open(manifest, "a", newline="") as fh:
        log = csv.writer(fh)
        if new_file:
            log.writerow(["utc", "filename", "from", "to", "width", "height", "status"])
        for name, fmt in todo:
            now = datetime.now(timezone.utc).isoformat(timespec="seconds")
            try:
                src, dst, (w, h) = convert(os.path.join(args.images_dir, name), args.backup_dir, fmt)
                log.writerow([now, name, src, dst, w, h, "ok"])
                print(f"  ok    {src} -> {dst}  {name}")
            except Exception as exc:  # noqa: BLE001
                failures += 1
                log.writerow([now, name, fmt, "", "", "", f"error: {exc}"])
                print(f"  FAIL  {name}: {exc}")
    print(f"\nConverted {len(todo) - failures}/{len(todo)}. Log: {manifest}")
    return 1 if failures else 0


if __name__ == "__main__":
    sys.exit(main())
````

## verify-iiif.sh

````bash
#!/usr/bin/env bash
# Smoke-test a public IIIF prefix on veniss.net.
#
#   verify-iiif.sh https://veniss.net/proxy/IIIF-next          # staging
#   verify-iiif.sh https://veniss.net/proxy/IIIF               # after cutover
#   verify-iiif.sh https://veniss.net/proxy/IIIF-next --all    # every file (~15 min)
#
# The sample set covers each failure class found on 2026-11-09: TIFF, PNG,
# non-ASCII filenames, images smaller than 640x480 (upscaling), files with a
# misleading extension, an ex-HEIC, the ex-gray+alpha PNG, the 415 MP
# progressive JPEG, and both id forms (template URL and info.json @id).
# --all also thumbnails every file in the images folder.
# IIIF_COOKIE=name=value sends a cookie (for the cookie-routed test container).
# Exit code = number of failures.
set -u
BASE="${1:?usage: $0 <base-url> [--all]}"; BASE="${BASE%/}"
ALL="${2:-}"
IMAGES_DIR="${IMAGES_DIR:-/home/ubuntu/veniss/researchspace/data/images/file}"
fail=0

enc() { python3 -c 'import sys,urllib.parse;print(urllib.parse.quote(sys.argv[1],safe=""))' "$1"; }

check() { # label url expected-content-type-prefix
  local out code ctype t
  out=$(curl -s${IIIF_COOKIE:+ -b "$IIIF_COOKIE"} -o /dev/null -m 120 -w '%{http_code}|%{content_type}|%{time_total}' "$2")
  IFS='|' read -r code ctype t <<<"$out"
  if [[ "$code" == 200 && "$ctype" == "$3"* ]]; then
    printf '  ok    %-28s %6.2fs\n' "$1" "$t"
  elif [[ "$code" == 200 && -z "$ctype" ]]; then  # digilib omits it for some sources
    printf '  ok    %-28s %6.2fs  (no Content-Type)\n' "$1" "$t"
  else
    printf '  FAIL  %-28s %s %s  %s\n' "$1" "$code" "$ctype" "$2"; fail=$((fail+1))
  fi
}

SAMPLES=(
  "jpeg|1006382408548224825_DSC_8503.JPG"
  "tiff|1061322438504591090_RAF_1945_51_4212_3041.tif"
  "png|1004610130692699691_Screenshot_2026-05-08_alle_11.32.17.png"
  "non-ascii name|4125224249146123912_NicoloÌ_Contarini.jpg"
  "small (upscale)|378517280833288611_IN_Logo_claim2024.webp"
  ".jpg that is TIFF|5412528751056711818_6621322092004073420_1777_Antonio_Visentini.jpg"
  ".jpeg that is PNG|2759216273715112066_1918_Alinari_San_Servolo_Alinari_Archives-album_collection-Florence.jpeg"
  "ex-HEIC|8136165918210550579_IMG_8606.jpeg"
  "ex gray+alpha PNG|2535285908372903580_img.png"
)

echo "== $BASE"
for s in "${SAMPLES[@]}"; do
  label="${s%%|*}"; id=$(enc "${s#*|}")
  check "$label thumb"  "$BASE/$id/full/!640,480/0/default.jpg" image/jpeg
done

# info.json: @id must be a public URL under BASE, and the @id form must serve tiles.
id=$(enc "1061322438504591090_RAF_1945_51_4212_3041.tif")
info=$(curl -s${IIIF_COOKIE:+ -b "$IIIF_COOKIE"} -m 60 "$BASE/$id/info.json")
atid=$(printf '%s' "$info" | python3 -c 'import sys,json;d=json.load(sys.stdin);print(d.get("@id") or d.get("id"))' 2>/dev/null)
if [[ "$atid" == "$BASE/"* ]]; then
  printf '  ok    %-28s %s\n' "info.json @id" "$atid"
  check "tile via @id (v2)" "$atid/0,0,512,512/256,/0/default.jpg" image/jpeg
else
  printf '  FAIL  %-28s got "%s"\n' "info.json @id" "$atid"; fail=$((fail+1))
fi
check "info.json v3" "$BASE/iiif/3/$id/info.json" application/
check "tile v3"      "$BASE/iiif/3/$id/0,0,512,512/256,/0/default.jpg" image/jpeg
check "cache header" "$BASE/$id/full/!400,400/0/default.jpg" image/jpeg
curl -sI${IIIF_COOKIE:+ -b "$IIIF_COOKIE"} "$BASE/$id/full/!400,400/0/default.jpg" | grep -qi '^cache-control:.*max-age' \
  || { echo "  FAIL  Cache-Control header missing"; fail=$((fail+1)); }

big=$(enc "$(ls "$IMAGES_DIR" | grep -m1 'Cartografia_del_Lido' || true)")
[[ -n "$big" ]] && check "very large JPEG thumb" "$BASE/$big/full/!640,480/0/default.jpg" image/jpeg

if [[ "$ALL" == "--all" ]]; then
  echo "== every file in $IMAGES_DIR (3 parallel)"
  export BASE IIIF_COOKIE="${IIIF_COOKIE:-}"
  res=$(ls "$IMAGES_DIR" | xargs -P 3 -I{} bash -c '
      id=$(python3 -c "import sys,urllib.parse;print(urllib.parse.quote(sys.argv[1],safe=\"\"))" "$1")
      c=$(curl -s${IIIF_COOKIE:+ -b "$IIIF_COOKIE"} -o /dev/null -m 180 -w "%{http_code}" "$BASE/$id/full/!640,480/0/default.jpg")
      [ "$c" = 200 ] || printf "%s\t%s\n" "$c" "$1"' _ {})
  n=$(printf '%s' "$res" | grep -c . || true)
  echo "  $(ls "$IMAGES_DIR" | wc -l) files, $n failed"
  [[ -n "$res" ]] && printf '%s\n' "$res" | sed 's/^/  FAIL  /'
  fail=$((fail+n))
fi

echo "== $fail failure(s)"
exit "$fail"
````

## test-container.sh

````bash
#!/usr/bin/env bash
# Temporary Cantaloupe wired into the live site for testing.
#
#   test-container.sh up     start `cantaloupe-test` on veniss-network
#   test-container.sh down   remove it (no other trace is left)
#   test-container.sh status
#   test-container.sh restart   recreate (picks up CANTALOUPE_MEMORY / HEAP_PERCENTAGE)
#
# Routing (Traefik, from container labels; no compose or .env changes):
#   * Browsers WITH the cookie  iiif_backend=cantaloupe  -> Cantaloupe, on the
#     normal /proxy/IIIF/... URLs, so ResearchSpace pages work unchanged.
#   * Everyone else -> digilib, as before.
# Cloudflare doesn't cache /proxy/IIIF (cf-cache-status: DYNAMIC), so tester
# responses never reach other users.
#
# In the browser (DevTools console on https://veniss.net):
#   document.cookie = "iiif_backend=cantaloupe; path=/; max-age=86400; secure"   // on
#   document.cookie = "iiif_backend=; path=/; max-age=0"                          // off
# Tick "Disable cache" in DevTools: thumbnails are cached in the browser for 24 h.
# Each Cantaloupe response carries "X-IIIF-Backend: cantaloupe".
#
# Smoke test from the host:
#   IIIF_COOKIE=iiif_backend=cantaloupe ./verify-iiif.sh https://veniss.net/proxy/IIIF
set -euo pipefail
NAME=cantaloupe-test
IMAGES=/home/ubuntu/veniss/researchspace/data/images/file
COOKIE_RE='(^|;\s*)iiif_backend=cantaloupe(;|$)'
MEM="${CANTALOUPE_MEMORY:-6g}"        # container limit
HEAP="${HEAP_PERCENTAGE:-60}"         # Java heap, % of the limit (6g -> ~3.6 GB)

up() {
  if docker ps -a --format '{{.Names}}' | grep -qx "$NAME"; then
    echo "$NAME already exists; run '$0 down' first"; exit 1
  fi
  docker run -d --name "$NAME" --network veniss-network --restart no \
    --memory "$MEM" --memory-swap "$MEM" --memory-reservation "$MEM" \
    -v "$IMAGES":/imageroot:ro \
    -e LANG=C.UTF-8 -e LC_ALL=C.UTF-8 -e HEAP_PERCENTAGE="$HEAP" \
    -e CANTALOUPE_ENDPOINT_IIIF_2_ENABLED=true \
    -e CANTALOUPE_ENDPOINT_IIIF_3_ENABLED=true \
    -e CANTALOUPE_SOURCE_STATIC=FilesystemSource \
    -e CANTALOUPE_FILESYSTEMSOURCE_LOOKUP_STRATEGY=BasicLookupStrategy \
    -e CANTALOUPE_FILESYSTEMSOURCE_BASICLOOKUPSTRATEGY_PATH_PREFIX=/imageroot/ \
    -e CANTALOUPE_PROCESSOR_SELECTION_STRATEGY=ManualSelectionStrategy \
    -e CANTALOUPE_MANUAL_PROCESSOR_JPG=Java2dProcessor \
    -e CANTALOUPE_MANUAL_PROCESSOR_TIF=Java2dProcessor \
    -e CANTALOUPE_PROCESSOR_FALLBACK=Java2dProcessor \
    -e CANTALOUPE_MAX_PIXELS=0 -e CANTALOUPE_MAX_SCALE=0 \
    -e CANTALOUPE_CACHE_SERVER_DERIVATIVE_ENABLED=true \
    -e CANTALOUPE_CACHE_SERVER_DERIVATIVE=FilesystemCache \
    -e CANTALOUPE_CACHE_SERVER_INFO_ENABLED=true \
    -e CANTALOUPE_FILESYSTEMCACHE_PATHNAME=/var/cache/cantaloupe \
    -e CANTALOUPE_LOG_APPLICATION_LEVEL=warn \
    --health-cmd 'curl -fsS -o /dev/null http://localhost:8182/iiif/2' \
    --health-interval 30s --health-start-period 40s \
    --label traefik.enable=true \
    --label traefik.http.services.iiiftest.loadbalancer.server.port=8182 \
    --label "traefik.http.routers.iiiftest.rule=Host(\`veniss.net\`) && PathPrefix(\`/proxy/IIIF/\`) && HeaderRegexp(\`Cookie\`, \`$COOKIE_RE\`)" \
    --label traefik.http.routers.iiiftest.priority=120 \
    --label traefik.http.routers.iiiftest.entrypoints=websecure \
    --label traefik.http.routers.iiiftest.tls.certresolver=cloudflareresolver \
    --label traefik.http.routers.iiiftest.service=iiiftest \
    --label traefik.http.routers.iiiftest.middlewares=iiiftest-v2path,iiiftest-fwd \
    --label 'traefik.http.middlewares.iiiftest-v2path.replacepathregex.regex=^/proxy/IIIF/(.*)' \
    --label 'traefik.http.middlewares.iiiftest-v2path.replacepathregex.replacement=/iiif/2/$1' \
    --label "traefik.http.routers.iiiftest-v.rule=Host(\`veniss.net\`) && PathRegexp(\`^/proxy/IIIF/iiif/[23]/\`) && HeaderRegexp(\`Cookie\`, \`$COOKIE_RE\`)" \
    --label traefik.http.routers.iiiftest-v.priority=130 \
    --label traefik.http.routers.iiiftest-v.entrypoints=websecure \
    --label traefik.http.routers.iiiftest-v.tls.certresolver=cloudflareresolver \
    --label traefik.http.routers.iiiftest-v.service=iiiftest \
    --label traefik.http.routers.iiiftest-v.middlewares=iiiftest-strip,iiiftest-fwd \
    --label traefik.http.middlewares.iiiftest-strip.stripprefix.prefixes=/proxy/IIIF \
    --label traefik.http.middlewares.iiiftest-fwd.headers.customrequestheaders.X-Forwarded-Path=/proxy/IIIF \
    --label traefik.http.middlewares.iiiftest-fwd.headers.customrequestheaders.X-Forwarded-Port=443 \
    --label 'traefik.http.middlewares.iiiftest-fwd.headers.customresponseheaders.Cache-Control=private, max-age=300' \
    --label traefik.http.middlewares.iiiftest-fwd.headers.customresponseheaders.X-IIIF-Backend=cantaloupe \
    uclalibrary/cantaloupe:5.0.7-2 >/dev/null
  echo -n "waiting for $NAME to become healthy"
  for _ in $(seq 1 40); do
    [[ "$(docker inspect -f '{{.State.Health.Status}}' "$NAME")" == healthy ]] && { echo " ok"; return; }
    echo -n .; sleep 3
  done
  echo " not healthy yet; check: docker logs $NAME"
}

case "${1:-}" in
  up) up ;;
  down) docker rm -f "$NAME" >/dev/null && echo "$NAME removed" ;;
  restart) docker rm -f "$NAME" >/dev/null 2>&1 || true; up ;;   # e.g. CANTALOUPE_MEMORY=8g ./test-container.sh restart
  status) docker ps -a --filter "name=^${NAME}$" --format '{{.Names}}  {{.Status}}' ;;
  *) echo "usage: $0 up|down|restart|status"; exit 2 ;;
esac
````
