# grep
示例:
```
grep "str" file
```
常用的参数:
* -A<n> 显示查找到的内容和之后的n行
* -B<n> 与上面命令相反,显示之前n行
* -i 忽略大小写
* -o 只显示匹配的部分
* -c 统计匹配的字符串出现次数


匹配IP:
```
grep "[[:digit:]]\{1,3\}\.[[:digit:]]\{1,3\}\.[[:digit:]]\{1,3\}\.[[:digit:]]\{1,3\}"
```

统计出现次数(借助wc命令):
```
grep str filename | wc -l
```

分组统计(使用awk命令):
```
# [$1] 为需要统计的参数的位置 按空格分隔计算位置
awk '{a[$1]=a[$1]+1}END{for (i in a)print i,a[i]}'
```
分组统计+排序
```
awk '{if($1){a[$1] += $2;}} END{for(i in a){print i":"a[i]}} ' test.txt |sort -nk 2
```

# zgrep
对`.gz`后缀的文件使用
```
zgrep "str" file.gz
```
# zcat
对`.tar.gz`后缀文件使用
```
zcat file | grep str
```