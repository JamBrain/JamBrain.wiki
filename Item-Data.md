At the core of 

* Item Data
* Item Metadata
* Item Statistics (abbreviated as "Stats")
* Item Private Data

It's worth noting that Users are Items, with a few extensions.

Item Data and Metadata are implicitly grouped together in the user facing API. Statistics are only provided as needed, and are rarely shared with anyone but the author. Private Data is **never** shared, and can only be used internally by the server.

# Item Data

# Item Metadata

# Item Statistics
Statistics are a special kind of Metadata. Since many subsystems rely on dates to know if data has been changed or invalidated, data that changes often is stored in Statistics instead.

* Karma (Love)
* Number of Comments
* Number of Posts
* Number of Favourites
* Number of Votes

# Item Private Data
Blah

* Authentication keys for 3rd party website (Twitch, Twitter)
* Email address
* Password Reset Activation Keys

Passwords are stored separately, so they can be fully isolated if needed.