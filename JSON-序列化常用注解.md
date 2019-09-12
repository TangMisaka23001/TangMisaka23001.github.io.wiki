序列化时不返回null的字段(注解在类上):
```java
@JsonInclude(JsonInclude.Include.NON_NULL)
```
指定某个参数不序列化:
```java
@JSONField(serialize = false)
```
使用fastJSON的时候不生效,换用下面注解:
```java
@JsonIgnore
```