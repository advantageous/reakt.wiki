A `Promise` is like a non-blocking `Future` (`java.util.concurrent.Future`).
With a promise you can get notified of changes instead of having to call `get`.

A promise is both a `Callback` (`io.advantageous.reakt.Callback`),
and a `Result` (`io.advantageous.reakt.Result`). A promise is a sort of deferred value.

There are three types of promises, a blocking promise, a callback promise and a replay promise.
