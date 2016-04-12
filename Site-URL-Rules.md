Internally Ludum Dare uses PHP. Combined with rewrite rules (Apache style), cleaner more natural URLs are created.

# Root sites
Root sites are 

The general configuration of a root site is that all URLs are rewritten so that a single PHP script handles them. The layout of a root site is described by a node tree with linkage to elements of data (not actual data). The entire node tree is cached in server RAM for quick URL decoding.

The root script is a simple PHP script that references a style and root node used by the CMW engine.

Root sites include:

* https://ldjam.com
* https://jammer.bio

# API sites
API sites are

The general configuration of a API site sees a `/v1/` folder (or `/v2/`, etc) containing PHP scripts. Any request under an API site URL will rewrite to the PHP url internally (i.e. `/v1/like` to `/v1/like.php`). It is preferred that you use the NON PHP URLs (i.e. `/v1/like`), as these are language ambiguous, in case future services do not use PHP.

Root sites can also be API sites. In fact, most are.

API sites include:

* https://auth.ldjam.com
* https://pusher.ldjam.com

Hybrid API sites include:

* https://ldjam.com
* https://jammer.bio
* https://theme.ldjam.com

# Static Content
Static Content URLs don't follow the above rules. Given a URL like the following:

`//static.ldjam.org/content/2016/020222/18271.jpg`

This either resolves to a legitimate file or symlink to a file, or runs a script `content.php` to generate the file/symlink (where possible), before redirecting to the file. This is transparent to the user, but functionally different than other URLs.

Some files require extra permissions to generate (i.e. video transcodes) due to excessive time required to generate, or ease of abuse.

# LDJ.AM
`ldj.am` is a special case. It's a URL shortener. It decodes the given Id, and redirects to corresponding Ludum Dare URL.