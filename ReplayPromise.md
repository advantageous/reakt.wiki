A `ReplayPromise` helps ensure that the event handler callbacks (`then`, `thenRef`, `catchError`) happen on the calling thread instead of the callee. This is usually works with a *Reactor*. 
