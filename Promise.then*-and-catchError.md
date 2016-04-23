Different types of promises handlers.

* `then` - use this to handle async calls
* `thenExpected` - use this to handle async calls whose result could be null
* `thenSafe` - use this to report errors with async call and your handler
* `thenSafeExpected` - same as `thenSafe` but used where the result could be null
* `thenMap` - converts one type of promise into another type of promise

The handlers `thenExpected` and `thenSafeExpected` return a Reakt `Expected` instance. 
`Expected` is like `Option` in Java 8, it has methods like `map`, `filter`, etc. 
and adds methods `ifEmpty`, `isEmpty`. This gives a nice fluent API when you don't 
know if a successful return is null or not. 

The methods `then` and `thenSafe` async return the result that is not wrapped in an
`Expected` object, i.e., the raw result. Use `then` and `thenSafe` when you 
know the async return will not be null. Use `thenExpected` and `thenSafeExpected`
if the value could be null or if you want to `map` or `filter` the result. 

Use `thenMap` when a promise returns for example a `List<Employee>`, but you only 
want the first `Employee`. See [`Promise.thenMap`](https://github.com/advantageous/reakt/wiki/Promise.thenMap) for more details.





