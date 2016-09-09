#### TodoRepo interface
```java
public interface TodoRepo {
    Promise<Boolean> addTodo(Todo todo);
    ...
}
```

#### Using TodoRepo
```java
todoRep.loadTodos()
        .then(todos -> {
            logger.info("list todos");
            returnPromise.resolve(todos);
        })
        .catchError(error -> {
            logger.error("Unable to add todo to repo", error);
            returnPromise.reject("Unable to add todo to repo");
        })
        .invoke();
```

