# The Hosts File
If you happen to be on-the-road, without access to internet, you can use the `hosts` file to simulate having access to the internet.

All domains should use the `192.168.48.48` IP address.

* `ludumdare.org` -- 
* `jammer.work` --
* `bio.jammer.work` --
* `static.jammer.work` --

## Linux
`/etc/hosts`

Looks something like this:

```
127.0.0.1       localhost
127.0.1.1       MyPCName

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

You can append lines to the end like so:

```
192.168.48.48	ludumdare.org
192.168.48.48	jammer.work
192.168.48.48	bio.jammer.work
192.168.48.48	static.jammer.work
```

If needed, you can restart networking like so:

```sh
sudo service networking restart
```

You shouldn't need to do that. You may need to close and restart your browser though.

## Windows
`C:\Windows\System32\Drivers\etc\hosts`

Syntax is similar to the Linux. Just append your new IP/Addr lines to the end of the file.

You shouldn't need to restart networking (just your web browser). Just in case though, you can try the following if an IP is sticking.

```sh
ipconfig /flushdns
```

**NOTE:** `nslookup` doesn't use the hosts file. Use `ping` to check if an IP has changed.
