# Layout

There is no fixed way to layout a node app - we are in the realms of opinion.

There is always a trade-off with code, some architectures will not work well for some app's
It's not a bad idea to start a node app all in one file.


# Design patterns ( Architectural design patterns)

* Micro modules pattern
 - Separation of concern by functionality.
 - You create a series of modules that all get used as and when you need them.
![diagram](https://i.ibb.co/99ND247/image-2.png)
 - Works like the node_modules directory
  - This can become an unmanageable mess quite quickly
 - a bit like a precursor to micro-services
 - most modules will generally have a main function that gets exported
* Controller / Services pattern
 - Separation of concern by utility.
 - Routes point at a controller per entity, rather than a controller per function
 - Each entity will have a service (where things get done - could be interacting with the DB)
 - 
*
