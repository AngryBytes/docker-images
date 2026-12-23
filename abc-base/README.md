Available as: `angrybytes/abc-base`

Contains the base Nginx / PHP-FPM environment for an ABC Manager application.

## PECL and PIE

From `8.6` on, the images don't include PECL, because the official PHP images no
longer ship it. `pecl install` fails, and so does `install-php-extensions` in the
`-frankenphp` images for extensions that it installs with PECL, like xdebug. Use
[PIE](https://github.com/php/pie) instead. It isn't in the images either, so mount
it during the build:

```dockerfile
RUN --mount=type=bind,from=ghcr.io/php/pie:1.6.4-bin,source=/pie,target=/usr/local/bin/pie \
  pie install xdebug/xdebug:3.6.0alpha1
```

The latest stable xdebug (3.5.3) doesn't support PHP 8.6 yet, so this example
installs an alpha version.

## Memcached

`8.6` doesn't include the memcached extension yet, because no released version
supports PHP 8.6. Projects that use memcached should stay on `8.5` or switch to
redis. We'll add it once a supported version is released, see
[php-memcached#586](https://github.com/php-memcached-dev/php-memcached/issues/586).

The `-frankenphp` images don't include memcached for any PHP version.
