## Actions

### `redis_object_cache_enable`
### `redis_object_cache_disable`
### `redis_object_cache_update_dropin`
Available since [v1.3.5](https://github.com/rhubarbgroup/redis-cache/tree/1.3.5)
 
Fires on cache the corresponding enabling, disabling and on dropin update event
* _`bool`_ `$result` Whether the filesystem event was successfull.

***

### `redis_object_cache_delete`
Available since [v1.3.3](https://github.com/rhubarbgroup/redis-cache/tree/1.3.3)

Fires on every cache key deletion
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_flush`
Available since [v1.3.5](https://github.com/rhubarbgroup/redis-cache/tree/1.3.5)

Fires on every cache flush
* _`null|array`_ `$results` Array of flush results.
* _`int`_ `$delay` Given number of seconds to waited before invalidating the items.
* _`bool`_ `$seletive` Whether a selective flush took place.
* _`string`_ `$salt` The defined key prefix.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_get`
Available since [v1.2.2](https://github.com/rhubarbgroup/redis-cache/tree/1.2.2)

Fires on every cache get request
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`bool`_ `$force` Whether a forced refetch has taken place rather than relying on the local cache.
* _`bool`_ `$found` Whether the key was found in the cache.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_get_multiple`
Available since [v2.0.6](https://github.com/rhubarbgroup/redis-cache/tree/2.0.6)

Fires on every cache get multiple request
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`bool`_ `$force` Whether a forced refetch has taken place rather than relying on the local cache.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_set`
Available since [v1.2.2](https://github.com/rhubarbgroup/redis-cache/tree/1.2.2)

Fires on every cache set
* _`string`_ `$key` The cache key.
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$group` The group value appended to the $key.
* _`int`_ `$expiration` The time in seconds the entry expires. 0 for no expiry.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_error`
Available since [v1.5.0](https://github.com/rhubarbgroup/redis-cache/tree/1.5.0)

Fires on every cache error
* _`\Exception`_ `$exception` The exception triggered.

***

## Filters

### `redis_cache_expiration`
Available since [v1.4.2](https://github.com/rhubarbgroup/redis-cache/tree/1.4.2)

Filters the cache expiration time
* _`int`_ `$expiration` The time in seconds the entry expires. 0 for no expiry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The cache group.
* _`mixed`_  `$orig_exp` The original expiration value before validation.

***

### `redis_object_cache_get_value`
Available since [v1.4.2](https://github.com/rhubarbgroup/redis-cache/tree/1.4.2)

Filters the return value
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`bool`_ `$force` Whether a forced refetch has taken place rather than relying on the local cache.
* _`bool`_ `$found` Whether the key was found in the cache. Not available for a `get_multiple` method call.

***

### `roc_tab_nav_id`
Available since [v2.0.12](https://github.com/rhubarbgroup/redis-cache/tree/2.0.12)

Filters the tab's nav id
* _`string`_ `$nav_id` The id attribute of the current tab's nav element.
* _`Tab`_ `$this` The current tab.

***

### `roc_tab_nav_classes`
Available since [v2.0.12](https://github.com/rhubarbgroup/redis-cache/tree/2.0.12)

Filters the current tab's nav element css classes
* _`array`_ `$classes` Array of css classes.
* _`Tab`_ `$this` The current tab.

***

### `roc_tab_id`
Available since [v2.0.12](https://github.com/rhubarbgroup/redis-cache/tree/2.0.12)

Filters the tab's id
* _`string`_ `$tab_id` The id attribute of the current tab element.
* _`Tab`_ `$this` The current tab.

***

### `roc_tab_classes`
Available since [v2.0.12](https://github.com/rhubarbgroup/redis-cache/tree/2.0.12)

Filters the current tab's css classes
* _`array`_ `$classes` Array of css classes.
* _`Tab`_ `$this` The current tab.