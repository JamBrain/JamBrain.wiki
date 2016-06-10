APCu is a `Key->Value` data store in the same vein as [Memcached](memcached) and Redis. It's a native PHP plugin that gives you persistent storage. It's much faster than other data stores because data is written _directly_ to RAM, instead of being sent over TCP or a socket.

It began as part of APC, an opcode and user data cache for PHP. But since Zend donated their opcode cache plugin "opcache", it made APC mostly obsolete. APCu is a fork of APC, containing only the user data cache.

### Resources
* PHP Docs: http://php.net/manual/en/book.apcu.php

# Limitations
* Data is lost when the server reboots (or when PHP crashes)