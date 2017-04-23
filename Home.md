# guile-a-sync

This is the guile-a-sync library.  It provides both an asynchronous
event loop for guile-2.0, and coroutines to enable an event loop
(including other event loops such as the glib event loop) to be used
with 'await' semantics to deal with inversion of control - otherwise
known as "callback hell".

The guile-a-sync library is provided in seven modules:
* [[(a-sync coroutines)|coroutines]] - provides coroutines for await semantics on asynchronous events
* [[(a-sync event-loop)|event loop]] - provides an event loop for asynchronous events, with asynchonous procedures
* [[(a-sync sockets)|sockets]] - provides asychonous procedures for sockets
* [[(a-sync thread-pool)|thread pool]] - provides a thread pool with asychonous procedures
* [[(a-sync monotonic-time)|monotonic time]] - enables monotonic time to be used for timeouts
* [[(a-sync gnome-glib)|gnome glib]] - provides some convenience await procedures for the glib main loop
* [[(a-sync compose)|compose]] - provides the compose-a-sync macro interface for the a-sync coroutines
* [[(a-sync meeting)|meeting]] - provides for synchronization between a-sync or compose-a-sync blocks

For an overview of the operation of this library, see the [[general overview|overview]]
