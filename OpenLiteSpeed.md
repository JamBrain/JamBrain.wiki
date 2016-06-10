OpenLiteSpeed is a web server from LiteSpeed Technologies. As the name suggests, it's the Open Source version of their product LiteSpeed.

OpenLiteSpeed is notable as 

### Overview
* Faster with a lower memory footprint than Apache out-of-the-box
* Support for modern and next generation web technologies like HTTP/2 out-of-the-box
* Apache compatible rewrite rules
* Web UI for administration

### References
* http://open.litespeedtech.com/mediawiki/

# Patches
### Error Pages
The default error pages brag that the server runs OpenLiteSpeed. It's not that I have a problem mentioning this, but the landing page itself is overly wordy and potentially confusing to users.

Here's a patch that removed the blurb from error pages.

`blah`