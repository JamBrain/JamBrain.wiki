## Quick start
There's now a "Ludumdare event simulator" script that will create an event and populate it with posts, comments, games, etc for you.
* Open vagrant ssh
* navigate to ~/www/sandbox
* run ```./simulate_ld_event 50 actions``` - This will take around 15 minutes
* Open http://192.168.48.48/dev_events.php - Note near the end the "Set Current Event Mode" links - You can now reconfigure the event to each of the various distinct modes from theme suggestion through results. 
  * After setting a mode, you will need to flush the APCu cache, or the site might be confused until cache expires and the event node is rebuilt.
  * Open http://192.168.48.48/dev/apcu.php - Login with root/root, and click "clear cache" in the top right corner.
* Note the presence of an "ld_event.?.event" file in http://192.168.48.48 - This contains the usernames and passwords for simulated users.
* Also note the presence of an "ld_event.?.stats.html" in http://192.168.48.48 - This shows detailed performance information for the site API collected during the run.

##  Other options
To quickly create a new blank event for testing, you can use the form at the end of the following page: http://192.168.48.48/dev_events.php

You can also manually create and edit nodes/metadata using PHPMyAdmin: http://192.168.48.48/dev/phpmyadmin/

* Create a node with `type`=`event`
  * On LDJAM, the parent should be `9` (i.e. `/events/ludum-dare/my-event`)
  * In the VM, you can use parent `1`, to make it a child of the root node (i.e. `/my-event`)

Lets assume the resulting ID of the event is `104`.

* Metadata
  * `event-start` is TZ formatted start time
  * `event-end` is a TZ formatted end time
  * with both, the calendar range and start time will be shown on the event page
  * `can-theme`=`1` to enable the Theme Selection tab
  * `theme-mode`=`1` to set the current mode to `1`, which is Theme Suggestions
  * `can-create`=`item/game` to allow you to join the event

To feature the event, on the **ROOT NODE** (i.e. `1`):
* Metadata
  * `featured`=`104` (i.e. the event's ID)

More details on the metadata are available at [Metadata Documentation](Metadata-Documentation)

***

This might be useful (how to add data via PHPMYADMIN): https://github.com/ludumdare/ludumdare/issues/610