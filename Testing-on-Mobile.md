
# ASUS Router with ASUSWRT
If you have a current ASUS brand router based on ASUS's "ASUSWRT" firmware (i.e. a fork of DD-WRT), you can use 

Go to `Administration->System` and enable Telnet access.



```
#!/bin/sh

# TODO: Copy original /etc/hosts, but only if the copy doesn't exist

SERVER_IP="192.168.48.48"

echo "$SERVER_IP jammer.local">>/etc/hosts
echo "$SERVER_IP bio.jammer.local">>/etc/hosts
echo "$SERVER_IP host.jammer.local">>/etc/hosts
echo "$SERVER_IP api.jammer.local">>/etc/hosts
echo "$SERVER_IP auth.jammer.local">>/etc/hosts
echo "$SERVER_IP push.jammer.local">>/etc/hosts
echo "$SERVER_IP static.jam.local">>/etc/hosts
echo "$SERVER_IP status.ludumdare.local">>/etc/hosts

echo "$SERVER_IP ludumdare.local">>/etc/hosts
echo "$SERVER_IP api.ludumdare.local">>/etc/hosts
echo "$SERVER_IP auth.ludumdare.local">>/etc/hosts
echo "$SERVER_IP push.ludumdare.local">>/etc/hosts
echo "$SERVER_IP theme.ludumdare.local">>/etc/hosts

killall -HUP dnsmasq
```

TODO: figure out how to tweak the above script so it can be run as the `asusware/.asusrouter` script on a USB key.

### References
* http://irq5.io/2012/12/10/hacking-functionality-into-asuswrt-routers/
* http://mycyberuniverse.com/linux/full-controling-the-asus-router-via-command-line.html
* https://www.dd-wrt.com/wiki/index.php/DNSMasq_Local_Network
* Use `cat > filename.txt` to let you write a file w/o an editor