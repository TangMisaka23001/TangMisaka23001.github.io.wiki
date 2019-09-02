安装ntpdate
```
yum install ntpdate -y
```
设置同步
```
ntpdate cn.ntp.org.cn
```
设置定时自动同步(每天23:59)
```
crontab -e
59 23 * * * ntpdate cn.ntp.org.cn
```