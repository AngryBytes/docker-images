FROM node:24.24.0-trixie-slim@sha256:dba4ec110a0d6a2f5c030319586a231e634325e344b80577e25f9cbf303aa6f7

# Set by the build workflow from .github/apt-upgrades.sh: it changes when Debian has updates
# for this image's packages, so the build reruns the apt steps instead of using the cache.
ARG APT_UPGRADES

RUN set -x \
  && apt-get update \
  && apt-get upgrade -y \
  && rm -r /var/lib/apt/lists/* \
  # The apps run with Yarn. npm isn't needed, and its own dependencies are a source of vulnerabilities.
  && rm -r /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

ENV TZ=Europe/Amsterdam \
  NODE_ENV=production \
  HOST=0.0.0.0
WORKDIR /app/
EXPOSE 3000
CMD ["yarn", "start"]
# The image has no curl, so Node itself checks the page. Like curl -f, a status of 400 or higher fails.
HEALTHCHECK --interval=10s --timeout=10s --start-period=30s --retries=3 \
  CMD ["node", "-e", "fetch('http://localhost:3000').then(r => process.exit(r.status < 400 ? 0 : 1), () => process.exit(1))"]
