# 中间件详解-Centos

+  中间件版本：

| 工具 | 参考版本 |
| --- | :---: |
| Jdk | 17.0.2 |
| Nodejs | 22.14.0 |
| Maven | 3.8.6 |
| xxl-job | 2.3.1 |
| Nacos | 2.1.2 |
| Mysql | 8.0 |
| Rabbitmq | 3.8 |
| ElasticSearch | 7.14.0 |
| Redis | 7.0.6 |
| Nginx | 1.22.1 |
| Docker | 20.10.21 |
| **<font style="color:#DF2A3F;">下方中间件不是项目必须，可以参考下方文档自行搭建</font>**[项目环境扩展文档](https://meizi2022.yuque.com/pm14ry/brcy10/hb9i41wdow8pco5g) | |
| Kibana | 7.14.0 |
| Harbor 私有镜像仓库 | 2.6.0 |
| Sentinel 限流 | 1.83 |
| Fluentd  日志收集 | 1.0 |
| canal 数据同步服务 | 1.1.5 |
| Skywalking 全链路监控服务 | 8.9.1 |


#### ![1715218313521-1985b0ee-dc05-4190-a640-04bf1db00c0c.png](./img/vzpwXibOAzp1IiBN/1715218313521-1985b0ee-dc05-4190-a640-04bf1db00c0c-153865.png) Yum 源（买的哪个运营商的服务器就拉取哪个的源）
![1699085469730-f21a9e3f-9764-424e-a724-c9cff0c2f91f.png](./img/vzpwXibOAzp1IiBN/1699085469730-f21a9e3f-9764-424e-a724-c9cff0c2f91f-701508.png)

```plain
1）阿里云官方yum源
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
3-1）安装必要服务
yum install -y yum-utils tar device-mapper-persistent-data lvm2 git lrzsz bash-completion

2）拉取腾讯云官方 yum 源
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.cloud.tencent.com/repo/centos7_base.repo
2-1）安装必要服务
yum install -y yum-utils tar device-mapper-persistent-data lvm2 git lrzsz bash-completion

3）拉取华为云官方 yum 源 
wget -O /etc/yum.repos.d/CentOS-Base.repo https://repo.huaweicloud.com/repository/conf/CentOS-7-reg.repo
1-1）安装必要服务
yum install -y yum-utils tar device-mapper-persistent-data lvm2 git lrzsz bash-completion
```

1）阿里云（复制后可一键执行上方综合命令）

```shell
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo && yum install -y yum-utils tar device-mapper-persistent-data lvm2 git lrzsz bash-completion
```

2）腾讯云（复制后可一键执行上方综合命令）

```shell
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.cloud.tencent.com/repo/centos7_base.repo && yum install -y yum-utils tar device-mapper-persistent-data lvm2 git lrzsz bash-completion
```

3）华为云（复制后可一键执行上方综合命令）

```shell
wget -O /etc/yum.repos.d/CentOS-Base.repo https://repo.huaweicloud.com/repository/conf/CentOS-7-reg.repo && yum install -y yum-utils tar device-mapper-persistent-data lvm2 git lrzsz bash-completion
```



#### ![1715218354681-d6a2f0f2-c8f0-46db-ab83-75781942fbf1.png](./img/vzpwXibOAzp1IiBN/1715218354681-d6a2f0f2-c8f0-46db-ab83-75781942fbf1-247905.png) Docker 安装![1699085560234-f1b6b531-43a4-46d9-8161-2de7187447c0.png](./img/vzpwXibOAzp1IiBN/1699085560234-f1b6b531-43a4-46d9-8161-2de7187447c0-535002.png)
![1699085704653-798c75ea-682d-4b19-8eba-8732092db9dd.png](./img/vzpwXibOAzp1IiBN/1699085704653-798c75ea-682d-4b19-8eba-8732092db9dd-306774.png)

```shell
1) 安装之前关闭防火墙：
systemctl stop firewalld.service
systemctl disable firewalld.service
setenforce 0  临时的重启失效
vim /etc/sysconfig/selinux   永久的
SELINUX=disabled

2) 卸载机器自带的docker,空服务器可跳过
sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine
                  
3）使用下面的命令安装稳定版仓库，即使安装最新体验版或者是测试版也需要稳定版仓库。
国内阿里云yum源 http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

4）安装 docker CE
sudo yum install -y docker-ce-20.10.17

5）启动服务
systemctl start docker.service  && touch /etc/docker/daemon.json

6）配置国内镜像地址
echo "{   
    \"registry-mirrors\": [\"https://mirror.ccs.tencentyun.com\",\"http://mirrors.163.com/\",\"https://registry.docker-cn.com\",\"https://kgdsiwq8.mirror.aliyuncs.com\"], 
    \"log-driver\":\"json-file\",
    \"live-restore\": true,
    \"log-opts\":{
        \"max-size\" :\"50m\",
        \"max-file\":\"1\"
}
}"   > /etc/docker/daemon.json

7）重启服务
sudo systemctl daemon-reload
sudo systemctl restart docker 
sudo systemctl enable docker --now
```

<font style="color:#DF2A3F;">或直接复制这里一步安装</font>

```plain
sudo yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo  && sudo yum install -y docker-ce-20.10.17  &&  systemctl start docker  && touch /etc/docker/daemon.json && 
echo "{   
    \"registry-mirrors\": [\"https://mirror.ccs.tencentyun.com\",\"http://mirrors.163.com/\",\"https://registry.docker-cn.com\"], 
    \"log-driver\":\"json-file\",
    \"live-restore\": true,
    \"log-opts\":{
        \"max-size\" :\"50m\",
        \"max-file\":\"1\"
}
}"   > /etc/docker/daemon.json  && sudo systemctl daemon-reload && sudo systemctl restart docker.service
```



#### ![1715218418036-7ea8e84c-b5d3-46d9-b49a-e5c71be3fc77.png](./img/vzpwXibOAzp1IiBN/1715218418036-7ea8e84c-b5d3-46d9-b49a-e5c71be3fc77-630800.png) Mysql:8.0
```shell
1）拉取Mysql:8.0版本镜像，并创建mysql目录
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/mysql:8.0

2）创建工作目录
cd /opt/  && mkdir mysql_docker &&  cd mysql_docker/

3）启动镜像，映射配置文件`日志文件`服务文件`端口，变量指定mysql用户名密码
docker run -itd --name mysql8.0 --restart always  -m 2g -v  $PWD/conf:/etc/mysql/conf.d -v $PWD/logs:/logs -v $PWD/data:/var/lib/mysql    -e      MYSQL_ROOT_PASSWORD=密码  -e TZ=Asia/Shanghai -p 3305:3306 swr.cn-east-3.myhuaweicloud.com/plugins/mysql:8.0

4）找到部署文档内的 init.sql 上传至服务器并导入初始化数据
docker cp  init.sql  mysql8.0:/init.sql
docker exec -it mysql8.0 bash -c "mysql --default-character-set=utf8mb4 -uroot -p123qqq...A < init.sql"
docker exec -it mysql8.0 bash -c "mysql -uroot -p123qqq...A -e \"SET GLOBAL sql_mode='STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';\""

5）数据库修改最大连接数
docker exec -it mysql8.0 bash -c "mysql -uroot -p123qqq...A -e \"SET GLOBAL max_connections = 2000;\""
```

![1699086627874-2b261fb6-0c56-4770-98dc-738e8411ce37.png](./img/vzpwXibOAzp1IiBN/1699086627874-2b261fb6-0c56-4770-98dc-738e8411ce37-051342.png)

<font style="color:#DF2A3F;">综合命令，一键复制后执行</font>

```plain
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/mysql:8.0 && cd /opt/  && mkdir mysql_docker &&  cd mysql_docker/ &&  docker run -itd --name mysql8.0 --restart always -m 2g -v  $PWD/conf:/etc/mysql/conf.d -v $PWD/logs:/logs -v $PWD/data:/var/lib/mysql    -e MYSQL_ROOT_PASSWORD=密码 -e TZ=Asia/Shanghai -p 3305:3306 swr.cn-east-3.myhuaweicloud.com/plugins/mysql:8.0
```

![1699086631773-669dece9-636b-4155-a297-0fe906a64fd0.png](./img/vzpwXibOAzp1IiBN/1699086631773-669dece9-636b-4155-a297-0fe906a64fd0-005518.png)

```plain
docker cp  init.sql  mysql8.0:/init.sql
```

```plain
docker exec -it mysql8.0 bash -c "mysql --default-character-set=utf8mb4 -uroot -p123qqq...A < init.sql"
docker exec -it mysql8.0 bash -c "mysql -uroot -p123qqq...A -e \"SET GLOBAL sql_mode='STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';\""
docker exec -it mysql8.0 bash -c "mysql -uroot -p123qqq...A -e \"SET GLOBAL max_connections = 2000;\""
```



#### ![1715218936843-f1b465d6-d023-4d3d-bffc-c0273e5de904.png](./img/vzpwXibOAzp1IiBN/1715218936843-f1b465d6-d023-4d3d-bffc-c0273e5de904-762505.png) Rabbitmq
```shell
登录账号：下方命令中自行定义的
访问地址：http://IP:15673

1）下载镜像
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/mq-image:3.8

2）启动服务配置用户密码
docker run -itd -p 15673:15672 -p 5673:5672 -p 61613:61613  --name rabbitmq --restart always -e RABBITMQ_DEFAULT_USER=xiaoq -e RABBITMQ_DEFAULT_PASS=xiaoq swr.cn-east-3.myhuaweicloud.com/plugins/mq-image:3.8

3）配置服务用的账户密码命名空间并授权
docker exec rabbitmq bash -c 'rabbitmqctl add_user prodstomp prodstompadmin && rabbitmqctl set_user_tags prodstomp management && rabbitmqctl   add_vhost /prodstomp && rabbitmqctl set_permissions -p /prodstomp  prodstomp ".*"  ".*" ".*" '
```

![1699086764036-9a188fff-9dd4-4c38-aaae-ff7579b3fe1e.png](./img/vzpwXibOAzp1IiBN/1699086764036-9a188fff-9dd4-4c38-aaae-ff7579b3fe1e-039660.png)

<font style="color:#DF2A3F;">综合命令，一键复制后执行</font>

```plain
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/mq-image:3.8  && docker run -itd -p 15673:15672 -p 5673:5672 -p 61613:61613  --name rabbitmq --restart always -e RABBITMQ_DEFAULT_USER=用户 -e RABBITMQ_DEFAULT_PASS=密码 swr.cn-east-3.myhuaweicloud.com/plugins/mq-image:3.8
```

![1699087060321-45c6f126-8e28-4284-99e1-975807e56a83.png](./img/vzpwXibOAzp1IiBN/1699087060321-45c6f126-8e28-4284-99e1-975807e56a83-201044.png)

```plain
docker exec rabbitmq bash -c 'rabbitmqctl add_user prodstomp prodstompadmin && rabbitmqctl set_user_tags prodstomp management && rabbitmqctl   add_vhost /prodstomp && rabbitmqctl set_permissions -p /prodstomp  prodstomp ".*"  ".*" ".*" '
```



#### ![1715218886139-a89c2680-8dd5-4b47-b8e9-52bd3fc9d25d.png](./img/vzpwXibOAzp1IiBN/1715218886139-a89c2680-8dd5-4b47-b8e9-52bd3fc9d25d-191920.png) Nginx
```shell
1）下载 nginx 官方 rpm包到本地
rpm -Uvh http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm

2）yum 安装
yum -y install nginx

3）创建前端部署目录
mkdir -p  /etc/nginx/app-view/{develop,h5,platform,shop,pc,mobile,store}

4）启动服务并设置开机自启
systemctl enable nginx  --now

5）创建ssl证书并上传
mkdir /etc/nginx/ssl

6）修改 nginx 配置文件，模板配置文件下边，自行复制更改域名
vim /etc/nginx/nginx.conf

7）修改好配置文件之后 验证配置文件 并重新加载配置文件
nginx -t    # 验证配置文件
	 nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
	 nginx: configuration file /etc/nginx/nginx.conf test is successful

8）nginx -s reload  # 重新加载配置文件

9）示例：以下为nginx模板配置文件 修改为本机配置即可
user root;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

# Load dynamic modules. See /usr/share/doc/nginx/README.dynamic.
include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}



http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    types_hash_max_size 20480;
    client_max_body_size 20m;
    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
 

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    map $http_upgrade $connection_upgrade {
        default upgrade;
        '' close;
}

    include /etc/nginx/conf.d/*.conf;

    server {
        listen       80;
        listen       [::]:80;
        server_name  _;
        root         /usr/share/nginx/html;

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;
	  location /api/ {
            proxy_pass http://127.0.0.1:9999/;
        }
 
        error_page 404 /404.html;
        location = /404.html {
        }

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
        }
    }

  server {
    listen 80;
    listen [::]:80;
    server_name xxxxxxxxxxxxxx;
    return 301 https://xxxxxxxxxxxxx/$request_uri;
}
  server{
    listen 443 ssl ;
    listen [::]:443 ssl ;
    server_name xxxxxxxxxxxxxxx;
    #websocket
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    #SSL
    ssl_certificate /etc/nginx/ssl/xxxxxxxxxxxxxxx.crt;
    ssl_certificate_key /etc/nginx/ssl/xxxxxxxxxxxx.key;
    ssl_session_timeout 5m;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP;
    ssl_prefer_server_ciphers on;
    
    location /platform {
	      alias /etc/nginx/app-view/platform;
	      index index.html;
        try_files $uri $uri/ /platform/index.html;
    }
    location /shop {
        alias  /etc/nginx/app-view/shop;
        index index.html;
    }
    location /h5 {
        alias  /etc/nginx/app-view/h5;
        index index.html;
    }   
    location /store {
        alias  /etc/nginx/app-view/store;
        index index.html;
    }   
    location /mobile {
        alias  /etc/nginx/app-view/mobile;
        index index.html;
    }   

   location /pc {
	alias  /etc/nginx/app-view/pc;
        index index.html;
   }
   
   #develop doc
  location /develop {
       alias  /etc/nginx/app-view/develop;
       index index.html;
   
  }
    location /api/ {

       proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
       proxy_pass http://127.0.0.1:9999/;
    }

 }

}


```



docker 形式



```shell

    location /platform {
        proxy_pass http://127.0.0.1:8014/;
    }
    location /shop {
        proxy_pass http://127.0.0.1:8015/;
    }
    location /h5 {
        proxy_pass http://127.0.0.1:8013/;
    }
   location /pc {
       proxy_pass http://127.0.0.1:8011/;
   }

   location /mobile/ {
        proxy_pass http://127.0.0.1:8012/;
   }
   location /supplier {
        proxy_pass http://127.0.0.1:8017/;
   }

   location /store {
        proxy_pass http://127.0.0.1:8016/;
}

  location /livews/ {
       proxy_pass http://127.0.0.1:8223/;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
       sub_filter '/livews/' '';
       sub_filter_types location;
       sub_filter_once on;
   }
    location /api/ {
       proxy_pass http://127.0.0.1:9999/;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
    }

```





![1699087207739-bb17b4b0-3792-4547-acd9-94a2ccb18a41.png](./img/vzpwXibOAzp1IiBN/1699087207739-bb17b4b0-3792-4547-acd9-94a2ccb18a41-045243.png)

<font style="color:#DF2A3F;">综合命令，一键复制后执行安装</font>

```plain
rpm -Uvh http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm && yum -y install nginx  && mkdir -p  /etc/nginx/app-view/{develop,h5,platform,shop,pc,mobile,store}  && systemctl enable nginx  --now  && mkdir /etc/nginx/ssl && cd /etc/nginx/ssl && echo "请拷贝ssl证书到此目录下"
```



#### ![1715219171813-a4a60857-1b4e-40b3-b1ed-6b96a8d9255c.png](./img/vzpwXibOAzp1IiBN/1715219171813-a4a60857-1b4e-40b3-b1ed-6b96a8d9255c-984283.png) Redis
```yaml
1）拉取redis最新镜像
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/redis:latest

2）创建redis映射文件
mkdir -p /opt/redis_docker/{data,conf}
vim /opt/redis_docker/conf/redis.conf 
# bind 127.0.0.1 //允许远程连接
protected-mode no
# protected-mode受保护模式 该模式开启只能通过127.0.0.1访问 无法通过外网访问所以这里要禁用
appendonly yes
# appendonly开启持久化
requirepass testpassWord
# 密码 如不需要验证可以不需要

3）启动redis镜像，映射配置文件目录`端口
docker run -itd -m 512m --name redis --restart always  -v /opt/redis_docker/data:/data -v /opt/redis_docker/conf/redis.conf:/etc/redis/redis.conf -p 6378:6379 swr.cn-east-3.myhuaweicloud.com/plugins/redis:latest redis-server /etc/redis/redis.conf
docker exec -it redis redis-cli  #连接redis测试
```

![1699087512446-bac664ee-644c-47e0-8e84-02e9e530820d.png](./img/vzpwXibOAzp1IiBN/1699087512446-bac664ee-644c-47e0-8e84-02e9e530820d-564717.png)

<font style="color:#DF2A3F;">综合命令，一键复制后执行安装</font>

```plain
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/redis:latest  && mkdir -p /opt/redis_docker/data && mkdir -p /opt/redis_docker/conf  && touch /opt/redis_docker/conf/redis.conf && 
echo "# bind 127.0.0.1 //允许远程连接
protected-mode no
# protected-mode受保护模式 该模式开启只能通过127.0.0.1访问 无法通过外网访问
appendonly yes
# appendonly开启持久化
requirepass testpassWord
# 密码如不需要验证可以不需要 " > /opt/redis_docker/conf/redis.conf  && docker run -itd --name redis  --restart always -v /opt/redis_docker/data:/data -v /opt/redis_docker/conf/redis.conf:/etc/redis/redis.conf -m 512m -p 6378:6379 swr.cn-east-3.myhuaweicloud.com/plugins/redis:latest redis-server /etc/redis/redis.conf
```



#### ![1715219382393-807fc530-a7eb-4da8-8e5b-46199e6e6006.png](./img/vzpwXibOAzp1IiBN/1715219382393-807fc530-a7eb-4da8-8e5b-46199e6e6006-552441.png) Xxl-job
```shell
xxl-job默认登录用户：admin public2020
访问地址：http://IP:9010/xxl-job-admin

1）下载镜像
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/xxl-job:2.3.1
2）启动服务
docker run -d -m 512m -p 9010:8080  -e JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom -Duser.timezone=GMT+08 -Dspring.datasource.url=jdbc:mysql://192.168.1.6:3305/xxl_job?Unicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai -Dspring.datasource.username=root -Dspring.datasource.password=123qqq...A" --name xxl-job --privileged=true --restart always  swr.cn-east-3.myhuaweicloud.com/plugins/xxl-job:2.3.1
```

![1699088152132-9ba2a529-e8a0-445c-b264-00c05582d35f.png](./img/vzpwXibOAzp1IiBN/1699088152132-9ba2a529-e8a0-445c-b264-00c05582d35f-404484.png)

<font style="color:#DF2A3F;">综合命令，一键复制后执行安装</font>

```plain
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/xxl-job:2.3.1 && docker run -d -m 512m  -p 9010:8080  -e JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom -Duser.timezone=GMT+08 -Dspring.datasource.url=jdbc:mysql://192.168.1.6:3305/xxl_job?Unicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai -Dspring.datasource.username=root -Dspring.datasource.password=123qqq...A" --name xxl-job --privileged=true --restart always  swr.cn-east-3.myhuaweicloud.com/plugins/xxl-job:2.3.1
```



#### ![1715219946868-78f75bd0-a32c-4754-8426-98dd9009b90b.png](./img/vzpwXibOAzp1IiBN/1715219946868-78f75bd0-a32c-4754-8426-98dd9009b90b-944224.png) Nacos
```shell
登录用户：nacos nacos （登陆后可修改）
访问地址：http://ip:8884

1）拉取镜像
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/nacos-server:v2.1.0

2）启动服务
MODE=单机启动
SPRING_DATASOURCE_PLATFORM=数据存储类型
MYSQL_SERVICE_HOST=Mysql IP
MYSQL_SERVICE_PORT=Mysql 端口（默认3306）
MYSQL_SERVICE_DB_NAME=Mysql 连接数据库名
MYSQL_SERVICE_USER=用户名
MYSQL_SERVICE_PASSWORD=密码
MYSQL_SERVICE_DB_PARAM=数据库url参数
注：以下命令执行前请检查上述变量是否配置为自己的，还有端口映射没有用默认的，如想修改为默认的自行修改即可。
启动服务
docker run -itd  -m 2g --name nacos -e MODE=standalone -e SPRING_DATASOURCE_PLATFORM=mysql -e MYSQL_SERVICE_HOST=127.0.0.1 -e MYSQL_SERVICE_PORT=3305 -e MYSQL_SERVICE_DB_NAME=nacos_config -e MYSQL_SERVICE_USER=nacos -e MYSQL_SERVICE_PASSWORD=nacos -e MYSQL_SERVICE_DB_PARAM="characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC"   -p 8884:8848 -p 9884:9848 -p 7884:7848 swr.cn-east-3.myhuaweicloud.com/plugins/nacos-server:v2.1.0

3）服务相关操作
3-1）创建一个为 prod 的命名空间
3-2）导入 DEFAULT_GROUP.zip 配置
3-3）修改每个服务的配置文件，参考 左边菜单栏-->自动化部署项目-->微服务项目维护指导--> Nacos
```

![1699088415951-b9d49208-38ef-4a78-86bd-9ca24c58968b.png](./img/vzpwXibOAzp1IiBN/1699088415951-b9d49208-38ef-4a78-86bd-9ca24c58968b-304110.png)

<font style="color:#DF2A3F;">综合命令，一键复制后执行安装</font>

```plain
docker run -itd -m 2g --name nacos -e MODE=standalone -e SPRING_DATASOURCE_PLATFORM=mysql -e MYSQL_SERVICE_HOST=127.0.0.1 -e MYSQL_SERVICE_PORT=3305 -e MYSQL_SERVICE_DB_NAME=nacos_config -e MYSQL_SERVICE_USER=nacos -e MYSQL_SERVICE_PASSWORD=nacos -e MYSQL_SERVICE_DB_PARAM="characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC" -p 8884:8848 -p 9884:9848 -p 7884:7848 swr.cn-east-3.myhuaweicloud.com/plugins/nacos-server:v2.1.0
```

**<font style="color:#DF2A3F;">启动好nacos后创建命名空间参考以下规则</font>**

![1709604861918-e45cf354-0b8d-4d04-a886-1d1d551f3573.png](./img/vzpwXibOAzp1IiBN/1709604861918-e45cf354-0b8d-4d04-a886-1d1d551f3573-156953.png)



#### ![1715220694240-e0673513-b6ff-459d-a59b-f0c9a4e765bc.png](./img/vzpwXibOAzp1IiBN/1715220694240-e0673513-b6ff-459d-a59b-f0c9a4e765bc-367353.png) Elasticsearch 7.14
```plain
1）创建es普通用户
useradd elsearch && echo "elsearchpassword" | passwd --stdin "elsearch"

2）创建es目录并加更换所属主和组
cd /usr/local/ && mkdir -p es/data && chown -R elsearch:elsearch ./es && echo "vm.max_map_count=262144" >> /etc/sysctl.conf && sysctl -p

3）启动容器并映射es数据目录到宿主机上，容器日志通过docker logs -f --tail=200 elasticsearch 查看
docker run -itd --name elasticsearch --privileged -m 3g -p 9199:9200 -v ./es/data:/opt/es/7.14.0/data  swr.cn-east-3.myhuaweicloud.com/plugins/elasticsearch:7.14.0
中间等个一分钟，让es启动起来

4）给es配置密码，他会有提示输入多次密码，建议先复制好然后直接粘贴多次，要不容易输入错误
docker exec -it elasticsearch su - elasticsearch -c 'sh /opt/es/7.14.0/bin/elasticsearch-setup-passwords interactive'
```

ES配置密码图片

![1694084204415-a1022c32-9dc7-49b7-b2a5-1ac6d024a128.png](./img/vzpwXibOAzp1IiBN/1694084204415-a1022c32-9dc7-49b7-b2a5-1ac6d024a128-255833.png)

特殊需求（没有root用户，只能使用普通用户创建服务）:

```shell
1. cd /usr/local/ && mkdir es
2. docker run -itd --name elasticsearch --privileged -m 3g -p 9199:9200 -v ./es/data:/opt/es/7.14.0/data  swr.cn-east-3.myhuaweicloud.com/plugins/elasticsearch:7.14.0
3. docker exec it  elasticsearch bash
4. cd /opt/es7.14.0/
5. vim config/elasticsearch.yml
添加以下一行配置，添加好后保存并退出
node.max_local_storage_nodes: 1
6. su elasticsearch -c "sh /opt/es/7.14.0/bin/elasticsearch -d"
7. su elasticsearch -c "sh /opt/es/7.14.0/bin/elasticsearch-setup-passwords interactive"
```



#### 环境配置工具
##### ![1715220821087-5b27f517-72a9-49f4-971c-0b442c546a2b.png](./img/vzpwXibOAzp1IiBN/1715220821087-5b27f517-72a9-49f4-971c-0b442c546a2b-935725.png) Jdk
```shell
1）将openjdk-17.0.2_linux-x64_bin.tar.gz上传至/usr/local/目录下

cd /usr/local/
wget https://repo.huaweicloud.com/openjdk/17.0.2/openjdk-17.0.2_linux-x64_bin.tar.gz
tar -zxvf openjdk-17.0.2_linux-x64_bin.tar.gz
rm -rf openjdk-17.0.2_linux-x64_bin.tar.gz

2）配置环境变量
echo "
export JAVA_HOME=/usr/local/jdk-17.0.2
export CLASSPATH=.:\$JAVA_HOME/lib/dt.jar:\$JAVA_HOME/lib/tools.jar
export PATH=\$JAVA_HOME/bin:\$PATH"  >> /etc/profile

3）刷新环境变量
source /etc/profile

4）验证
java -version    可以看到jdk版本信息
```

<font style="color:#df2a3f;">综合命令，一键复制后执行安装</font>

```plain
cd /usr/local/  &&  wget https://repo.huaweicloud.com/openjdk/17.0.2/openjdk-17.0.2_linux-x64_bin.tar.gz &&  tar -zxvf openjdk-17.0.2_linux-x64_bin.tar.gz &&  rm -rf openjdk-17.0.2_linux-x64_bin.tar.gz  &&  
echo "
export JAVA_HOME=/usr/local/jdk-17.0.2
export CLASSPATH=.:\$JAVA_HOME/lib/dt.jar:\$JAVA_HOME/lib/tools.jar
export PATH=\$JAVA_HOME/bin:\$PATH"  >> /etc/profile  && source /etc/profile &&  java -version
```

##### 
<font style="color:#df2a3f;">综合命令，一键复制后执行安装</font>

```plain
cd /usr/local  && wget https://npm.taobao.org/mirrors/node/v16.15.0/node-v16.15.0-linux-x64.tar.gz  &&  tar -zxvf node-v16.15.0-linux-x64.tar.gz  && mv  node-v16.15.0-linux-x64  node  && ln -s /usr/local/node/bin/npm  /usr/local/bin/npm && ln -s /usr/local/node/bin/node /usr/local/bin/node &&   npm install -g pnpm@7.18.2  &&  ln -s /usr/local/node/bin/pnpm /usr/bin/pnpm  && npm -v && node -v && pnpm -v
```

##### ![1715221187848-e899d0b0-3715-4e2e-99f7-01cdb85e46d2.png](./img/vzpwXibOAzp1IiBN/1715221187848-e899d0b0-3715-4e2e-99f7-01cdb85e46d2-622442.png) Maven
```shell
1）maven 官网地址：https://maven.apache.org/download.cgi
wget http://dlcdn.apache.org/maven/maven-3/3.8.7/binaries/apache-maven-3.8.7-bin.tar.gz

2）解压 maven 安装包到 maven 文件夹
tar -zxvf apache-maven-3.8.7-bin.tar.gz -C /usr/local

3）修改名称
mv apache-maven-3.8.7  maven

4）进入maven 目录
cd /usr/local/maven/conf/

5）编辑 settings.xml 文件配置阿里云镜像
vi settings.xml
将原文件内容全部删除，添加新的配置内容
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <!--本地仓库。该值表示构建系统本地仓库的路径。其默认值为~/.m2/repository。 -->
    <localRepository>x</localRepository>
    <!--Maven 是否需要和用户交互以获得输入。如果 Maven 需要和用户交互以获得输入，则设置成 true，反之则应为 false。默认为
            true。 <interactiveMode>true</interactiveMode>
-->
<servers>
        <server>
            <id>medusa-releases</id>
            <username>admin</username>
            <password>nexus12345</password>
        </server>
        <server>
            <id>medusa-snapshots</id>
            <username>admin</username>
            <password>nexus12345</password>
        </server>
        <server>
            <id>nexus</id>
            <username>admin</username>
            <password>nexus12345</password>
        </server>
        <server>
            <id>medusa-harbor</id>
            <username>xiaoq</username>
            <password>Admin123</password>
        </server>
    </servers>

    <!-- 使用私库，镜像不用配置 -->
    <mirrors>
	<mirror>
          <id>aliyunmaven</id>
          <mirrorOf>*</mirrorOf>
          <name>阿里云公共仓库</name>
          <url>https://maven.aliyun.com/repository/public</url>
        </mirror>	
	</mirrors>
    <!-- 环境配置，作为企业内应用，只使用内网私库（默认） 和 阿里云（私库维护时） -->
    <profiles>
        <profile>
            <id>aliyun</id>
            <repositories>
                <repository>
                    <id>central</id>
                    <url>https://maven.aliyun.com/repository/public</url>
                    <releases>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>central</id>
                    <url>https://maven.aliyun.com/nexus/content/groups/public/</url>
                    <releases>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </snapshots>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>
     <!-- 默认两个永远生效 -->
    <activeProfiles>
<!--    <activeProfile>medusa</activeProfile> -->
        <activeProfile>aliyun</activeProfile>
    </activeProfiles>
</settings>

6）添加环境变量
vim /etc/profile
# 添加 maven 环境变量内容
MAVEN_HOME=/usr/local/maven
PATH=$MAVEN_HOME/bin:$PATH
export MAVEN_HOME PATH

7）重新加载配置文件
source /etc/profile

8）测试
mvn -version
```

<font style="color:#df2a3f;">综合命令，一键复制后执行安装</font>

```plain
wget http://dlcdn.apache.org/maven/maven-3/3.8.7/binaries/apache-maven-3.8.7-bin.tar.gz && tar -zxvf apache-maven-3.8.7-bin.tar.gz -C /usr/local && mv apache-maven-3.8.7  maven  && cd /usr/local/maven/conf/ && 
echo "
<?xml version=\"1.0\" encoding=\"UTF-8\"?>

<settings xmlns=\"http://maven.apache.org/SETTINGS/1.0.0\"
          xmlns:xsi=\"http://www.w3.org/2001/XMLSchema-instance\"
          xsi:schemaLocation=\"http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd\">
    <!--本地仓库。该值表示构建系统本地仓库的路径。其默认值为~/.m2/repository。 -->
    <localRepository>x</localRepository>
    <!--Maven 是否需要和用户交互以获得输入。如果 Maven 需要和用户交互以获得输入，则设置成 true，反之则应为 false。默认为
            true。 <interactiveMode>true</interactiveMode>
-->
<servers>
        <server>
            <id>medusa-releases</id>
            <username>admin</username>
            <password>nexus12345</password>
        </server>
        <server>
            <id>medusa-snapshots</id>
            <username>admin</username>
            <password>nexus12345</password>
        </server>
        <server>
            <id>nexus</id>
            <username>admin</username>
            <password>nexus12345</password>
        </server>
        <server>
            <id>medusa-harbor</id>
            <username>xiaoq</username>
            <password>Admin123</password>
        </server>
    </servers>

    <!-- 使用私库，镜像不用配置 -->
    <mirrors>
	<mirror>
          <id>aliyunmaven</id>
          <mirrorOf>*</mirrorOf>
          <name>阿里云公共仓库</name>
          <url>https://maven.aliyun.com/repository/public</url>
        </mirror>
	
	</mirrors>

    <!-- 环境配置，作为企业内应用，只使用内网私库（默认） 和 阿里云（私库维护时） -->
    <profiles>
        <profile>
            <id>aliyun</id>
            <repositories>
                <repository>
                    <id>central</id>
                    <url>https://maven.aliyun.com/repository/public</url>
                    <releases>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>central</id>
                    <url>https://maven.aliyun.com/nexus/content/groups/public/</url>
                    <releases>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                        <updatePolicy>always</updatePolicy>
                    </snapshots>
                </pluginRepository>
            </pluginRepositories>
        </profile>

    </profiles>

     <!-- 默认两个永远生效 -->
    <activeProfiles>
<!--    <activeProfile>medusa</activeProfile> -->
        <activeProfile>aliyun</activeProfile>
    </activeProfiles>

</settings>" > settings.xml  &&  
echo "
MAVEN_HOME=/usr/local/maven
PATH=\$MAVEN_HOME/bin:\$PATH
export MAVEN_HOME PATH" >>  /etc/profile   && source /etc/profile  && mvn -version
```





> 更新: 2025-07-16 14:06:50  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/grg9qfz3ypt0wxg2>