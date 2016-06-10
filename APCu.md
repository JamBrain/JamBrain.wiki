APCu is a `Key->Value` data store in the same vein as [Memcached](memcached) and Redis. It's a native PHP plugin that gives you persistent storage. It's much faster than other data stores because data is written _directly_ to RAM, instead of being sent over TCP or a socket.

It began as part of APC, an opcode cache and data store for PHP. But since Zend donated their opcode cache plugin "opcache", it made APC mostly obsolete. APCu is a fork of APC, containing only the data store.

### Resources
* PHP Docs: http://php.net/manual/en/book.apcu.php
* GitHub: https://github.com/krakjoe/apcu

# Limitations
* Data is lost when the server reboots (or when PHP crashes)
* Uses mutex locking to make it thread safe (which isn't actually a problem, just worth knowing it does provide some thread concurrency)

# Wishlist
* Add an `apcu_touch` function. It lets you set the TTL (Time to Live, i.e. expiration) of values. This is important for large values (i.e. several KB), that currently need to be overwritten any time you change the TTL.
* Modify `apcu_cas` syntax to accept an optional TTL value.
* Variants of all _read_ functions that can set the TTL. Primarily, an `apcu_fetch` variant that lets you set the TTL.

# APCu Enhancement Project
* Implement `apcu_touch`
* Submit to APCu mainline

Mike made a long winded ****cough**** request for `apcu_touch`, and the variant read functions.

https://github.com/krakjoe/apcu/issues/138

In practice though, only `apcu_touch` is needed. This will provide a nice optimization to the code used by the frontend server, and any data mirror servers.

TIP: The `apc_cache_entry_t` datatype has a `ttl` member. Lock, then set that.