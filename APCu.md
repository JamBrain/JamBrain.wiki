APCu is a `Key->Value` data store in the same vein as [Memcached](memcached) and Redis. It's a native PHP plugin that gives you persistent storage. It's much faster than other data stores because data is written _directly_ to RAM, instead of being sent over TCP or a socket.

It began as part of APC, an opcode cache and data store for PHP. But since Zend donated their opcode cache plugin "opcache", it made APC mostly obsolete. APCu is a fork of APC, containing only the data store.

### Resources
* PHP Docs: http://php.net/manual/en/book.apcu.php

# Limitations
* Data is lost when the server reboots (or when PHP crashes)
* Uses mutex locking to make it thread safe (which isn't actually a problem, just worth knowing it does provide some thread concurrency)

# Wishlist
* An `apcu_touch` function. Lets you set the TTL (Time to Live, i.e. expiration) of values. This is important for large values (i.e. several KB), that currently need to be overwritten any time you change the TTL.
* Variants of all _read_ functions that can set the TTL. That way, you can eliminate the overhead of an extra function call. 