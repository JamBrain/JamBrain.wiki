Item Data Caching is a general purpose method of caching . 

# Item Structure

* `CLASS` - Name of the type (class) of data. Nodes, Users, Comments, etc.
* `ID` - Unique ID of the data
* `TIMESTAMP` - When the raw data was last updated
* `DATA` [optional] - The data, often a JSON formatted response
* `EXPIRATION` [optional] -  

Blah

The concept of expiration isn't necessarily a value that's stored. Instead, it might be conceptual. For example, by using a browser's Session Storage, the data will implicitly be removed when the browser is closed.

TBD: Figure out the actual session storage lifecycle on mobile browsers (i.e. you minimize a browser on your phone, but technically it could stay open for days. As a result, we may need a global timestamp that gets updated, to forcefully clear the caches.

# Smallest Response

* `ID`
* `TIMESTAMP`

# Local Client Keys
Data stores such as browser Session Storage, Redis, Memcached, and APCu only allow `key->value` pairs.
