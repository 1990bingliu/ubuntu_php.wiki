一个php-cgi进程,大概占用多少内存呢,大概是20MB(具体的要看你的php加载了多少模块)。可以通过pmap指令查看哪些地方占用了内存。所以,尽量不要加载不必要的php扩展模块,可以减少不必要的内存浪费。 

# 笔记
1. CGI、FastCGI、PHP-CGI、PHP-FPM，与PHP有什么关系

CGI通用网关接口（Common Gateway Interface/CGI）,CGI 和 FastCGI 是一种通信协议规范，不是一个实体;

php-cgi则是php程序的解析器(只是一个CGI程序)，用于解析PHP代码,它就是用来实现CGI的程序；

PHP-FPM即FastCGI进程管理器（php-FastCGI Process Manager)），它用来实现FastCGI，用于管理启动一个master进程和多个worker进程的程序，master加载一个php.ini及相关组件，根据请求动态启动worker及回收worker进程序(默认会启动php.ini中配置的固定数worker)

一个php-cgi进程,大概占用多少内存呢,大概是20MB(具体的要看你的php加载了多少模块)。可以通过pmap指令查看哪些地方占用了内存。所以,尽量不要加载不必要的php扩展模块,可以减少不必要的内存浪费。 

2. apache之CGI、mod_php、mod_fcgid、php-fpm模式

CGI 执行过程：http>apache>php.ini>dll|so扩展>解析php>

mod_php 执行过程：启动apache时，只加载一次php.ini及扩展模块加载，

mod_fcgid/mod_fastcgi 执行过程： 

php-fpm执行过程：

以CGI方式运行PHP，意味着apache需要知道PHP执行文件的位置，然后apache才能运行PHP，当我们浏览一个页面时，apache会去调用php可执行文件来解析，这时PHP需要读取配置文件(php.ini)，加载配置文件中启用的所有扩展模块，然后开始解析php脚本，每次浏览页面都要重复上面的动作（读取配置文件->加载扩展模块->解析脚本）。

以mod_php模式运行PHP，意味着php是作为apache的一个模块来启动的，因此只有在apache启动的时候会读取php.ini配置文件并加载扩展模块，在apache运行期间是不会再去读取和加载扩展模块的，（这也是为什么当我们以这种模式运行PHP时每次修改php.ini的配置信息都需要重启apache来使配置生效）

显然使用mod_php的方式运行PHP效率更高，因为配置文件和扩展模块只会加载一次。因此我们应该优先使用这种方式运行PHP，只有频繁的改动php.ini配置，而又不想重启apache时才使用CGI模式。

