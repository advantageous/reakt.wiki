```java
public interface TodoRepo {
    Promise<Boolean> addTodo(Todo todo);
    ...
}
...
todoRep.loadTodos()
        .then(todos -> {
            logger.info("list todos");
            promise.resolve(todos);
        })
        .catchError(error -> {
            logger.error("Unable to add todo to repo", error);
            promise.reject("Unable to add todo to repo");
        })
        .invoke();
```

