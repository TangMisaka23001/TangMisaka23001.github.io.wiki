```yml
spring:
  mvc:
    throw-exception-if-no-handler-found: true
  resources:
    add-mappings: false
```

```java
@ExceptionHandler(NoHandlerFoundException.class)
    @ResponseStatus(value = HttpStatus.NOT_FOUND)
    public JSONObject handle404(NoHandlerFoundException e) {
        // handle 404
        return;
    }
```