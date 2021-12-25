#  1、安装Nginx

## 1.安装pcre

1. wget http://downloads.sourceforge.net/project/pcre/pcre/8.45/pcre-8.45.tar.gz

   将pcre文件下载至/usr/src目录下

   ![image-20211220125606984](imgs/image-20211220125606984.png)

   ![image-20211220125848916](imgs/image-20211220125848916.png)

2. 解压压缩文件

   ```shell
   tar -xvf pcre-8.45.tar.gz
   ```

   ![image-20211220130007092](imgs/image-20211220130007092.png)

   ![image-20211220130032575](imgs/image-20211220130032575.png)

3. 进入解压后的目录 pcre-8.45，执行命令

   ```shell
   cd prce-8.45
   ./configure
   ```

   > 如果configure之后报错：error: You need a C++ compiler for C++ support.
   >
   > 需要先安装gcc编译器。
   >
   > yum install -y gcc gcc-c++

   ![image-20211220130150881](imgs/image-20211220130150881.png)

   ![image-20211220130209844](imgs/image-20211220130209844.png)

4. 安装命令

   ```shell
   make && make install
   ```

   ![image-20211220130516905](imgs/image-20211220130516905.png)

   ![image-20211220130545654](imgs/image-20211220130545654.png)



## 2.安装其他的依赖

```shell
yum -y install make zlib zlib-devel gcc-c++ libtool openssl openssl-devel
```

![image-20211220130818416](imgs/image-20211220130818416.png)

## 3.安装nginx

1. 下载nginx压缩包

   ```shell
   wget http://nginx.org/download/nginx-1.21.4.tar.gz
   ```

2. 解压压缩包

   ```shell
   tar -xvf nginx-1.21.4.tar.gz 
   ```

   ![image-20211220131527934](imgs/image-20211220131527934.png)

3. 进入压缩的目录，并执行检查、安装

   ```shell
   cd nginx-1.21.4/
   ./configure
   ```
   
   ![image-20211220131804829](imgs/image-20211220131804829.png)
   
   执行安装
   
   ```shell
   make && make install
   ```
   
   ![image-20211220131921094](imgs/image-20211220131921094.png)
   
4. 检查是否安装成功。

   进入/usr/local目录，是否有nginx目录。

   ```shell
   cd /usr/local
   ```

   ![image-20211220132027273](imgs/image-20211220132027273.png)

5. 运行nginx

   安装成功之后，在/usr/local/nginx中有sbin目录进入后启动nginx

   ```sh
   cd /usr/local/nginx/sbin/
   ls
   ./nginx # 启动命令
   ps -ef | grep nginx # 查看nginx是否启动
   ```

   ![image-20211220152620625](imgs/image-20211220152620625.png)

6. 查看配置文件

   ```sh
   cd /usr/local/nginx/conf
   vim nginx.conf
   ```

   默认为80端口。开启直接可以通过ip地址访问。

   ![image-20211220152855350](imgs/image-20211220152855350.png)

   输入q退出vim。

7. 查看linux的ip地址并访问。

   ```sh
   ifconfig
   ```

   ![image-20211220153939632](imgs/image-20211220153939632.png)

   正常访问

   > 如果访问不了，请开放端口或者关闭防火墙

   ```sh
   sudo firewall-cmd --add-port=80/tcp --permanent #开放80端口
   service firewalld stop # 关闭防火墙
   #修改完后需要重启防火墙
   firewall-cmd --reload
   ```

   

   ![image-20211220153949745](imgs/image-20211220153949745.png)



# 2、Nginx常用命令

## 1.nginx命令前提

使用nginx操作命令之前需要进入/usr/local/nginx/sbin目录

## 2.常用命令

### 1.查看版本号

```sh
./nginx -v
```

### 2.启动nginx

```sh
./nginx
```

### 3.关闭nginx

```sh
./nginx -s stop
```

### 4.重新加载nginx

```sh
./nginx -s reload
```



# 3、Nginx配置文件

## 1.配置文件位置

```sh
cd /usr/local/nginx/conf/nginx.conf
```

## 2.配置文件组成

1. 第一部分：全局块

   ​		从配置文件到events块之间的内容，主要会设置一些影响nginx服务器整体运行的配置指令，主要包括配置运行nginx服务器的用户（组）、允许生成的worker process数，进程PID存放路径、日志存放路径和类型以及配置文件的引入等。

   ```sh
   worker_processes 1;
   ```

   ​		表示Nginx服务器并发处理服务的关键配置，worker_processes值越大，可以支持的并发处理量也越多，但是会受到硬件、软件等设备的制约。

2. 第二部分：events块

   ```sh
   events {
       worker_connections  1024;
   }
   ```

   ​		events 块涉及的指令主要影响 Nginx 服务器与用户的网络连接，常用的设置包括是否开启对多 work_processes下的网络连接进行序列化，是否允许同时接收多个网络连接，选取哪种事件驱动模型来处理连接请求，每个 word_process 可以同时支持的最大连接数等。上述例子就表示每个 work_process 支持的最大连接数为 1024。

   ​		这部分的配置对Nginx的性能影响较大，在实际中应该灵活配置。

3. 第三部分：http块

   ```sh
   http {
       include       mime.types;
       default_type  application/octet-stream;
   
       sendfile        on;
       #tcp_nopush     on;
   
       #keepalive_timeout  0;
       keepalive_timeout  65;
   
       server {
           listen       80;
           server_name  localhost;
   
           location / {
               root   html;
               index  index.html index.htm;
           }
   
           error_page   500 502 503 504  /50x.html;
           location = /50x.html {
               root   html;
           }
       }
   }
   ```

   ​		这算是Nginx服务器配置中最频繁的部分，代理、缓存和日志定义等绝大多数功能和第三方模块的配置都在这里。

   ​		需要注意的是http块也可以包括http全局块、server块。

   - http块

     ​		http全局块配置的指令包括文件引入、MIME-TYPE定义、日志自定义、连接超时时间、单链接请求数上限等。

   - server块

     ​		这块和虚拟主机有密切关系，虚拟主机从用户角度看，和一台独立的硬件主机是完全一样的，该技术的产生是为了节省互联网服务器硬件成本。

     ​		每个 http 块可以包括多个server块，而每个server块就相当于一个虚拟主机。

     ​		而每个 server 块也分为全局server块，以及可以同时包含多个location块。

# 4、Nginx配置实例-反向代理1

## 1.准备工作

- 进入/usr/src目录下载tomcat

  ```sh
  wget http://dlcdn.apache.org/tomcat/tomcat-10/v10.0.14/bin/apache-tomcat-10.0.14.tar.gz
  #解压
  tar -xvf apache-tomcat-10.0.14.tar.gz
  ```

  进入tomcat目录中的bin目录中，启动tomcat

  ```sh
  ./startup.sh
  ```

- 开放端口

  ```sh
  firewall-cmd --add-port=8080/tcp --permanent
  #重启服务
  firewall-cmd --reload
  ```

- 查看已经开放的端口

  ```sh
  firewall-cmd --list-all
  ```

## 2.配置nginx

- 进入/usr/local/nginx/conf文件

  ```sh
  cd /usr/local/nginx/conf
  ```

- 用vi/vim编辑器打开nginx.conf

  ```sh
  vi nginx.conf
  ```

  在server的location中配置

  ```conf
  proxy_pass http://127.0.0.1:8080;
  ```

  ```conf
  http {
      include       mime.types;
      default_type  application/octet-stream;
  
      sendfile        on;
      #tcp_nopush     on;
  
      #keepalive_timeout  0;
      keepalive_timeout  65;
  
      server {
          listen       80;
          server_name  localhost;
  
          location / {
              root   html;
              proxy_pass http://127.0.0.1:8080;
              index  index.html index.htm;
          }
  
          error_page   500 502 503 504  /50x.html;
          location = /50x.html {
              root   html;
          }
      }
  }
  ```



# 5、Nginx配置实例-反向代理2

## 1、功能实现要求

访问http://127.0.0.1:9001/edu/ 转跳到127.0.0.1:8080

访问http://127.0.0.1:9001/vod/ 转跳到127.0.0.1:8081

## 2、准备工作

1. 准备两个tomcat服务器，一个8080端口，一个8081端口。

2. 拷贝一份tomcat，并修改该tomcat端口

   ```
   cd /usr/src/
   
   #创建文件夹tomcat8081
   mkdir tomcat8081
   
   #复制一份tomcat到tomcat8081目录下
   cp apache-tomcat-10.0.14.tar.gz ./tomcat8081
   cd /tomcat8081
   
   #解压
   tar -xvf apache-tomcat-10.0.14.tar.gz
   
   #进入conf文件夹
   cd conf/
   
   #修改server.xml
   vi server.xml
   ```

   修改server.xml

   ```xml
   <!-- 1、修改shutdown将8005改为8015 -->
   <server port="8015" shutdown="SHUTDOWN" />
   
   <!-- 2、修改Connector将8080改为8081 -->
   <Connector port="8081" protocol="HTTP/1.1"
                  connectionTimeout="20000"
                  redirectPort="8443" URIEncoding="UTF-8"/>
   ```

   保存退出，并返回上级目录，并进入bin目录启动tomcat

   ```sh
   cd ..
   cd bin
   ./startup.sh
   #开放8081端口
   firewall-cmd --add-port=8081/tcp --permanent
   #重启防火墙
   firewall-cmd --reload
   ```

   准备两个html文件分别放入两个tomcat的webapps文件夹中

   ```sh
   cd /usr/src/apache-tomcat-10.0.14/webapps
   #创建文件夹
   mkdir edu
   cd edu
   vi a.html
   ```

   ```html
   <h1>8080!!</h1>
   ```

   进入tomcat8081

   ```sh
   cd /usr/src/tomcat8081/apache-tomcat-10.0.14/webapps
   
   #创建文件夹
   mkdir vod
   cd vod
   vi a.html
   ```

   ```html
   <h1>8081!!</h1>
   ```

   访问测试

   ip地址:端口/目录/a.html

   > [192.168.43.239:8080/edu/a.html](http://192.168.43.239:8080/edu/a.html)
   >
   > [192.168.43.239:8081/vod/a.html](http://192.168.43.239:8081/vod/a.html)

## 3、配置nginx

1. 进入nginx目录

   ```sh
   cd /usr/local/nginx/conf
   vi nginx.conf
   ```

   增加server配置

   ```conf
   server{
   	listen 9001;
   	server_name localhost;
   	
   	location ~ /edu/ {
   		proxy_pass http://localhost:8080;
   	}
   	location ~ /vod/ {
   		proxy_pass http://localhost:8081;
   	}
   	
   }
   ```

   开放端口

   ```sh
   firewall-cmd --add-port=9001/tcp --permanent
   #重启防火墙
   firewall-cmd --reload
   #查看已开放端口
   firewall-cmd --list-all
   ```

   最终测试

   > [192.168.43.239:9001/edu/a.html](http://192.168.43.239:9001/edu/a.html)
   >
   > [192.168.43.239:9001/vod/a.html](http://192.168.43.239:9001/vod/a.html)

# 6、location指令说明

```conf
location [ = | ~ | ~* | ^~] uri{

}
```

1. =：用于不含正则表达式得到uri前，要求请求字符串与uri严格匹配，如果匹配成功，就停止继续向下搜索并立即处理该请求。

2. ~：用于表示uri包含正则表达式，并且**区分大小写**。

3. ~*：用于表示uri包含正则表达式，并且**不区分大小写**。

4. ^~：用于不含正则表达式的uri前，要求Nginx服务器找到表示uri和请求字符匹配度最高的location后，立即使用此location处理请求，而不再使用location块中的正则uri和请求字符串做匹配。

   注意：如果uri包含正则表达式，则必须要有~或者
   
   ~*标识

# 7、Nginx配置实例-负载均衡

## 1. 功能要求

浏览器输入域名后，平均分配到8080、8081端口中。

## 2.准备工作

在tomcat8081的webapps中创建edu文件夹

```sh
cd /usr/src/tomcat8081/apache-tomcat-10.0.14/webapps

#创建文件夹
mkdir edu
cd edu
vi a.html
```

```html
<h1>8081!!</h1>
```

## 3.配置Nginx

1. 进入nginx的conf目录

   ```sh
   cd /usr/local/nginx/conf
   vi nginx.conf
   ```

2. 配置文件

   ```conf
   upstream myserver{
   	server localhost:8080 weight=1;
   	server localhost:8081 weight=1;
   }
   server{
   	listen 80;
   	server_name localhost;
   	
   	location / {
   		root html;
   		proxy_pass http://myserver;
   		index index.html index.htm;
   	}
   	
   }
   ```

## 4.分配服务器策越（重点）

### 1.第一种：轮询（默认）

每个请求按时间顺序逐一分配到不同的后端服务器，如果后端服务器关掉，能自动剔除。

### 2.第二种：weight

weight 代表权重默认为1,权重越高被分配的客户端越多。

```sh
upstream myserver{
	server localhost:8080 weight=1;
	server localhost:8081 weight=1;
}
```

### 3.第三种：ip_hash

每个请求按访问ip的hash结果分配，这样每个访客固定访问一个后端服务器。

```sh
upstream myserver{
	ip_hash;
	server localhost:8080;
	server localhost:8081;
}
```

### 4.第四种：fair（第三方）

按照后端响应时间分配请求，响应时间越短越优先分配。

```sh
upstream myserver{
	server localhost:8080;
	server localhost:8081;
	fair;
}
```

# 8、Nginx配置实例-动静分离

## 1.什么是动静分离

Nginx动静分离简单来说就是把动态跟静态请求分开，不能理解成只是单纯的把动态页面和静态页面物理分离。严格意义上说应该是动态请求跟静态请求分开，可以理解成使用Nginx处理静态页面，Tomcat处理动态页面。

动静分离从目前实现角度来讲大致分为两种，一种是纯粹把静态文件独立成单独的域名，放在独立的服务器上，也是目前主流推崇的方案；另外一种方法就是动态跟静态文件混合在一起发布，通过nginx来分开。 通过location指定不同的后缀名实现不同的请求转发。

通过expires参数设置，可以使浏览器缓存过期时间，减少与服务器之前的请求和流量。具体Expires定义：是给一个资源设定一个过期时间，也就是说无需去服务端验证，直接通过浏览器自身确认是否过期即可，所以不会产生额外的流量。此种方法非常适合不经常变动的资源。（如果经常更新的文件，不建议使用Expires来缓存），我这里设置3d，表示在这 3 天之内访问这个URL，发送一个请求，比对服务器该文件最后更新时间没有变化，则不会从服务器抓取，返回状态码304，如果有修改，则直接从服务器重新下载，返回状态码200。

## 2.准备工作

在主目录中创建date目录

```sh
cd /
#创建data文件夹
mkdir data
#进入data
cd data
#在data里创建
mkdir www
mkdir image
```

进入www文件夹中创建一个a.html

```sh
cd www
vi a.html
```

```html
<h1>
    test html
</h1>
```

拷贝一个图片进image文件夹。

## 3.配置Nginx

进入/usr/local/nginx/conf，编辑nginx.conf

```conf
server{
	listen 80;
	server_name localhost;
	
	location /www/ {
		root /data/;
		index index.html index.htm;
	}
	location /image/ {
		root /data/;
		#当没有具体文件时，显示目录文件。
		autoindex on;
	}
}
```







