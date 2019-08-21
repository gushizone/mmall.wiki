本 wiki 环境为 `CentOS 6.8` 。

> [相关资源下载](http://learning.happymmall.com/)

若配置完成，可使用以下脚本，启动相关服务。

```bash
# 启动脚本
# nginx -s reload
$ sudo /usr/local/nginx/sbin/nginx

# tomcat
$ sudo /developer/apache-tomcat-7.0.73/bin/startup.sh

# vsftpd
$ sudo service vsftpd restart
```

# 准备工作

##  **`Linux`**

查看服务器 ip 。

```bash
$ ipconfig
#  ... inet addr:192.168.1.134 ...
```

虚拟机推荐设置 `静态IP`

> `dhcp` : 路由和网关都会自适应。
>
> `static` : 静态路由，网关不会变。

```bash
$ cd /etc/sysconfig/network-scripts/
$ vi ifcfg-eth0
====================================
BOOTPROTO="static"
IPADDR="192.168.1.134"
ONBOOT="yes"
====================================
$ sudo service network restart
```

## **`客户端`**

登录服务器。

> Mac 自带Shell 即可； Windows 推荐 `Xshell` 。

```bash
$ ssh gushi@192.168.1.134
```

```bash
# 根目录下建立开发目录
$ cd /
$ sudo mkdir developer

$ ll

# $ sudo mv ~/developer /
```

**用户授权**

修改文件后，使用 `sudo` 即可获取 `root` 用户权限。

```bash
$ vi /etc/sudoers
=========================================
## Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
user   ALL=(ALL)       ALL
=========================================
```

# 修改软件源

改用阿里的软件源，参考： [https://opsx.alibaba.com/mirror](https://opsx.alibaba.com/mirror)

```bash
# 修改软件源 （ 实际配置，以 https://opsx.alibaba.com/mirror 为准 ）。
$ sudo wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo
```

生成缓存。

```bash
$ yum makecache
```

# JDK

**查询和删除 JDK**

```bash
# 查看当前 jdk
$ rpm -qa | grep jdk

# 删除查询存在jdk（y）
$ sudo yum remove [详细名称]

# 验证当前 jdk
$ java -version
```

**安装 JDK**

>  进入 [Oracle官网](https://www.oracle.com/cn/downloads/) ，使用浏览器下载需要软件，完成认证开始下载后，获取相关链接。

```bash
# 下载 Oracle JDK
$ sudo wget [地址]

# 下载文件名如包含认证信息，可重命名
# mv jdk-8u211-linux-x64.rpm?AuthParam=1556707371_2168f57e84a9cc5e21aade3cd2dfaf3c jdk-8u211-linux-x64.rpm

# 授权
sudo chmod 777 jdk-8u211-linux-x64.rpm

# 解压安装
$ sudo rpm -ivd jdk-8u211-linux-x64.rpm

# 安装位置
$ cd /usr/java/jdk1.8.0_211-amd64

# 配置环境变量(文件尾追加内容)
$ sudo vim /etc/profile
============================
export JAVA_HOME=/usr/java/jdk1.8.0_211-amd64
export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$JAVA_HOME/bin:$PATH
============================

# 使配置生效
$ source /etc/profile

# 验证
$ java -version
```

# Tomcat

```bash
# 下载
$ wget http://learning.happymmall.com/tomcat/apache-tomcat-7.0.73.tar.gz

# 解压
$ tar -zxvf apache-tomcat-7.0.73.tar.gz

# 修改字符编码
$ cd apache-tomcat-7.0.73
$ sudo vim conf/server.xml
# 输入/8080搜索，
===================
URIEncoding="UTF-8"
===================

# 配置环境变量
$ sudo vim /etc/profile
============================
export CATALINA_HOME=/developer/apache-tomcat-7.0.73
============================
# 使配置生效
$ source /etc/profile

# 启动验证
$ cd bin/
$ sudo ./startup.sh
```

```bash
# 打开centOs防火墙端口
$ sudo vi /etc/sysconfig/iptables
===============================================================
# tomcat
-A INPUT -m state --state NEW -m tcp -p tcp --dport 8080 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 3306 -j ACCEPT
# 一定要在以下内容之前！
-A INPUT -j REJECT --reject-with icmp-host-prohibited
-A FORWARD -j REJECT --reject-with icmp-host-prohibited
COMMIT
==============================================================
# 重启生效
$ sudo service iptables restart
```

```bash
# 防火墙的关闭与开启(可以暴力判断是否是防火墙问题)
$ sudo service iptables stop
$ sudo chkconfig iptables on
```

**实时打印 Tomcat 日志**

```bash
# 实时打印 Tomcat 日志
$ cd apache-tomcat-7.0.73/logs
$ tail -f catalina.out
```

# Maven

```bash
# 下载
$ sudo wget http://learning.happymmall.com/maven/apache-maven-3.0.5-bin.tar.gz
# 解压
$ sudo  tar -zxvf apache-maven-3.0.5-bin.tar.gz

# 设置环境变量
$ sudo vim /etc/profile
=============================================
export MAVEN_HOME=/developer/apache-maven-3.0.5
export PATH=$JAVA_HOME/bin:$MAVEN_HOME/bin:$PATH
=============================================
# 使生效
$ source /etc/profile

# 验证
$ mvn -version
```

# Vsftpd

**vsftpd** : "very secure FTP daemon" 的缩写，是一个免费的，开源的 ftp 服务器软件。小巧轻快，安全易用，支持虚拟用户，支持带宽限制等功能。

```bash
# 检查是否安装
$ rpm -qa| grep vsftpd

# 安装
$ sudo yum -y install vsftpd
# 创建上传目录
$ cd /
$ sudo mkdir ftpfile
$ cd ftpfile

# 创建匿名用户（可以上传，不能登陆）
$ sudo useradd ftpuser -d /ftpfile/ -s /sbin/nologin
$ sudo chown -R ftpuser.ftpuser /ftpfile/
# 设置密码（提示密码过于简单，重复输入即可）
$ sudo passwd ftpuser
```

```bash
# vsftpd 配置
$ whereis vsftpd
$ sudo vim /etc/vsftpd/vsftpd.conf
==============================================
# 修改关闭匿名访问
anonymous_enable=NO

# /banner修改首页信息，并指定目录，使用本地时间
ftpd_banner=Welcome to happymmall FTP service.
local_root=/ftpfile
anon_root=/ftpfile
use_localtime=YES

# 被动模式使用端口范围最小值/最大值
pasv_min_port=61001
pasv_max_port=62000

# 设置是否启用chroot_list_file配置项指定的用户列表文件
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd/chroot_list
==============================================

# 添加用户列表
$ cd /etc/vsftpd/
vsudo vim chroot_list
==========
ftpuser
==========

# 重启服务
$ sudo service vsftpd restart
```

```bash
# 防火墙配置
$ sudo vi /etc/sysconfig/iptables
=========================================
# vsftpd
-A INPUT -p TCP --dport 61001:62000 -j ACCEPT
-A OUTPUT -p TCP --sport 61001:62000 -j ACCEPT

-A INPUT -p TCP --dport 20 -j ACCEPT
-A OUTPUT -p TCP --dport 20 -j ACCEPT
-A INPUT -p TCP --dport 21 -j ACCEPT
-A OUTPUT -p TCP --dport 21 -j ACCEPT
=========================================
# 重启服务
$ sudo service iptables restart
```

```bash
# 新建首页
vsudo vim index.html
===============
here is ftpfile
/ftpfile
===============

# 浏览器测试 ftp:ip
```

> 若进入目录看不得文件，修改一下配置。

```bash
# 若进入目录看不得文件
$ sudo vim /etc/selinux/config
=============================
SELINUX=disabled
=============================
# 重启
$ reboot
```

# Nginx

**Nginx** : 是轻量级的 Web 服务器，也是一款反向代理服务器。 

```bash
# 相关依赖安装
$ sudo yum install gcc-c++
$ sudo yum install pcre-devel
$ sudo yum install zlib zlib-devel
$ sudo yum install openssl openssl-devel

# 下载，解压
# http://nginx.org/en/download.html
$ wget http://nginx.org/download/nginx-1.10.3.tar.gz
$ tar -zxvf nginx-1.10.3.tar.gz

# 安装
$ cd nginx-1.10.3
$ ll
$ sudo ./configure
$ sudo make
$ sudo make install

# 运行
$ whereis nginx
# nginx: /usr/local/nginx
$ cd /usr/local/nginx
$ sudo ./nginx

# 查看进程
$ $ ps aux| grep nginx
```

```bash
# 修改防火墙
$ sudo vi /etc/sysconfig/iptables
==============================
# ngnix
-A INPUT -p TCP --dport 80 -j ACCEPT
==============================
$ sudo service iptables restart

# 浏览器验证 http://ip
```

```bash
# 修改配置
$ cd /usr/local/nginx/conf

$ vim nginx.conf
==========================
# vhost
include vhost/*.conf;
==========================

$ mkdir vhost
```

## 配置 : 指向端口

```bash
$ vi tomcat.mmall.com.conf
```

```bash
server {
    listen 80;
    autoindex on;
    server_name tomcat.mmall.com;
    access_log /usr/local/nginx/logs/access.log combined;
    index index.html index.htm index.jsp index.php;
    #error_page 404 /404.html;
    if ( $query_string ~* ".*[\;'\<\>].*" ){
        return 404;
    }
    location / {
        proxy_pass http://127.0.0.1:8080;
        add_header Access-Control-Allow-Origin *;
    }
}
```

## 配置 : 指向目录

```bash
$ vi image.mmall.com.conf
```

```bash
server {
    listen 80;
    autoindex off;
    server_name image.mmall.com;
    access_log /usr/local/nginx/logs/access.log combined;
    index index.html index.htm index.jsp index.php;
    #error_page 404 /404.html;
    if ( $query_string ~* ".*[\;'\<\>].*" ){
        return 404;
    }

    location ~ /(mmall_fe|mmall_admin_fe)/dist/view/* {
        deny all;
    }

    location / {
        root /ftpfile/img;
        add_header Access-Control-Allow-Origin *;
    }
}
```

## 验证

```bash
# 重启 nginx
$ sudo nginx -s reload
```

> **如果是在虚拟环境下，需要修改本地 `hosts`。** 

```bash
# dev
192.168.1.134 tomcat.mmall.com
192.168.1.134 image.mmall.com
```

```bash
# 浏览器验证

# tomcat 首页
tomcat.mmall.com

# 首页403，内部文件可视。
image.mmall.com
image.mmall.com/test.jpg
```















