Let's have a look at the database!
If you have your local environment up and running you can access your [phpMyAdmin](http://192.168.48.48/dev/phpmyadmin/) to look at the stuff discussed. Default user and password is `root`.

Now lets talk about the tables, what they are for and how some of the core features work.

## `sh_user` (Authentication)

This table has only one usage. It is to authenticate users. It may not be used for anything else. No data may be returned from this table to the client. Therefore it is unlikely that you are interested in this table. Instead, you probably where interested in `sh_node`, because that's where the users' information is. Like most things on the site it is stored on a `node`.

## `sh_node` (Main content of site)

The node table defines all the main content on the site such as users, posts, games, events. Some nodes defines a new group of things. For example typically you find the first node to be of type `root`. Then you have `items` which has the `root` node as its parent.

Now if we add a new event that node needs to be of type `event` and should have the `events` node as parent (probably id 5). Lets say the new event gets id `58`. This event should now have 5 as its parent. A new game that a user publishes for that event should have `58` as its parent and `5` as the superparent. Then the node id of the user goes into the `author` column. 

There are three tiers of types. All nodes must have one. But some may have more. There's no explicit list of all types readily available yet. As an example things made for events are of type `item`, then subtypes are `game`/`unfinished`/`craft` and finally subsubtypes are `compo`/`jam`.


Data Column | Explanation | Example / More
---| --- | ---
id | How you refer to the content | `$Node.Get(57)` on client side gets the node info of node #57.
parent | Direct parent of the node | This should be a number larger than 0 for all but the single `root` node. Only category defining nodes such as `users`, `events` and so on should have `1` as parent. All other nodes should have their category node as parent.
superparent | Quick access to parents parent | This really could be inferred by asking what is the parent of the current node and then what is the parent of that node. But it makes queries faster.
author | Node that created this node | This should for all but the system created nodes such as the category nodes and the root node be the `node:id` that created the current `node`.
type | Category of node it is | This should be singular for nodes that is content of a particular category or plural of same word if it is a node that defines a category. So the node `events` defines the group of things that are events. All event nodes will have `events:id` as their parent and so their type should be `event`.
subtype | Sub-category within category | As an example, `post` has subtype `news`, `item` has subtype `game`. These are not defined anywhere at the moment.
subsubtype | Further categorization | Example is `jam` and `compo` for the `item`. What they are per type is not either defined anywhere at the moment.
slug | Part of how you refer to it in an URI | The actual URI is built up by traversing the parent and superparent slugs. So a user with the slug `mike` would be found at `/users/mike` since the parent of the node is the users-node and its slug is `users`
name | Name / Title of the node | For users its their name, for posts this is their title.
body | Main content | The news / post / user description / game description / event description and so on. This is typically in markdown.

# `sh_node_meta` (Actions on nodes)

This most often defines a relationship between two nodes.
The primary node that it concerns `a`, and when relevant, the second node it concerns `b`.
Some special cases, there's no second node. Then `b` has value 0.

Each meta has a `scope`, which can be:

* **Public** (`1`) when no-one is causing the action and it is for everyone to know. This data will be cached alongside the general node-information
* **Shared** (`2`) when the information is private, accessible to both nodes `a` and `b`.
* **Protected** (`3`) when the information is private to `a`.
* **Server** (`4`) when the information in question is private to the server and never shared with either `a` nor `b`.

The `key` defines where to put the value inside the `meta` when querying the `node` and `value` is the value to be put.

So if you want to add a new type of meta you have to figure out its scope and give it a new key. Then for value you don't need to have anything. For example creating a trophy-system you could add a new node in `sh_node` of type "trophies" and then you could create a new "trophy" of subtype "system" and give it name "Yearling" to denote that this is a trophy awarded to people who have been active on the site for more than one year and it isn't user-created trophy, it's a site-awared trophy. Now that new trophy node has an id. So using `sh_node_meta` the row to award a user this trophy would be to have the user id in `a`, the trophy id in `b` and put the scope to shared. Key would be `trophy`.