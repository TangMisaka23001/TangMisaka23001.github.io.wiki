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