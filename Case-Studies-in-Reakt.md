Let's say you have an async microservices application, and you want to write some unit and integration tests.
You want the tests to wait until the system starts up. Rather you want the system to notify the test when it id done loading. 

> NOTE: The examples below are written in Kotlin which is a JVM language from Idea. I use Kotlin because
the example are easier to read and take up less space. If you know Java 8, you should follow no problem. Think of it like pseudo code. Kotlin works well with Java classes and such.

#### Loading a system for testing.
```java

import io.advantageous.qbit.util.PortUtils
import io.advantageous.reakt.AsyncSupplier
import io.advantageous.reakt.promise.Promises

object DFTestUtils {

    val adminPort : AtomicInteger = AtomicInteger(9090)
    val eventBusPort : AtomicInteger = AtomicInteger(8080)

    fun loadSystem(): ServicePlatform {
        /** Load System. */
        val loadPromise = Promises.blockingPromiseNotify(Duration.ofSeconds(4))
        val servicePlatform = servicePlatform().withNamespace(Constants.TODO_SERVICE)
                .setWaitForStartup(true).setAdminPort(PortUtils.findOpenPortStartAt(adminPort.andIncrement))
                .setEventBusPort(PortUtils.findOpenPortStartAt(eventBusPort.andIncrement))
        Main.run(servicePlatform).invokeWithPromise(loadPromise)
        
        loadPromise.get() //Wait for the system to load before we start.
        Assert.assertFalse("system loaded", loadPromise.failure())
        return servicePlatform
    }

```



Notice that we create a promising using `Promises.blockingPromiseNotify(Duration.ofSeconds(4))`.
We call `loadPromise.get()` to wait until the system load. [`Blocking promises`](https://github.com/advantageous/reakt/wiki/BlockingPromise) are good for testing.

Now we can use the `loadSystem` in our tests. Here is a test that does a health check against a running server. 

#### Using loadSystem / blocking promise in our test
```java


    @Test
    @Throws(Exception::class)
    fun mainHealthCheckTest() {
        
        val servicePlatform = loadSystem()
        val httpTextResponse = HttpClientBuilder.httpClientBuilder().setPort(servicePlatform.adminPort)
                .buildAndStart().get("/__admin/ok")

        assertNotNull(httpTextResponse)
        assertEquals("true", httpTextResponse.body())
        assertEquals(200, httpTextResponse.code().toLong())
        
        shutdownSystem(servicePlatform)
    }
```

The actual code that loads are system uses an [invokable promise](https://github.com/advantageous/reakt/wiki/Invokable-Promise).

#### Load system calls Main.run which returns an invokable promise
```java
import io.advantageous.reakt.AsyncSupplier
import io.advantageous.reakt.Callback
import io.advantageous.reakt.Stream
import io.advantageous.reakt.promise.Promise
import io.advantageous.reakt.promise.Promises.*
object Main {

...
    var repoServiceQueue: ServiceQueue? = null
    private val logger = LoggerFactory.getLogger(Main::class.java)
...
    fun main(args: Array<String>) {
        run(servicePlatform().withNamespace(TODO_SERVICE)).invoke()
    }

...
    fun run(servicePlatform: ServicePlatform): Promise<Void> {
        return invokablePromise { donePromise ->

            val loadCollectionServicePromise = promiseBoolean()
            val loadTodoServicePromise = promiseBoolean()

            val loadPromise = all(loadCollectionServicePromise,
                    loadTodoServicePromise)
                    .thenPromise(donePromise)

            createCollectionService(servicePlatform, loadPromise)
            createTodoServiceService(servicePlatform, loadPromise)
            servicePlatform.start()
        }
    }
```

There is a lot going on here. The `run` method is using `Promises.invokablePromise`. 
Then the `run` method uses [`Promises.all`](https://github.com/advantageous/reakt/wiki/Promises.all) to chain the promise `loadCollectionServicePromise`
and `loadTodoServicePromise`. The method `Promises.all` is to use when you want all of the promises to
trigger before the `all` promise triggers. This way you are being notified when both the `createCollectionService` and the `createTodoServiceService` async reply. You don't want to start testing before
the system is initialized.

The project that I am working on uses leader election from elekt. [Elekt, leadership API lib, ] uses [Reakt streams](https://github.com/advantageous/reakt/wiki/Stream). For testing, we just simulate the [Elekt consul support](http://advantageous.github.io/elekt-consul/).

The LeaderElector looks like this:


#### LeaderElector uses Reakt streams support
```java
public interface LeaderElector {

    /**
     * Attempt to elect this service as leader.
     * Returns true if successful, and false if not successful.
     * @param endpoint endpoint describes the host and port of the leader.
     * @param callback callback
     */
    void selfElect(final Endpoint endpoint, final Callback<Boolean> callback);

    /**
     *
     * This will send leadership changes as the occur over the stream.
     *
     * @param callback callback returns new leader.
     */
    void leadershipChangeNotice(final Stream<Endpoint> callback);

    /**
     *
     * This will come back quickly with a new Leader.
     * If no Endpoint is returned in the callback then there is no leader.
     *
     * @param callback callback returns new leader.
     */
    void getLeader(final Callback<Endpoint> callback);


}

```

To simulate that for integration testing, we use this mock LeaderElector. 

#### Using a test LeaderElector stream for integration testing
```

    private fun createLeaderElector(): Supplier<LeaderElector> {
        return Supplier {
            object : LeaderElector {
                override fun leadershipChangeNotice(stream: Stream<Endpoint>?) {
                    logger.info("Leader notice registered")
                    val idOfServer = Identity()
                    stream?.reply(Endpoint(idOfServer.host, idOfServer.servicePort))
                    Thread({
                        Thread.currentThread().isDaemon = true
                        while (true) {
                            Thread.sleep(1000 * 10)
                            stream?.reply(Endpoint(idOfServer.host, idOfServer.servicePort))
                        }
                    })
                }

                override fun selfElect(endpoint: Endpoint?, callback: Callback<Boolean>?) {
                    logger.info("Self elect was called")
                    callback?.resolve(true);
                }

                override fun getLeader(callback: Callback<Endpoint>?) {
                    logger.info("Self elect was called")
                    val idOfServer = Identity()
                    callback?.resolve(Endpoint(idOfServer.host, idOfServer.servicePort))
                }
            }
        }
    }
```



        