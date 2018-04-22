Migrating data from http://ludumdare.com/compo/ (WordPress+Custom) to https://ldjam.com (Custom).

Things that need doing.

* PHP script that given a `http://ludumdare.com/compo/...` URL spits out a redirect to `https://ldjam.com`.
  * during export, we should store a piece of metadata alongside the exported data (page) containing the original URL (at least, everything past `/compo/` in the URL)... possibly it's own table, so the URLs can be indexed
  * Things to Export
    * Games
    * Posts
    * Authors (Users)
      * Just data like original user number, no description
    * Screenshots/GIFs
* recovering accounts

Things that are blocking.

* Image Storage Server (we have too much image/screenshot data to fit both collections of images in 1 place)