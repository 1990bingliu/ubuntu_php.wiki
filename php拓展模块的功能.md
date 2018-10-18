# php拓展模块的功能
将没用的php拓展关闭，可以节省许多内存，一般一个apache进程约20M，关闭不必要的php拓展后，可减小每个apache线程内存暂用量。

每个apache进程减少后，意味着可开更多的进程，启动速度更快，处理更多的并发量。

# php拓展模块功能如
查看当前启动的php模块指令 `$ php -m`

```
[PHP Modules]
calendar     #
Core         #
ctype        #
curl         #
date         #
dom          #
exif         #
fileinfo     #
filter       #
ftp          #
gd           # 处理图片的模块
gettext      #
hash         #
iconv        #
json         #
libxml       #
mbstring     #
mcrypt       #
mysqli       #
mysqlnd      #
openssl      #
pcntl        #
pcre         #
PDO          #
pdo_mysql    #
Phar         #
posix        #
readline     #
Reflection   #
session      #
shmop        #
SimpleXML    #
sockets      #
SPL          #
standard     #
sysvmsg      #
sysvsem      #
sysvshm      #
tokenizer    #
wddx         #
xml          #
xmlreader    #
xmlwriter    #
xsl          #
Zend OPcache #
zlib         #
```