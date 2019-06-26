### 拷贝 zip.so 并在php.ini上启用后，不能使用

## 尝试一：

1. 通过phpinfo();查看未，没有zip模块；与是直接拷贝zip.so到`/usr/lib/php/20151012/`

2. 打开php.ini 文件`/etc/php/7.0/apache2/php.ini` 添加`extension=zip.so`

3. 重启apache2，再次查看phpinfo(); 模块并未启动

## 尝试二：

1. 因看查看安装ZipArchive前，需要先安装libzip库（需要手动编译安装的那个），于是猜想能不能直接把编译后的libzip.so用上
发现libzip.so不是php模块的。于是又想，有没有apt能直接安装的，于是找到`apt install libzip-dev`

2. 安装完libzip-dev后，再查看phpinfo();还是没出现zip模块

3. 没办法，只能老老实实使用安先安装libzip库
 