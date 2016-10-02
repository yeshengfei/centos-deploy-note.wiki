远程同步代码

    rsync -avI --exclude ".git" dirA/ ubuntu@[your ip]:dirC/


ssh免登录

    ssh-keygen //创建一对钥匙
    ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@[target ip]

[mac下的ssh免密码登陆传送门](http://www.jianhui.org/mac-os-ssh-remote-authorized-key.html)

由于Ubuntu下已经有一个名叫node的库，因此Node.js在ubuntu下默认叫nodejs，需要额外处理一下

    http://stackoverflow.com/questions/18130164/nodejs-vs-node-on-ubuntu-12-04

    sudo ln -s /usr/bin/nodejs /usr/bin/node




[shell 判断目录是否存在](http://www.cnblogs.com/emanlee/p/3583769.html)

