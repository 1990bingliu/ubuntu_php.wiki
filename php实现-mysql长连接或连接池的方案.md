1. 会用mysql_pconnect 函数连接
2. mysql -> my.cnf修改配置：
```
[mysqld]

interactive_timeout =60 // 交互连接（mysql-client）的过期时间。
wait_timeout =30 // 长连接的过期时间时间。 这个一定要改啊！默认是8个小时。 如果请求量大点，很快连接数就占满了。
max_connections = 100 //最大连接数，可以认为是连接池的大小
```

3. php.ini 修改：
```
[MySql]
mysql.allow_persistent = On
mysql.max_persistent = 99 // 要小于mysql配置的最大连接数
mysql.max_links = 99 
```