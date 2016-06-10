Starship does not use Memcached. Instead, it uses [APCu](apcu). 

Memcached, like Redis, sends its data over a Socket or via TCP. APCu reads and writes directly to RAM. It's much faster, as it eliminates the need to encode packets, or deal with IO streams.