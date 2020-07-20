## What is Predis?

[Predis](https://github.com/nrk/predis) used to be a flexible and feature-complete Redis client for PHP and HHVM, but the library hasn't been maintained since 2016.

Predis somewhat reliable when using PHP 7.1 and older, but on PHP 7.2 (and newer) warnings and errors will occur.

It is highly recommended to migrate to either [PhpRedis](https://github.com/phpredis/phpredis) or [Credis](https://github.com/colinmollenhour/credis).

## How to migrate

Not all hosting providers and servers come with PhpRedis extension out of the box, so you might have to install it, or ask your hosting provider to do it for you.

```php
define( 'WP_REDIS_CLIENT', 'phpredis' );
```

Alternatively, you can use Credis, which doesn't require any PHP extensions to be installed:

```php
define( 'WP_REDIS_CLIENT', 'credis' );
```