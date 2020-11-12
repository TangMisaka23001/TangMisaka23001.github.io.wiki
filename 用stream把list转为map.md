```java
public Map<Long, Account> getIdAccountMap(List<Account> accounts) {
    return accounts.stream().collect(Collectors.toMap(Account::getId, Function.identity()));
}
```
有重复键的情况,使用合并函数:
```java
public Map<String, Account> getNameAccountMap(List<Account> accounts) {
    return accounts.stream().collect(Collectors.toMap(Account::getUsername, Function.identity(), (key1, key2) -> key2));
}
```

```
vmess://ew0KICAidiI6ICIyIiwNCiAgInBzIjogIiIsDQogICJhZGQiOiAid3d3LmJpbGliaWxsLnNpdGUiLA0KICAicG9ydCI6ICI0NDMiLA0KICAiaWQiOiAiMDllNmM0NzAtZDRlMy00OTAwLThjNjAtNjY5MjZjNmExMWRkIiwNCiAgImFpZCI6ICI2NCIsDQogICJuZXQiOiAid3MiLA0KICAidHlwZSI6ICJub25lIiwNCiAgImhvc3QiOiAid3d3LmJpbGliaWxsLnNpdGUiLA0KICAicGF0aCI6ICIvMTc3YjQyZi8iLA0KICAidGxzIjogInRscyINCn0=
```