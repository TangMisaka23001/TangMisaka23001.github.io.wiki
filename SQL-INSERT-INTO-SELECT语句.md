```sql
-- 全字段
INSERT INTO table2
SELECT * FROM table1;

--- 需要指定字段对应关系
INSERT INTO table2
(column_name(s))
SELECT column_name(s)
FROM table1;
```