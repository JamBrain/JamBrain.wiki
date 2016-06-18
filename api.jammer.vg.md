Stub for API

# API Layout
* `/v1/feed` - Get Feeds. I.e. Lists of Item Ids. Popular, "My" (personalized), All.
* `/v1/item` - Get/Set Items. I.e. Posts, Games, Events, Users.
* `/v1/note` - Get/Set Notes. I.e. Comments and Messages.
* `/v1/love` - Get/Set Love. I.e. Item and Note karma. Likes.
* `/v1/star` - Get/Set Stars. I.e. Bookmarks, Favourites, what to Watch, who you Follow.
* `/v1/user` - Do user Authentication, Registration, Password Reset. **(*)**
* `/v1/up` - Upload files (images). **(*)**
* `/v1/status` - Get server status.

**NOTE:** `/user` and `/up` may eventually be isolated on the `auth` and `push` subdomains. At this time, for simplicity, both subdomains are mirrors of the `api` subdomain.