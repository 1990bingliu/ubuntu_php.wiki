### php可以实现连接池吗？
这个部我网上查了很多资料，各种评论，算是有了一点个人总结看法了。 - 答案是肯定的，但是不优雅。
```
解答这个问题，首先是需要了解php的运行机制。php是解释型脚本语言，客户端发出http后，到达apache2，
apache调用php解析器，完成解析后，释放内存，是完全释放内存解析脚本过程中产生的所有内存，不管你是全局变量也好，静态变量也好，统统都被释放了，所以一般情况是无法实现内存池的。

但是可以通过第三方插件，即扩展php插件，使php与mysql建立连接后，常驻内存。当再有新的http请求到来时，则可以直接复用内存中的mysql连接。
或者使用php的 mysql库函数 即mysql_pconnect 长链接函数。

所以php要想实现连接，确实不像java那样优雅

```


1. 使用mysql_pconnect 函数连接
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