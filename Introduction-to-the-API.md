This page serves as a quick overview of the structure of data on the ldjam.com site, and a brief introduction to using the API to get data from the site, or interact with it.

## Site Structure
Nearly all of the content on the ldjam site that you interact with is currently wrapped up in two object types. Nodes, which encompass nearly everything, and Notes, which are comments. Notes may be renamed in the future due to confusion related to the similarity.

### Nodes
A node can be a number of things based on the node type. Some common types are: `event` (A Ludumdare event on the site), `post` (a blog post), `item` (Usually subtype = `game`, a game created by a user)

Nodes have a title and body, an author, and various other kinds of tags in the form of metadata and links.