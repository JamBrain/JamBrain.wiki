
# ASUS Router with ASUSWRT
If you have a current ASUS brand router, it may have ASUSWRT firmware installed (i.e. a fork of DD-WRT). If that's the case, you can temporarily modify the `/etc/hosts` file of the router to include some fake domain names that we will use for testing.

Go to `Administration->System` and enable Telnet access.

Use either `vi` or `cat >` to create a shell script `/etc/set-server.sh`

```sh
#!/bin/sh

SERVER_IP="192.168.48.48"

# Copy original /etc/hosts, but only if the copy doesn't exist
cp -n /etc/hosts /etc/hosts.original || true

# Overwrite Hosts file
cp /etc/hosts.original /etc/hosts

# Our Additions
echo "$SERVER_IP jammer.dev">>/etc/hosts
echo "$SERVER_IP bio.jammer.dev">>/etc/hosts
echo "$SERVER_IP host.jammer.dev">>/etc/hosts
echo "$SERVER_IP api.jammer.dev">>/etc/hosts
echo "$SERVER_IP auth.jammer.dev">>/etc/hosts
echo "$SERVER_IP push.jammer.dev">>/etc/hosts
echo "$SERVER_IP static.jam.dev">>/etc/hosts
echo "$SERVER_IP status.ludumdare.dev">>/etc/hosts

echo "$SERVER_IP ludumdare.dev">>/etc/hosts
echo "$SERVER_IP api.ludumdare.dev">>/etc/hosts
echo "$SERVER_IP auth.ludumdare.dev">>/etc/hosts
echo "$SERVER_IP push.ludumdare.dev">>/etc/hosts
echo "$SERVER_IP theme.ludumdare.dev">>/etc/hosts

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