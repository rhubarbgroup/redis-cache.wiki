To adjust the configuration, define any of the following constants in your `wp-config.php` file.

### `WP_REDIS_CLIENT` (default: _not set_)

Specifies the client used to communicate with Redis. Supports `phpredis`, `credis`, `predis` and `hhvm`.

### `WP_REDIS_PREFIX` (default: _not set_)

Set the prefix for all cache keys. Useful in setups where multiple installs share a common `wp-config.php` or `$table_prefix` to guarantee uniqueness of cache keys.

_Previously known in version 1.x as `WP_CACHE_KEY_SALT`._ 

### `WP_REDIS_SCHEME` (default: _not set_)

Change the redis schema. Like change it to use Unix sockets by setting the value to `unix`. See also `WP_REDIS_SCHEME`.

### `WP_REDIS_PATH` (default: _not set_)

Socket file (`.sock`) path location on disk. For example: `/var/run/redis/redis-server.sock`.

### `WP_REDIS_SELECTIVE_FLUSH` (default: _not set_)

If set to `true`, flushing the cache will only delete keys that are prefixed with `WP_REDIS_PREFIX` (instead of emptying the entire Redis database). The selective flush is an atomic `O(n)` operation.

### `WP_REDIS_MAXTTL` (default: _not set_)

Set maximum time-to-live (in seconds) for cache keys with an expiration time of `0`.

### `WP_REDIS_METRICS_MAX_TIME` (default: `3600`)

Set maximum timeframe (in seconds) to collect metrics. **Increase with caution!**

### `WP_REDIS_GLOBAL_GROUPS` (default: _see below_)

Set the list of network-wide cache groups that should not be prefixed with the blog-id _(Multisite only)_.

Defaults to:

```php
[
    'blog-details',
    'blog-id-cache',
    'blog-lookup',
    'global-posts',
    'networks',
    'rss',
    'sites',
    'site-details',
    'site-lookup',
    'site-options',
    'site-transient',
    'users',
    'useremail',
    'userlogins',
    'usermeta',
    'user_meta',
    'userslugs',
]
```

### `WP_REDIS_IGNORED_GROUPS` (default: `['counts', 'plugins']`)

Set the cache groups that should not be cached in Redis.

### `WP_REDIS_UNFLUSHABLE_GROUPS` (default: _not set_)

Set groups not being flushed during a selective cache flush.

### `WP_REDIS_DISABLED` (default: _not set_)

Set to `true` to disable the object cache at runtime.

### `WP_REDIS_GRACEFUL` (default: _not set_)

Set to `false` to disable graceful failures and throw exceptions.

### `WP_REDIS_SERIALIZER` (default: _not set_)

Use PhpRedis’ built-in serializers. Supported values are `Redis::SERIALIZER_PHP` and `Redis::SERIALIZER_IGBINARY`.

### `WP_REDIS_IGBINARY` (default: _not set_)

Set to `true` to enable the [igbinary](https://github.com/igbinary/igbinary) serializer. Ignored when `WP_REDIS_SERIALIZER` is set.

### `WP_REDIS_DISABLE_BANNERS` (default: _not set_)

Set to `true` to disable banners and admin notices that promote [Redis Cache Pro](https://wprediscache.com/). Does not affect the settings screen.

### `WP_REDIS_DISABLE_COMMENT` (default: _not set_)

Set to `true` to disable the HTML footer comment and it's optional debugging information when `WP_DEBUG` is enabled.

### `WP_REDIS_DISABLE_METRICS` (default: _false_)

Set to `true` to disable collection of object cache metrics, such as hit rate total calls. _This is not related to telemetry._