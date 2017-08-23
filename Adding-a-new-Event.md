To quickly create a new event for testing, you can use the following page: http://192.168.48.48/dev_events.php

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