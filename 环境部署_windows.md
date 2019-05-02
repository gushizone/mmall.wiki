> [相关资源下载](http://learning.happymmall.com/)

# 搭建图片服务器

本项目使用 `nginx` + `ftpserver` 的方式配置图片服务器。

> 本地配置需要修改 `host` ：`C:\Windows\System32\drivers\etc\hosts` 或 `/etc/hosts` 。

```bash
# nginx 
127.0.0.1 img.happymmall.com
127.0.0.1 tomcat.imooc.com
```

## FTPServer

> 支持文件传输，配置在图片服务器上。

**验证配置成功**

启动 `ftpServer` ，本地访问`ftpServer首页` [ftp://localhost/](ftp://localhost/) 。

通过Config.ini设置默认配置信息（确保目录存在）。

## Nginx

> 反向代理服务器，配置在应用服务器上。

> **`正向代理`** 代理的对象是客户端。
>
> **`反向代理`** 代理的对象是服务端。
>
> 一般用来做负载均衡。

**验证启动成功**

启动 `nginx` ，本地访问 `nginx首页` ： [127.0.0.1](127.0.0.1) 。

```wiki
# 测试hosts（若nginx屏蔽首页，会显示 403 Forbidden）
http://img.happymmall.com/

# 测试图片，目录转发
http://img.happymmall.com/boy.jpg

# 测试反向代理，域名转发/IP端口转发
http://tomcat.imooc.com/
```

使配置生效

```bash
# cmd 验证配置文件
nginx.exe -t
###########################################################
# nginx: the configuration file nginx.conf syntax is ok   
# nginx: configuration file nginx.conf test is successful
###########################################################

# 重新加载（可能需要重启电脑）
nginx.exe -s reload
```

### `nginx.conf`

> **主配置** ：路径： `nginx/conf/nginx.conf` 。

````bash
# vhost
# 添加配置虚拟域名转发配置文件
# 在vhost目录下统一管理，使用不同文件配置不同的虚拟域名
include vhost/*.conf;
````

### `image.mmall.com.conf`

> **图片服务器配置** ：转向目录的反向代理。
>
> 路径： `nginx/conf/vhost/image.mmall.com.conf`

````bash
# 修改监听端口，关闭自动索引目录，域名，日志位置，指向目录位置
# 如果开启自动索引目录，可以看到所有内容，类似ftp，这里是图片服务器，不需要
# 首页img.happymmall.com会403，但其中的内容依然可以访问。
# 注意在win下C:\fileRepo\img而不是C:\fileRepo\img\
server {
    listen 80;
    autoindex off;
    server_name img.mmall.com;
    access_log C:\fileRepo\log\access.log combined;
    index index.html index.htm index.jsp index.php;
    #error_page 404 /404.html;
    if ( $query_string ~* ".*[\;'\<\>].*" ){
        return 404;
    }

    location ~ /(mmall_fe|mmall_admin_fe)/dist/view/* {
        deny all;
    }

    location / {
        root C:\fileRepo\img;
        add_header Access-Control-Allow-Origin *;
    }
}
````

### `tomcat.mmall.com.conf`

> **Tomcat配置** ：配置http端口转发，避免与nginx冲突。
>
> 路径： `nginx/conf/vhost/tomcat.mmall.com.conf`

````bash
server {
    listen 80;
    autoindex on;
    server_name tomcat.mmall.com;
    access_log C:\fileRepo\log\access.log combined;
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
````

