一个php-cgi进程,大概占用多少内存呢,大概是20MB(具体的要看你的php加载了多少模块)。可以通过pmap指令查看哪些地方占用了内存。所以,尽量不要加载不必要的php扩展模块,可以减少不必要的内存浪费。 

# 笔记
1. CGI、FastCGI、PHP-CGI、PHP-FPM，与PHP有什么关系

CGI通用网关接口（Common Gateway Interface/CGI）,CGI 和 FastCGI 是一种通信协议规范，不是一个实体;

CGI
```
CGI使外部程序与Web服务器之间交互成为可能。CGI程序运行在独立的进程中，并对每个Web请求建立一个进程，这种方法非常容易实现，
但效率很差，难以扩展。面对大量请求，进程的大量建立和消亡使操作系统性能大大下降。此外，由于地址空间无法共享，也限制了资源重用。
```
FastCGI 
```
与为每个请求创建一个新的进程不同，FastCGI使用持续的进程来处理一连串的请求。这些进程由FastCGI服务器管理，而不是web服务器。 
当进来一个请求时，web服务器把环境变量和这个页面请求通过一个socket比如FastCGI进程与web服务器(都位于本地）或者一个TCP 
connection（FastCGI进程在远端的server farm）传递给FastCGI进程。
```

php-cgi与php-fpm 是两个实现fastcgi规范的实体；其中php-cgi是官方默认自带的，php-fpm则是第三方开发的（现在已被官方收编）

PHP-FPM即FastCGI进程管理器（php-FastCGI Process Manager)），它用来实现FastCGI，用于管理启动一个master进程和多个worker进程的程序，master加载一个php.ini及相关组件，根据请求动态启动worker及回收worker进程序(默认会启动php.ini中配置的固定数worker)

一个php-cgi进程,大概占用多少内存呢,大概是20MB(具体的要看你的php加载了多少模块)。可以通过pmap指令查看哪些地方占用了内存。所以,尽量不要加载不必要的php扩展模块,可以减少不必要的内存浪费。 

2. apache之CGI、mod_php、mod_fcgid、php-fpm模式

CGI 执行过程：
```
http.1>apache.1>php.ini>dll|so扩展>解析php
http.2>apache.2>php.ini>dll|so扩展>解析php
http.n>apache.n>php.ini>dll|so扩展>解析php
```
mod_php 执行过程：启动apache时，只加载一次php.ini及扩展模块加载：
```
http.1>apache.1>php解析器
http.2>apache.2>php解析器
http.n>apache.n>php解析器
```
mod_fcgid/mod_fastcgi 执行过程： 由
```
http.1>apache.1- ┐
http.2>apache.2- ┤-> fastcgi.1->php解析器
http.n>apache.n- ┘

http.1>apache.1- ┐
http.2>apache.2- ┤-> fastcgi.1->php解析器
http.n>apache.n- ┘

```
php-fpm执行过程：

以CGI方式运行PHP，意味着apache需要知道PHP执行文件的位置，然后apache才能运行PHP，当我们浏览一个页面时，apache会去调用php可执行文件来解析，这时PHP需要读取配置文件(php.ini)，加载配置文件中启用的所有扩展模块，然后开始解析php脚本，每次浏览页面都要重复上面的动作（读取配置文件->加载扩展模块->解析脚本）。

以mod_php模式运行PHP，意味着php是作为apache的一个模块来启动的，因此只有在apache启动的时候会读取php.ini配置文件并加载扩展模块，在apache运行期间是不会再去读取和加载扩展模块的，（这也是为什么当我们以这种模式运行PHP时每次修改php.ini的配置信息都需要重启apache来使配置生效）

显然使用mod_php的方式运行PHP效率更高，因为配置文件和扩展模块只会加载一次。因此我们应该优先使用这种方式运行PHP，只有频繁的改动php.ini配置，而又不想重启apache时才使用CGI模式。

以php-fpm运行，则意味着，web server服务器（apache）与php 解析器（fastcgi程序）分离，同时php-fpm模式下，会预先开启一些fastcgi进程，等待apahce提交过来的请求。这种效率又比mod_php模式更优（mod_php虽然配置文件.ini及php拓展模块只加载一次，但是每次请求都需要重头开始加载cgi程序来解析php）