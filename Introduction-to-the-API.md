This page serves as a quick overview of the structure of data on the ldjam.com site, and a brief introduction to using the API to get data from the site, or interact with it.

## Site Structure
Nearly all of the content on the ldjam site that you interact with is currently wrapped up in two object types. Nodes, which encompass nearly everything, and Notes, which are comments. Notes may be renamed in the future due to confusion related to the similarity.

### Nodes
A node can be a number of things based on the node type. Some common types are: `event` (A Ludumdare event on the site), `user` (user name / biography / other data), `post` (a blog post), `item` (Usually subtype = `game`, a game created by a user)

Nodes have a title and body, an author, and various other kinds of tags in the form of metadata and links.

Nodes also have a parent- and the hierarchy of nodes roughly constitutes a permission system. When a Ludumdare event is active, it permits users to create an `item/game` (type/subtype) node under the event node. Blog posts are then `post` type nodes created under the game node, this is the space where the author has permission to post things.

Nodes are initially created unpublished. The user can fill in the data and optionally later publish the node, at which point it becomes publicly visible on the site. When the node is published, its title is used to generate a `slug` which is used in URLs the site generates related to that node.

### Notes
`post` and `item` nodes can have comments, these are called notes. At the moment, each node can have a list of notes, which are primarily a comment text and an author. In the future there will probably be comment trees.

## The API
You can see what kinds of API requests the site is making using the F12 developer tools in your browser. All of the website's content is fetched through the API, so this provides access to anything you can see. While there are many kinds of requests, most of the interesting requests fall into the following basic types:

### Get a node object from the API. (node/get)
`https://api.ldjam.com/vx/node/get/[node ID list]`  
[Here is a quick example](https://api.ldjam.com/vx/node/get/14241+12345?pretty) - Node IDs, if more than one, should be joined with a `+`. The API limits you to 250 nodes in a single fetch.  
Besides the content, the node object contains a `meta` object ([Metadata Documentation](Metadata-Documentation)) and a 'link' object (links are mainly used to associate multiple authors with a game at the moment)

### Discover a list of nodes (node/feed)
`https://api.ldjam.com/vx/node/feed/[node]/[Methods]/[type]/[subtype]?offset=0&limit=50`  
The feed is a complex call designed to slice the set of nodes on the site in a number of ways and provide various orderings of the data. Let's take a look at the parameters.
* **node** - This node ID is used for filtering with some of the methods.
* **Methods** - This is a list of method strings joined with `+`, some of them are documented below.
  * `all` - No restriction - all nodes of the given type
  * `parent` - Return nodes which have parent = the given node
  * `superparent` - Return nodes which have superparent = the given node
  * `author` - Return nodes which have author = the given node
  * `reverse` - Reverse the order of the nodes being returned
  * `cool`, `smart`, `grade`, `feedback`, `danger - various slices and orderings of the games in an event, based on data added to game nodes.
* **type/subtype/subsubtype** - Constrain the nodes to a specific type. Subtype and subsubtype are optional.
* **offset and limit** - Allow fetching other locations inside the range. The maximum `limit` is 50 entries. There isn't a great way at the moment to count the number of nodes a feed would return.

The node feed returns a list of node indexes and last modified dates, which you then have to query to get the full node data. [Link to Example query](https://api.ldjam.com/vx/node/feed/32802/parent/item/game?offset=0&limit=50&pretty)

### Get comments for a node
`https://api.ldjam.com/vx/note/get/[Node ID]`  
This call lists all of the comment (note) objects for a given node. Here's an example: [LD39 results post - note query
](https://api.ldjam.com/vx/note/get/49176?pretty)