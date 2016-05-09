
Reakt provides promises, streams and the Reakt `Reactor` to handle  asynchroous call coordination. *The trick for async and reactive programming is not the streams, it is the call coordination.* It was influenced by the design of Promises in ES6.

You want to async call `serviceA`, then `serviceB`, take the results of `serviceA` & `serviceB`, then call `serviceC`. Then based on the results of call `C`, call `D` or `E` and then return the results to the original caller. Calls to `A`, `B`, `C`, `D` and `E` are all async calls and none should take longer than 10 seconds, if they do, then return a timeout to the original caller. 

Let's say that the whole async call sequence should timeout in 20 seconds if it does not complete, and also check for circuit breakers, and provide back pressure feedback so the system does not have cascading failures. 

Reakt was created as part of another project to do call async call coordination.  *Reakt* split out the call coordination which is more of a generalized async handling concern.  

*Reakt* already has extention libraries for [*Guava/Cassandra*](http://advantageous.github.io/reakt-guava/) and [*Vert.x*](http://advantageous.github.io/reakt-vertx/). *Reakt* is also supported by *QBit*, a reactive microservice lib. The *Reakt* library can work with any JVM async framework. It is not tied to *QBit* microservices lib. It is a utility lib for async call coordination. It is open source under the Apache 2 licences. 
Splitting out call coordination into a second lib alowed us to focus on async call coordination on the JVM, and making that experience clean and enjoyable by using ideas from Promises from ES6, but adapting them for the JVM. 

Reactive programming centers around data event flows and propagation of change. There are many example of reactive programming spreadsheets, Swing event loop, the Vert.x event bus, [Node.js event loop](https://nodesource.com/blog/understanding-the-nodejs-event-loop/) and the [JavaScript browser event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop). 

While [Functional reactive programming](https://en.wikipedia.org/wiki/Functional_reactive_programming) has its place, and is increasingly used to process large streams of data into useable information in near real time. However, there is a much more common and mundane use of *reactive programming*.

## Object-oriented reactive programming
Object-oriented reactive programming (OORP) combines *object oriented programming* with *reactive programming*. This has become a very popular model with tools like *Angular*, *React* and *jQuery*. *jQuery* and other libs also manage call coordination with *Promises*. Promises are included with ES6.

*Promises* are a very common way to manage streams of event data into actionable responses. *Promises* have become so popualar in the JavaScript/Node.js world that *Promises* are part of [ES6](http://es6-features.org/#PromiseUsage).

Events and Streams are great for things that can happen multiple times — keyup, touchstart, or event a user action stream from Kafka, etc.

With those types of events there is little concern for what happened before per se. However, when dealing with service calls and data repositories, you want to handle a response with a specific next action, and a different action if there was an error or timeout from the responses. 

Promises are like event listeners except. The exception is a promise can only succeed or fail once not twice. Once it enters its completed state (success or failure), then it is done.

Reakt promises are very similar in concept to [ES6 promises](http://www.html5rocks.com/en/tutorials/es6/promises/), which have become standardized in the JavaScript/TypeScript/ES5/ES6/ES7 pantheon on languages. 

A promise can be:

* **fulfilled**  The callback relating to the promise succeeded
* **rejected**   The callback relating to the promise failed
* **pending**    The callback has not been fulfilled or rejected yet
* **completed**  The callback has been resolved or rejected

Since Java is not single threaded, the design of this promise and streaming library takes that into account. There are methods to adapt the Promise constructs from the single threaded event loop in JavaScript to the JVM world (multi-threaded, race condition possibilities, thread visibility, etc.).

There are three types of promises:

* Callback promises (async)
* [Blocking promises](https://github.com/advantageous/reakt/wiki/BlockingPromise) (for testing and legacy integration)
* Replay promises (allow promises to be handled on the same thread as caller, managed by a `Reactor`)

Unlike their JavaScript cousins that do not have to worry about thread safety. Promises in Reakt can be [invokable](https://github.com/advantageous/reakt/wiki/Invokable-Promise). 

Promises can be very fluent.

#### Passing a promise as a callback handler
```java
        employeeService.lookupEmployee(33, result -> {
            result.then(e -> saveEmployee(e))
                  .catchError(error -> {
                    logger.error("Unable to lookup", error);
            });
        });
```

Promises in Java become even more fluent when you use [invokable promises](https://github.com/advantageous/reakt/wiki/Invokable-Promise).

#### Using an invokable promise
```java
        employeeService.lookupEmployee("123")
               .then((employee)-> {...}).catchError(...).invoke();
```

*Replay promises* are the most like their JS cousins. *Replay promises* are usually managed by the *Reakt Reactor* and supports environments like *Vert.x*, *Akka*, *Reactor*, *Netty*, async noSQL drivers, *QBit*, and others. 

>We have been on projects where we wrote libs in JS and Java that did very similar things and the promise code for ES6 and Java looks close to the point where we have to take a double look to decide which language we are working with.
