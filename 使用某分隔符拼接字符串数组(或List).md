org.apache.commons.lang.StringUtils:
```java
StringUtils.join(array, "-")
```
com.google.common.base.Joiner:
```java
Joiner.on('-').join(array); 
```
特殊情况:
```java
Joiner.on(' ').skipNulls().join(1, null, 3); //1 3
Joiner.on(' ').useForNull("None").join(1, null, 3); //1 None 3
```