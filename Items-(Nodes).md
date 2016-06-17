Items (Nodes) are the fundamental data at the core of _. Items can be:

* Posts
* Pages
* Games
* Tools
* Other Creations
* Events
* Other Jams
* Groups
* Proxies (internal features)
* Users

Items are hierarchical, making reference to either their parent item (node), or the null item (0).

Items also have an author. The author isn't necessarily the owner of an item, or who has access to edit it, but rather just who created the page (for historic reasons). Permissions depend on the item type, and in some cases can be specifically configured.

Items break down in to:

* Item Data
* Item Metadata
* Item Statistics (abbreviated as "Stats") [Users Only]
* Item Private Data [Users Only]

It's worth noting that Users are Items, with a few extensions.

Item Data and Metadata are implicitly grouped together in the user facing API. Statistics are only provided as needed, and are rarely shared with anyone but the author. Private Data is **never** shared, and can only be used internally by the server.

# Item Data

# Item Metadata

# Item Statistics [Users Only]
Statistics are a special kind of Metadata. Since many subsystems rely on dates to know if data has been changed or invalidated, data that changes often is stored in Statistics instead.

* Karma (Love)
* Number of Comments
* Number of Posts
* Number of Favourites
* Number of Votes

# Item Private Data [Users Only]
Blah

* Authentication keys for 3rd party website (Twitch, Twitter)
* Email address
* Password Reset Activation Keys

Passwords are stored separately, so they can be fully isolated if needed.

# NOTES
Though Statistics and Private are marked as "User Only", this is subject to change, if other entities find a reason to have this data. Fundamentally it is supported by all Items, but it's assumed it may only be useful to users.