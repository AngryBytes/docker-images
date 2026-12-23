Available as: `angrybytes/abc-base`

Contains the base Nginx / PHP-FPM environment for an ABC Manager application.

## Memcached

`8.6` doesn't include the memcached extension yet, because no released version
supports PHP 8.6. Projects that use memcached should stay on `8.5` or switch to
redis. We'll add it once a supported version is released, see
[php-memcached#586](https://github.com/php-memcached-dev/php-memcached/issues/586).

The `-frankenphp` images don't include memcached for any PHP version.
