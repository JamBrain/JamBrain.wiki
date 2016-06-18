
# ASUS Router with ASUSWRT
If you have a current ASUS brand router, it may have ASUSWRT firmware installed (i.e. a fork of DD-WRT). If that's the case, you can temporarily modify the `/etc/hosts` file of the router to include some fake domain names that we will use for testing.

Go to `Administration->System` and enable Telnet access.

Use either `vi` or `cat >` to create a shell script `/etc/set-server.sh`

```sh
#!/bin/sh

if [[ $# -eq 0 ]] ; then
    echo "Usage: $0 ip-address-of-server"
    exit 0
fi

# Copy original /etc/hosts, but only if the copy doesn't exist
#cp -n /etc/hosts /etc/hosts.original || true
[ ! -e "/etc/hosts.original" ] && cp /etc/hosts /etc/hosts.original

# Overwrite Hosts file
cp /etc/hosts.original /etc/hosts

# Our Additions
echo "$1 jammer.dev">>/etc/hosts
echo "$1 bio.jammer.dev">>/etc/hosts
echo "$1 host.jammer.dev">>/etc/hosts
echo "$1 api.jammer.dev">>/etc/hosts
echo "$1 auth.jammer.dev">>/etc/hosts
echo "$1 push.jammer.dev">>/etc/hosts
echo "$1 static.jam.dev">>/etc/hosts
echo "$1 status.ludumdare.dev">>/etc/hosts

echo "$1 ludumdare.dev">>/etc/hosts
echo "$1 api.ludumdare.dev">>/etc/hosts
echo "$1 auth.ludumdare.dev">>/etc/hosts
echo "$1 push.ludumdare.dev">>/etc/hosts
echo "$1 theme.ludumdare.dev">>/etc/hosts

# Restart DNSMasq (to reload hosts file)
killall -HUP dnsmasq
```

TODO: figure out how to tweak the above script so it can be run as the `asusware/.asusrouter` script on a USB key.

### References
* http://irq5.io/2012/12/10/hacking-functionality-into-asuswrt-routers/
* http://mycyberuniverse.com/linux/full-controling-the-asus-router-via-command-line.html
* https://www.dd-wrt.com/wiki/index.php/DNSMasq_Local_Network
* Use `cat > filename.txt` to let you write a file w/o an editor, `CTRL+D` to save.
* http://stackoverflow.com/questions/7013137/automating-telnet-session-using-bash-scripts