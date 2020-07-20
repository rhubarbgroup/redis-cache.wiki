- [Installation](Installation)
- [Connection Parameters](Connection-Parameters)
- [Configuration Options](Configuration-Options)
- [Replication & Clustering](Replication-&-Clustering)
- [WP CLI Commands](WP-CLI-Commands)
- [Development w/ Docker](Docker-Development)

## Configuration

This config is a good starting point.

```php
define( 'WP_REDIS_HOST', '127.0.0.1' );
define( 'WP_REDIS_PORT', 6379 );
define( 'WP_REDIS_DATABASE', 0 );
// define( 'WP_REDIS_PASSWORD', 'secret' );
define( 'WP_REDIS_TIMEOUT', 1 );
define( 'WP_REDIS_READ_TIMEOUT', 1 );

// supported clients: `phpredis`, `credis`, `predis` and `hhvm`.
// define( 'WP_REDIS_CLIENT', 'phpredis' );

// prefix all keys
// define( 'WP_REDIS_PREFIX', 'my-site-name' );

// only cache keys for 7 days
// define( 'WP_REDIS_MAXTTL', 60 * 60 * 24 * 7 );

// bypass the object cache
// define( 'WP_REDIS_DISABLED', true );
```

For more options, please consult the [Connection Parameters](Connection-Parameters) and [Configuration Options](Configuration-Options).