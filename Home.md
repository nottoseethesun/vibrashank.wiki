Welcome to the vibrashank wiki!

# Architecture Priorities

* When data changes, the app (built with this framework) will re-render.
* All data goes on the [One Cursor to Rule Them All](http://i.imgur.com/Lf7MNXE.jpg).
  * Local state is not supported, in favor of keeping everything on the Cursor.
     * This enables complete back-button operation and re-hydrating apps, and avoids a lot of excess code, in favor of re-renders. 
* Avoid React internals
  * Okay to sacrifice some performance for this goal, in the view that eventually, React will expose the needed facilities.
* Use CSP channels, as in go-blocks or as in the module `js-csp`, to organize client-server communication instead of, for example, Flux.  `core.async` will probably work well for this.
  * Flux introduces a lot of boilerplate and is more of an object-oriented concept that doesn't fit as well with data-flow architecture as channels do.
* Avoid "promise"-style and "then"-style api's in favor of asynchronous channels.
  * This will keep the code simple, shorter, easier to read, and easier to debug (see `js-csp`).

# Code Idiom

* Objects are okay, but always re-compute (including re-render) instead of store, where possible.
* Use jsx if possible, but never inside of complex JavaScript: Move complex javascript out into its own files.
