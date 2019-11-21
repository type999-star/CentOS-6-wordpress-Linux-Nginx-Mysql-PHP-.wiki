在CentOS搭建wordpress之前，我们需要具备LNMP环境（Linux,Nginx,Mysql,PHP)
在搭建环境之前，我们先创建一个普通用户用来构建环境。
生产环境切记不用root用户。
创建好用户之后，开始安装相关软件，走起~
第一步：安装相关的软件仓库
我们将使用Yum安装所有必需的软件。但是，由于nginx不能直接从CentOS获得，我们需要安装epel源。
sudo yum install epel-release
第二步：安装MySQL
安装Mysql：
sudo yum install mysql-server
安装完成之后，重启一次MySQL：
sudo /etc/init.d/mysqld restart
命令窗口会提示：