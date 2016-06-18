Stub for API

# API Layout
All APIs are version 1, and can be accessed via `api.jammer.vg/v1`.

* `/feed` - Get Feeds. I.e. Lists of Item Ids. Popular, "My" (personalized), All.
* `/item` - Get/Set Items. I.e. Posts, Games, Events, Users.
* `/note` - Get/Set Notes. I.e. Comments and Messages.
* `/love` - Get/Set Love. I.e. Item and Note karma. Likes.
* `/star` - Get/Set Stars. I.e. Bookmarks, Favourites, what to Watch, who you Follow.
* `/stat` - Get server status.
* `/user` - Do user Authentication, Registration, Password Reset. :star:
* `/up` - Upload files (images). :star:

**NOTE:** `/user` and `/up` may eventually be isolated on the `auth` and `push` subdomains. At this time, for simplicity, both subdomains are mirrors of the `api` subdomain.

# Authentication
Certain API calls require authentication before 