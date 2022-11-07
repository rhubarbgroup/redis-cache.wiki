By default the object cache drop-in will connect to Redis over TCP at `127.0.0.1:6379` and select database `0`.

To adjust the connection parameters, define any of the following constants in your `wp-config.php` file.

## Example

This config is a good, explicit starting point.

```php
define( 'WP_REDIS_HOST', '127.0.0.1' );
define( 'WP_REDIS_PORT', 6379 );
// define( 'WP_REDIS_PASSWORD', 'secret' );
define( 'WP_REDIS_TIMEOUT', 1 );
define( 'WP_REDIS_READ_TIMEOUT', 1 );

// change the database for each site to avoid cache collisions
// values 0-15 are valid in a default redis config.
define( 'WP_REDIS_DATABASE', 0 );

// supported clients: `phpredis`, `credis`, `predis` and `hhvm`
// define( 'WP_REDIS_CLIENT', 'phpredis' );

// automatically delete cache keys after 7 days
// define( 'WP_REDIS_MAXTTL', 60 * 60 * 24 * 7 );

// bypass the object cache, useful for debugging
// define( 'WP_REDIS_DISABLED', true );
```

## Configuration Constants

### `WP_REDIS_SCHEME` (default: `tcp`)

Specifies the protocol used to communicate with an instance of Redis. Internally the client uses the connection class associated to the specified connection scheme. Supports `tcp` (TCP/IP), `unix` (UNIX domain sockets), `tls` (transport layer security) or `http` (HTTP protocol through Webdis).

### `WP_REDIS_HOST` (default: `127.0.0.1`)

IP or hostname of the target server. This is ignored when connecting to Redis using UNIX domain sockets.

### `WP_REDIS_PORT` (default: `6379`)

TCP/IP port of the target server. This is ignored when connecting to Redis using UNIX domain sockets.

### `WP_REDIS_PATH` (default: _not set_)

Path of the UNIX domain socket file used when connecting to Redis using UNIX domain sockets.

### `WP_REDIS_DATABASE` (default: `0`)

Accepts a numeric value that is used to automatically select a logical database with the `SELECT` command.
Values 0-15 are valid in most default redis configurations.
Change valid values and find more info in comments under "databases" parameter in `redis.conf`.

### `WP_REDIS_PASSWORD` (default: _not set_)

Accepts a value used to authenticate with a Redis server protected by password with the `AUTH` command.

To use Redis 6's ACL, set this to a `['username', 'password']` array (_requires PhpRedis 5.3+_).

### `WP_REDIS_TIMEOUT` (default: `5`)

Amount of time in seconds (fractions of a second allowed) to attempt initial connection to Redis server before failing.

### `WP_REDIS_READ_TIMEOUT` (default: `5`)

Amount of time in seconds (fractions of a second allowed) to attempt a read from the Redis server before failing.

### `WP_REDIS_RETRY_INTERVAL` (default: _not set_)

Amount of time in milliseconds to retry a failed connection attempt.