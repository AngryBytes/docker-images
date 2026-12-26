# PIE replaces PECL, which the PHP 8.6 images no longer ship. install-php-extensions in the
# base image still needs PECL for redis.
FROM ghcr.io/php/pie:1.6.4-bin@sha256:884a8acc7c2ead5091d93aa584d2af7f339ece214071c0abc80e0dae29093747 AS pie

FROM dunglas/frankenphp:1-php8.6-trixie@sha256:277a8773f66749cf56f64d645ac9277797dd9c7c7cc728f4c66eee5bc860143e

# Set by the build workflow from .github/apt-upgrades.sh: it changes when Debian has updates
# for this image's packages, so the build reruns the apt steps instead of using the cache.
ARG APT_UPGRADES

# Install dependencies and PHP extensions.
RUN --mount=type=bind,from=pie,source=/pie,target=/usr/local/bin/pie \
  set -x \
  # Symlink supervisord config.
  && ln -s /usr/local/etc/supervisord.conf /etc/ \
  # Web-writable state directory.
  && install -d -o www-data -g www-data /run/www \
  # Empty default crontab.
  && touch /etc/crontab \
  # Run-time dependencies.
  && apt-get update \
  && apt-get upgrade -y \
  && apt-get install -y --no-install-recommends \
    default-mysql-client \
    jq \
    liblz4-1 \
    liblzf1 \
    libzstd1 \
    pwgen \
    supervisor \
    tini \
    unzip \
    vim \
  # Build-time dependencies for redis compression.
  && apt-get install -y --no-install-recommends \
    liblz4-dev \
    liblzf-dev \
    libzstd-dev \
  # Build PHP extensions.
  && install-php-extensions \
    @composer \
    exif \
    gd \
    gettext \
    gmp \
    intl \
    ldap \
    mbstring \
    pcntl \
    pdo_mysql \
    pdo_pgsql \
    zip \
  # Retry: PIE downloads from GitHub, and one failed download would fail the build.
  && for attempt in 1 2 3 4 5; do \
    pie install phpredis/phpredis \
      --enable-redis-lz4 --with-liblz4=yes \
      --enable-redis-lzf --with-liblzf=yes \
      --enable-redis-zstd --with-libzstd=yes && break; \
    [ "$attempt" -lt 5 ] || exit 1; \
    sleep 15; \
  done \
  && apt-get purge -y --auto-remove liblz4-dev liblzf-dev libzstd-dev \
  # Fix up some confusing stuff from the base image.
  && rm -fr /app/public /etc/frankenphp \
  && chown -R www-data:www-data /config /data

# Copy MinIO client.
COPY --from=pgsty/mc:latest@sha256:20164e69395ae07edfb81e9a5160cda33e36e86cdfabba6f11b7c3b8e5b5c8af /usr/bin/mc /usr/bin/mc

# Copy pocketcron.
COPY --from=ghcr.io/angrybytes/pocketcron@sha256:d3c0dc1abbff683809a694ea7df80adcfd87e1ed6545795dc3ae6d554966cae2 /usr/bin/pocketcron /usr/bin/pocketcron

# Copy configuration files and scripts.
COPY usrlocal/ /usr/local/
COPY etc/ /etc/

# Image configuration.
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["supervisord"]
