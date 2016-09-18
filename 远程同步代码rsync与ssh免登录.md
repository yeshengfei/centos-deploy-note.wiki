远程同步代码

    rsync -avI dirA/ ubuntu@[your ip]:dirC/


ssh免登录

    ssh-keygen //创建一对钥匙
    ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@[target ip]

