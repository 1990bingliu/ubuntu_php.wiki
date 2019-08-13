### swoole及workerman
swoole及workerman都可实现php的socket编程。swoole是以php拓展的形式存在，本身是用C开发的，不依赖其它拓展库，效率更高。

workerman是一个纯PHP编写的socket框架，与swoole功能相同，使用更友好方便。但是效率自然没swoole编写的高效。但是不能简单的通过C与PHP来进行比较效率。对一般的应该，workerman与swoole相差不了多少。


### workerman及phpsocket.io及socket.io.js
phpsocket.io是基于workerman来开发使用的，phpsocket.io是socket.io的php版实现，可用来代替node.js的socket.io，与客户端进行通讯（如：socket.io.js）。

为使用不直接用workerman呢，这是因为，有时客户端不支持某些协议，而用phpsocket.io会自动兼容浏览器的协议。比如，不支持websocket则自动使用http长连接进行通讯，而这些对客户端来会是透明的。

这就是phpsocket.io的应用价值。