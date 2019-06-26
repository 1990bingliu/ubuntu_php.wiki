# 1、安装ziplib库
step.1 下载安装
```
cd ~
wget https://nih.at/libzip/libzip-1.2.0.tar.gz
tar -zxvf libzip-1.2.0.tar.gz
cd libzip-1.2.0
./configure 
sudo make 
sudo make install 
```

# 2、ZipArchive 压缩类拓展

step.1 安装zipArchive
``` console
cd ~
wget http://pecl.php.net/get/zip
tar -zxvf zip
cd zip-x.x.x
phpize
./configure
sudo make
sudo make install
```

step.2 配置php.ini
``
extension=zip.so
``

step.3 重启apache2
``
sudo service apache2
``