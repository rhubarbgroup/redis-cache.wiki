## Actions

### `redis_object_cache_enable`
### `redis_object_cache_disable`
### `redis_object_cache_update_dropin`
Fires on cache the corresponding enabling, disabling and on dropin update event
* _`bool`_ `$result` Whether the filesystem event was successfull.

***

### `redis_object_cache_delete`
Fires on every cache key deletion
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_flush`
Fires on every cache flush
* _`null|array`_ `$results` Array of flush results.
* _`int`_ `$delay` Given number of seconds to waited before invalidating the items.
* _`bool`_ `$seletive` Whether a selective flush took place.
* _`string`_ `$salt` The defined key prefix.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_get`
Fires on every cache get request
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`bool`_ `$force` Whether a forced refetch has taken place rather than relying on the local cache.
* _`bool`_ `$found` Whether the key was found in the cache.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_get_multiple`
Fires on every cache get multiple request
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`bool`_ `$force` Whether a forced refetch has taken place rather than relying on the local cache.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_set`
Fires on every cache set
* _`string`_ `$key` The cache key.
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$group` The group value appended to the $key.
* _`int`_ `$expiration` The time in seconds the entry expires. 0 for no expiry.
* _`float`_ `$execute_time` Execution time for the request in seconds.

***

### `redis_object_cache_error`
Fires on every cache error
* _`\Exception`_ `$exception` The exception triggered.

***

## Filters

### `redis_cache_expiration`
Filters the cache expiration time
* _`int`_ `$expiration` The time in seconds the entry expires. 0 for no expiry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The cache group.
* _`mixed`_  `$orig_exp` The original expiration value before validation.

***

### `redis_object_cache_get_value`
Filters the return value
* _`mixed`_ `$value` Value of the cache entry.
* _`string`_ `$key` The cache key.
* _`string`_ `$group` The group value appended to the $key.
* _`bool`_ `$force` Whether a forced refetch has taken place rather than relying on the local cache.
* _`bool`_ `$found` Whether the key was found in the cache. Not available for a `get_multiple` method call.

***

### `roc_tab_nav_id`
Filters the tab's nav id
* _`string`_ `$nav_id` The id attribute of the current tab's nav element.
* _`Tab`_ `$this` The current tab.

***

### `roc_tab_nav_classes`
Filters the current tab's nav element css classes
* _`array`_ `$classes` Array of css classes.
* _`Tab`_ `$this` The current tab.

***

### `roc_tab_id`
Filters the tab's id
* _`string`_ `$tab_id` The id attribute of the current tab element.
* _`Tab`_ `$this` The current tab.

***

### `roc_tab_classes`
Filters the current tab's css classes
* _`array`_ `$classes` Array of css classes.
* _`Tab`_ `$this` The current tab.