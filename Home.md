Welcome to the centos-deploy-note wiki!


[安装 php5.6](http://www.blogjava.net/nkjava/archive/2015/01/20/422289.html)

[安装 mysql5.6](http://www.cnblogs.com/njl041x/p/6204087.html) (并且通过 rpm -ihv MySQL-shared-compat来安装兼容插件，解决yum conflict)

[redis安装](http://blog.csdn.net/ludonqin/article/details/47211109)

[centos 6.x  LAMP](http://www.thinkcmf.com/topic/topic/index/id/179.html)
>   由于安装php插件会遇上证书问题，所以需要额外一个如下的操作 
    yum install ca-certificates

[安装高版本gcc] (http://www.cnblogs.com/lzpong/p/5755678.html)

[redis的基础安装] (http://www.cnblogs.com/fhen/p/6039722.html)

    sudo pecl install redis  //php.ini中需要增加一个扩展依赖extension=redis.so

[直接安装nodejs二进制编码包](http://jingyan.baidu.com/article/b0b63dbf1f95f14a483070e9.html)

[nodejs pm2](http://www.jianshu.com/p/fdc12d82b661)

[额外参考信息](http://blog.techbeta.me/2015/10/nodejs-install-in-linux/)

软链添加  
```bash
    $ xz -d node-v8.12.0-linux-x64.tar.xz  
    $ tar xvf node-v8.12.0-linux-x64.tar   
    $ sudo ln -s /opt/node/node4.1.0/bin/node /usr/bin/node  
    $ sudo ln -s /opt/node/node4.1.0/bin/npm /usr/bin/npm
```

docker-compose 安装
依赖 python pip

```bash
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py
# 忽略centos中的 requests 冲突
pip install docker-compose --ignore-installed requests
```


[nodejs 与nginx的代理配置](https://www.sep.com/sep-blog/2014/08/20/hosting-the-node-api-in-nginx-with-a-reverse-proxy/)

[mongodb安装](http://blog.csdn.net/leshami/article/details/53171375)

[mongodb - php](http://stackoverflow.com/questions/39311011/can-not-connect-to-mongodb-from-php)

[nginx 的二级域名跨域访问配置](http://blog.csdn.net/newjueqi/article/details/51385657)

[pecl的运行各种warning警告解决。去除配置中一个 -n](http://serverfault.com/questions/589877/pecl-command-produces-long-list-of-errors)

[云硬盘挂载与磁盘分区](http://jingyan.baidu.com/article/48b37f8d393e9c1a65648847.html)
[云硬盘硬盘扩容](https://www.qcloud.com/document/product/362/2929)

[composer中国镜像优化](http://pkg.phpcomposer.com)

[centos添加用户](http://blog.csdn.net/neal_ke/article/details/46291437)

[nginx openssl 安全配置](http://www.oschina.net/translate/strong_ssl_security_on_nginx)

[mysql数据迁移](http://www.jb51.net/article/97179.htm)

[安装xcache](https://segmentfault.com/a/1190000005668304)
注意要通过phpize来生成配置文件


[ngrok的内网穿透解决方案](https://xicheng412.github.io/2016/09/27/ngrok-config/)
[ngrok的内网穿透方案参考二](http://blog.csdn.net/lw_chen/article/details/53419665)


[centos 6.5 + php7](http://blog.csdn.net/boolbo/article/details/52353042)