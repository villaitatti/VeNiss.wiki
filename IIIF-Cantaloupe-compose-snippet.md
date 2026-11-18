> **Status (2026-11-18):** historical. Cantaloupe is live in production and now reads from MinIO (`S3Source`, bucket `veniss-images`) instead of the filesystem folder described below. The live definition is in `/home/ubuntu/veniss/docker-compose.yml`. The list of fixes Cantaloupe needs (Java2D, `LANG=C.UTF-8`, `MAX_SCALE=0`, format conversions) is still valid.

````yaml
# Cantaloupe for VeNiss: paste into /home/ubuntu/veniss/docker-compose.yml.
# See README.md for the full runbook. Checked against uclalibrary/cantaloupe:5.0.7-2
# and Traefik v3.6 on 2026-11-09.
#
# Two .env switches control who answers the public IIIF URL, so cutover and
# rollback don't need any edits to the compose file:
#
#   IIIF_CANTALOUPE_PREFIX  public path Cantaloupe answers on
#                           /proxy/IIIF-next  -> staging (digilib stays live)
#                           /proxy/IIIF       -> cutover
#   IIIF_DIGILIB_PUBLIC     true  -> digilib keeps /proxy/IIIF
#                           false -> digilib leaves Traefik (stays running, for rollback)
#
# Never have both IIIF_CANTALOUPE_PREFIX=/proxy/IIIF and IIIF_DIGILIB_PUBLIC=true:
# two routers with the same rule and priority, and Traefik picks one arbitrarily.

# ---------------------------------------------------------------------------
# 1) Add under `services:`
# ---------------------------------------------------------------------------
  cantaloupe:
    image: uclalibrary/cantaloupe:5.0.7-2
    restart: always
    mem_limit: ${CANTALOUPE_MEMORY:-6g}
    mem_reservation: ${CANTALOUPE_MEMORY:-6g}
    environment:
      # Without a UTF-8 locale Java can't open non-ASCII filenames: 48 files
      # (NicolÃ², SanitÃ , ...) answer 500.
      LANG: C.UTF-8
      LC_ALL: C.UTF-8
      # Java heap = 60% of the container (6g -> ~3.6 GB); the rest is native/off-heap buffers.
      HEAP_PERCENTAGE: "60"
      CANTALOUPE_ENDPOINT_IIIF_2_ENABLED: "true"
      CANTALOUPE_ENDPOINT_IIIF_3_ENABLED: "true"
      # Source: the same flat folder ResearchSpace uploads into, read-only.
      CANTALOUPE_SOURCE_STATIC: FilesystemSource
      CANTALOUPE_FILESYSTEMSOURCE_LOOKUP_STRATEGY: BasicLookupStrategy
      CANTALOUPE_FILESYSTEMSOURCE_BASICLOOKUPSTRATEGY_PATH_PREFIX: /imageroot/
      # Processors. The format is detected from the file contents, so the ~20 files
      # with a misleading extension (.jpg that is PNG/TIFF, etc.) still work.
      # JPEG uses Java2D, NOT TurboJPEG. TurboJPEG can't decode just part of a
      # JPEG, so each deep-zoom tile of a 200+ MP scan allocates ~240 MB of heap,
      # and a viewer's tile burst ends in OutOfMemoryError (34/36 tiles failed).
      # Java2D reads only the requested region (36/36 OK, 0.6 GB). It needs
      # baseline JPEGs: the converter rewrites progressive ones losslessly.
      CANTALOUPE_PROCESSOR_SELECTION_STRATEGY: ManualSelectionStrategy
      CANTALOUPE_MANUAL_PROCESSOR_JPG: Java2dProcessor
      CANTALOUPE_MANUAL_PROCESSOR_TIF: Java2dProcessor
      CANTALOUPE_PROCESSOR_FALLBACK: Java2dProcessor
      # Behave like digilib: no output-size cap, and allow upscaling. The templates
      # ask for !640,480 and !400,400; with the default max_scale=1.0 the 71 smaller
      # images get 403 instead of a thumbnail.
      CANTALOUPE_MAX_PIXELS: "0"
      CANTALOUPE_MAX_SCALE: "0"
      # Derivative + info cache; the worker purges expired entries daily.
      CANTALOUPE_CACHE_SERVER_DERIVATIVE_ENABLED: "true"
      CANTALOUPE_CACHE_SERVER_DERIVATIVE: FilesystemCache
      CANTALOUPE_CACHE_SERVER_DERIVATIVE_TTL_SECONDS: "2592000"
      CANTALOUPE_CACHE_SERVER_INFO_ENABLED: "true"
      CANTALOUPE_CACHE_SERVER_PURGE_MISSING: "true"
      CANTALOUPE_CACHE_SERVER_WORKER_ENABLED: "true"
      CANTALOUPE_CACHE_SERVER_WORKER_INTERVAL: "86400"
      CANTALOUPE_FILESYSTEMCACHE_PATHNAME: /var/cache/cantaloupe
      CANTALOUPE_LOG_APPLICATION_LEVEL: warn
    volumes:
      - ./researchspace/data/images/file:/imageroot:ro
      - cantaloupe-cache:/var/cache/cantaloupe
    healthcheck:
      test: ["CMD", "curl", "-fsS", "-o", "/dev/null", "http://localhost:8182/iiif/2"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 40s
    labels:
      - "traefik.enable=true"
      - "traefik.http.services.iiif.loadbalancer.server.port=8182"
      # Router A: URLs the templates build:  <prefix>/<file>/<region>/<size>/...
      - "traefik.http.routers.iiif.rule=Host(`veniss.net`) && PathPrefix(`${IIIF_CANTALOUPE_PREFIX:-/proxy/IIIF-next}/`)"
      - "traefik.http.routers.iiif.entrypoints=websecure"
      - "traefik.http.routers.iiif.priority=100"
      - "traefik.http.routers.iiif.tls.certresolver=cloudflareresolver"
      - "traefik.http.routers.iiif.service=iiif"
      - "traefik.http.routers.iiif.middlewares=iiif-v2-path,iiif-fwd,iiif-cache"
      - "traefik.http.middlewares.iiif-v2-path.replacepathregex.regex=^${IIIF_CANTALOUPE_PREFIX:-/proxy/IIIF-next}/(.*)"
      - "traefik.http.middlewares.iiif-v2-path.replacepathregex.replacement=/iiif/2/$$1"
      # Router B: URLs viewers build from info.json ids:
      #   <prefix>/iiif/2/<file>/...  and  <prefix>/iiif/3/<file>/...
      - "traefik.http.routers.iiif-versioned.rule=Host(`veniss.net`) && PathRegexp(`^${IIIF_CANTALOUPE_PREFIX:-/proxy/IIIF-next}/iiif/[23]/`)"
      - "traefik.http.routers.iiif-versioned.entrypoints=websecure"
      - "traefik.http.routers.iiif-versioned.priority=110"
      - "traefik.http.routers.iiif-versioned.tls.certresolver=cloudflareresolver"
      - "traefik.http.routers.iiif-versioned.service=iiif"
      - "traefik.http.routers.iiif-versioned.middlewares=iiif-strip,iiif-fwd,iiif-cache"
      - "traefik.http.middlewares.iiif-strip.stripprefix.prefixes=${IIIF_CANTALOUPE_PREFIX:-/proxy/IIIF-next}"
      # Cantaloupe builds info.json ids from X-Forwarded-*. Traefik already sets
      # Proto and Host; Path and Port are added so the ids are public URLs.
      - "traefik.http.middlewares.iiif-fwd.headers.customrequestheaders.X-Forwarded-Path=${IIIF_CANTALOUPE_PREFIX:-/proxy/IIIF-next}"
      - "traefik.http.middlewares.iiif-fwd.headers.customrequestheaders.X-Forwarded-Port=443"
      - "traefik.http.middlewares.iiif-cache.headers.customResponseHeaders.Cache-Control=public, max-age=86400"
    logging:
      driver: json-file
      options:
        max-size: "200k"
        max-file: "10"

# ---------------------------------------------------------------------------
# 2) In the existing `digilib` service, make its Traefik exposure switchable.
#    Replace its line
#      - "traefik.enable=true"
#    with
#      - "traefik.enable=${IIIF_DIGILIB_PUBLIC:-true}"
#    and pin the image in .env (digilib is the rollback target, and `latest`
#    could change under you). There is no 2.13.0 tag; this is the digest of
#    the digilib 2.13.0 image running on 2026-11-09:
#      DIGILIB_IMAGE=robcast/digilib@sha256:b6a9a37a8ff24392e3db3e67030b578f15d1d90746b00152e372aa4e01d2c290
#
# 3) In the `researchspace` service's `depends_on`, change `digilib` to
#    `cantaloupe` at cutover. This only affects start order.
# ---------------------------------------------------------------------------

# ---------------------------------------------------------------------------
# 4) Add at the top level (the file has no `volumes:` section yet)
# ---------------------------------------------------------------------------
volumes:
  cantaloupe-cache:
````
