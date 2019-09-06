生成一个范围[i,j]内的随机数:
```sql
 FLOOR(i + RAND() * (j – i + 1))
```

`UNIX_TIMESTAMP`函数: 把日期

生成指定日期范围内的随机时间(ex: 2019/08/01 - 2019/08/30):
```sql
FROM_UNIXTIME(
	FLOOR(
		UNIX_TIMESTAMP('2019-08-01 00:00:00') + 
		RAND() * (
			UNIX_TIMESTAMP('2019-08-30 00:00:00') - UNIX_TIMESTAMP('2019-08-01 00:00:00')
		)
	)
)
```