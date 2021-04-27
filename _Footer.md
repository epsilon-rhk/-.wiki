



# linux 开启 coredump

```shell
# 临时
ulimit -c
unlimited

# 文件
/etc/profile

ulimit -S -c unlimited > /dev/null 2>&1
source /etc/profile

echo "0xff" > /proc/$bvrouter进程号/coredump_filter
杨涛
每次启动bvrouter后执行， 最后cat再确认下

cat /proc/39163/coredump_filter
00000033
echo "0xff" > /proc/39163/coredump_filter
cat /proc/39163/coredump_filter
000000ff
```

## 参考

[开启core]: 
https://www.cnblogs.com/sky-heaven/p/8426929.html