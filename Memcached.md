Starship does not use Memcached. Instead, it uses [APCu](apcu). 

Memcached, like Redis, sends its data over a Socket or via TCP. APCu reads and writes directly to RAM. It's much faster.