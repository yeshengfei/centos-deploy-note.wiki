参考链接
https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/


1. wget来下载rpm到本地  https://repo.mysql.com//mysql57-community-release-el7-11.noarch.rpm
2. rpm -Uvh mysql57-community-release-el7-11.noarch.rpm
3. yum repolist all | grep mysql  可以查看mysql的可安装包版本，覆盖了极多的版本号
4. yum-config-manager --disable mysql57-community
   yum-config-manager --enable mysql56-community
5. yum repolist enabled | grep mysql  查看当前激活的版本
6. yum install mysql-community-server 安装mysql