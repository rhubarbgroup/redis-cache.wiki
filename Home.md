- [Installation](Installation)
- [Connection Parameters](Connection-Parameters)
- [Configuration Options](Configuration-Options)
- [Hooks & Actions](Hooks-&-Actions)
- [Replication & Clustering](Replication-&-Clustering)
- [WP CLI Commands](WP-CLI-Commands)
- [Troubleshooting](Troubleshooting)
- [Development w/ Docker](Docker-Development)

## Configuration Example

This config is a good, explicit starting point.

```php
define( 'WP_REDIS_HOST', '127.0.0.1' );
define( 'WP_REDIS_PORT', 6379 );
// define( 'WP_REDIS_PASSWORD', 'secret' );
define( 'WP_REDIS_TIMEOUT', 1 );
define( 'WP_REDIS_READ_TIMEOUT', 1 );

// change the database for each site to avoid cache collisions
define( 'WP_REDIS_DATABASE', 0 );

// supported clients: `phpredis`, `credis`, `predis` and `hhvm`
// define( 'WP_REDIS_CLIENT', 'phpredis' );

// automatically delete cache keys after 7 days
// define( 'WP_REDIS_MAXTTL', 60 * 60 * 24 * 7 );

// bypass the object cache, useful for debugging
// define( 'WP_REDIS_DISABLED', true );
```

These instructions must appear before the `require_once(ABSPATH . 'wp-settings.php');`, in the wp-config.php file, otherwise they won't be taken into account.

For more options, consult the [Connection Parameters](Connection-Parameters) and [Configuration Options](Configuration-Options).