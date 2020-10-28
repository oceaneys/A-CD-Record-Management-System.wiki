### 软件安装
系统：CentOS Linux release 7.8

mysql server version: 5.7.32 MySQL Community Server (GPL)

1. 配置yum源
安装源  rpm -ivh http://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm

查看激活的mysql版本    yum repolist all | grep mysql ， 行末尾是enabled

具体安装方法查看帖子：https://cloud.tencent.com/developer/article/1441098

2. 安装
默认安装最稳定版本：yum install mysql-community-server    

### 软件初始化
1. service mysqld status/start
从日志中获取初始密码：cat /var/log/mysqld.log | grep "A temporary password"

2. 连接mysqld
mysql -u root -p，然后输入以上密码。

3. mysql在常规使用之前需要修改密码
SET password=PASSWORD('xxxxx');

### 基本使用


### 其他