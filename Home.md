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

我们需要使用以下命令对MySQL进行一些配置：
  sudo /usr/bin/mysql_secure_installation
下面是配置的过程：
由于我们是新安装的MySQL, root密码为空即可，直接输入回车.
Enter current password for root (enter for none): 
OK, successfully used password, moving on...
然后弹窗会提示让你输入root密码，那么输入一个密码即可.
CentOS会继续配置一些内容，当然都比较简单的，按照提示即可.
我们只需要给出 yes 或者 no。最后，MySQL将应用我们所做的配置。

2。安装 Nginx
使用 yum 安装 Nginx：
sudo yum install nginx -y
修改 /etc/nginx/conf.d/default.conf 

示例代码：/etc/nginx/conf.d/default.conf
server {
    listen       80 default_server;
    # listen       [::]:80 default_server;
    server_name  _;
    root         /usr/share/nginx/html;
 
    # Load configuration files for the default server block.
    include /etc/nginx/default.d/*.conf;
 
    location / {
    }
 
    error_page 404 /404.html;
        location = /40x.html {
    }
 
    error_page 500 502 503 504 /50x.html;
        location = /50x.html {
    }
 
}
修改完成后，启动 Nginx：
nginx
此时，可访问实验机器外网 HTTP 服务（http://<您的 CVM IP 地址>）来确认是否已经安装成功。
将 Nginx 设置为开机自动启动：
chkconfig nginx on

3。使用 yum 安装 PHP：

sudo yum install php-fpm php-mysql -y
安装之后，启动 PHP-FPM 进程：

sudo service php-fpm start
启动之后，可以使用下面的命令查看 PHP-FPM 进程监听哪个端口 [?]

sudo netstat -nlpt | grep php-fpm
把 PHP-FPM 也设置成开机自动启动：

sudo chkconfig php-fpm on
4。安装 WordPress
配置好 LNMP 环境后，继续使用 yum 来安装 WordPress：

sudo yum install wordpress -y
安装完成后，就可以在 /usr/share/wordpress 看到 WordPress 的源代码了。

配置数据库：
mysql -u root -p
CREATE DATABASE wordpress;
CREATE USER wordpressuser@localhost;
设置用户密码：
SET PASSWORD FOR wordpressuser@localhost= PASSWORD("password");
通过向新用户授予所有权限来完成。没有这个命令，wordpress安装程序将无法启动
GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@localhost IDENTIFIED BY 'password';
更新上述所有配置，并且生效：
FLUSH PRIVILEGES;
然后退出MySQL命令终端：
exit

 5.然后打开wordpress配置文件：
vim ~/wordpress/wp-config.php
查找包含以下字段的部分，并以正确的名称替换数据库，用户名和密码：
// ** MySQL settings - You can get this info from your web host ** //
/** WordPress 数据库名 */
define('DB_NAME', 'wordpress');
 
/** MySQL 数据库用户名 */
define('DB_USER', 'wordpressuser');
 
/** MySQL 数据库密码 */
define('DB_PASSWORD', 'password');
然后保存退出。

6.配置 Nginx
WordPress 已经安装完毕，我们配置 Nginx 把请求转发给 PHP-FPM 来处理
首先，重命名默认的配置文件：
cd /etc/nginx/conf.d/
mv default.conf defaut.conf.bak
在 /etc/nginx/conf.d 创建 wordpress.conf 配置，参考下面的内容：

示例代码：/etc/nginx/conf.d/wordpress.conf
server {
    listen 80;
    root /usr/share/wordpress;
    location / {
        index index.php index.html index.htm;
        try_files $uri $uri/ /index.php index.php;
    }
    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    location ~ .php$ {
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
}
配置后，通知 Nginx 进程重新加载：
nginx -s reload
7.然后打开浏览器输入自己的IP/域名按着系统提示就可以完成安装了