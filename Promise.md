A `Promise` is like a non-blocking `Future` (`java.util.concurrent.Future`).
With a promise you can get notified of changes instead of having to call `get`.

A promise is both a `Callback` (`io.advantageous.reakt.Callback`),
and a `Result` (`io.advantageous.reakt.Result`). A promise is a sort of deferred value.

There are three types of promises, a *blocking promise*, a *callback promise* and a *replay promise*.

A *blocking promise* is for legacy integration and for testing. A *callback promise* will get called back (its `then`, `thenExpect` and `catchError` handlers), but usually on a foreign thread. A *replay promise* gets called back on the the caller's thread not the callee. The *replay promise* usually works with a `Reactor` (a concept from QBit).
