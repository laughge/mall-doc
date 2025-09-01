# Skywalking链路追踪

#### 注：
1. skywalking使用 Elasticsearch 做存储所以需要提前安装好 Elasticsearch
2. 版本：Elasticsearch:7.14.0  skywalking-oap:9.2.0  skywalking-ui:9.2.0
3. 服务都使用的 docker 部署所以基础环境也需要有docker



#### 第一步：安装 Docker，如以安装直接跳过
```shell
wget -O /etc/yum.repos.d/CentOS-Base.repo https://repo.huaweicloud.com/repository/conf/CentOS-7-reg.repo &&  yum install -y yum-utils tar bash-completion unzip device-mapper-persistent-data lvm2 git lrzsz bash-completion
sudo yum-config-manager  --add-repo  https://download.docker.com/linux/centos/docker-ce.repo  && sudo yum install -y docker-ce-20.10.17  &&  systemctl start docker  && touch /etc/docker/daemon.json && 
echo "{   
    \"registry-mirrors\": [\"https://mirror.ccs.tencentyun.com\",\"http://mirrors.163.com/\",\"https://registry.docker-cn.com\"], 
    \"log-driver\":\"json-file\",
    \"log-opts\":{
        \"max-size\" :\"50m\",
        \"max-file\":\"1\"
}
}"   > /etc/docker/daemon.json     && sudo systemctl enable docker.service
```

#### 第二步：安装 Elasticsearch:7.14.0


```shell
创建es普通用户
useradd elsearch && echo "elsearchpassword" | passwd --stdin "elsearch"

创建es目录并加权限
cd /usr/local/ && mkdir es && chown -R elsearch:elsearch ./es
chmod -R 777 ./es

启动容器
docker run -itd --name elasticsearch --privileged -m 3g -p 9199:9200 -v ./es/data:/usr/local/elasticsearch-7.14.0/data -v ./es/logs:/usr/local/elasticsearch-7.14.0/logs qishankeji/elasticsearch:7.14.0

在次赋予一下刚映射出来的文件的权限
chown -R elsearch:elsearch ./es
chmod -R 777 ./es

修改容器参数，启动容器
docker exec -it elasticsearch bash -c 'sysctl -p'
docker exec -it  elasticsearch su - elsearch -c 'sh /usr/local/elasticsearch-7.14.0/bin/elasticsearch -d'

给es配置密码，他会有提示输入多次密码，建议先复制好然后直接粘贴多次，要不容易输入错误
docker exec -it  elasticsearch su - elsearch -c 'sh /usr/local/elasticsearch-7.14.0/bin/elasticsearch-setup-passwords interactive'

安装好之后可以验证一下是否可以正常访问和账号密码是否正确
浏览器输入 http://IP:9199
```

<font style="color:rgb(32, 45, 64);">es配置密码图片</font>

![1694601824768-eb791ff0-4f4d-4dad-b665-e8c95bf2b36b.png](./img/z6nPcuOLAoFkJtiA/1694601824768-eb791ff0-4f4d-4dad-b665-e8c95bf2b36b-244740.png)



#### 第三步：安装 skywalking-oap:9.2.0
**下方需要修改的有“第五行的 ES 地址，第六行的 ES 账号密码”**

docker logs -f --tail=200 skywalking-oap  执行完创建后验证服务是否报错

```shell
docker run --name skywalking-oap --restart always \
-p 11800:11800 -p 12800:12800 -d --privileged=true \
-e TZ=Asia/Shanghai \
-e SW_STORAGE=elasticsearch \
-e SW_STORAGE_ES_CLUSTER_NODES=192.168.1.11:9199 \
-e SW_ES_USER=elastic -e SW_ES_PASSWORD=123qqq...A \
-v /etc/localtime:/etc/localtime:ro apache/skywalking-oap-server:9.2.0
```



#### 第四步：安装 skywalking-ui:9.2.0
下边的配置不需要修改，直接执行看日志输出验证就行

没报错的话就浏览器 http://IP:8083 验证

```shell
docker run --name skywalking-ui --restart always \
-p 18083:8080 -d --privileged=true \
--link skywalking-oap:skywalking-oap -e TZ=Asia/Shanghai \
-e SW_OAP_ADDRESS=http://skywalking-oap:12800 \
-v /etc/localtime:/etc/localtime:ro apache/skywalking-ui:9.2.0
```



#### 第五步：skywalking 没有登录界面，谁都可以访问，下面步骤可以给他加个登录页面做限制（不加也行）
此步骤以用 Nginx 的一个鉴权模块的功能来做限制，所以需要先安装nginx

    5.1 安装nginx

```shell
rpm -Uvh http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm && yum -y install nginx  && mkdir -p  /opt/app-view/{develop,h5,platform,shop,pc,mobile,store}  && systemctl enable nginx  --now  && mkdir /etc/nginx/ssl
```

    5.2 修改 nginx.conf 配置文件

```shell
vim nginx.conf

添加如下几行
server {
    listen       8083;
    server_name  192.168.1.1; # 替换成自己的域名或 IP 地址
    location / {
        proxy_pass http://192.168.1.1:18083; # 将请求转发到 SkyWalking-ui 映射的端口上
        auth_basic "Restricted"; # 启用基本身份验证，显示提示信息
        auth_basic_user_file /etc/nginx/htpasswd; # 指定存储用户名和密码的文件路径
    }
}


安装工具，创建密钥文件
yum install httpd-tools && touch /etc/nginx/htpasswd

创建一个 admin 用户并给他配置密钥
htpasswd -c /etc/nginx/htpasswd admin

验证配置文件是否正确，没问题则重新读取配置文件
nginx -t
nginx -s reload

然后浏览器验证 http://IP:8083 页面应该就会有让登录才能访问的页面了
```

#### 第六步：服务修改配置接入 skywalking
```shell
项目代码里 logback-spring.xml 文件加入以下参数：

    <appender name="SKY-WALKING-RPC" class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.log.GRPCLogClientAppender">
        <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
            <layout class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.mdc.TraceIdMDCPatternLogbackLayout">
                <Pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{tid}] [%thread] %-5level %logger{36} -%msg%n</Pattern>
            </layout>
        </encoder>
    </appender>

文件最下边加一条 <appender-ref ref="SKY-WALKING-RPC"/> 下边为例子：
    <logger name="com.medusa.gruul" level="DEBUG" />
    <root level="INFO">
        <appender-ref ref="SKY-WALKING-RPC"/>

代码里pom.xml 添加
        <dependency>
            <groupId>org.apache.skywalking</groupId>
            <artifactId>apm-toolkit-logback-1.x</artifactId>
            <version>8.12.0</version>
        </dependency>

Dockerfile 中启动命令添加

ADD ./agent /opt/agent/
"-javaagent:/opt/agent/skywalking-agent.jar","-Dskywalking.agent.service_name=服务名称","-Dskywalking.collector.backend_service=IP:11800"

上边都配置完后重新编译打包等一会儿就可以看到 skywalking 面板上有服务的日志了
```

#### 使用示例：
左上角选   普通服务--服务--选择你想看的服务

![1694599218688-6290caac-7d47-46cb-8a21-05542d0dd40d.png](./img/z6nPcuOLAoFkJtiA/1694599218688-6290caac-7d47-46cb-8a21-05542d0dd40d-149671.png)

服务之间的调用关系链路

![1694599190029-4a9ed3dd-0e73-4025-b3fb-ccf9c1bd6ede.png](./img/z6nPcuOLAoFkJtiA/1694599190029-4a9ed3dd-0e73-4025-b3fb-ccf9c1bd6ede-576070.png)

服务调用的接口

![1694599173903-37605243-eb54-4337-8a34-078033604b2f.png](./img/z6nPcuOLAoFkJtiA/1694599173903-37605243-eb54-4337-8a34-078033604b2f-367091.png)

服务的日志收集

![1694599224224-c0ea8185-a22f-432a-bbad-662b61b1dae4.png](./img/z6nPcuOLAoFkJtiA/1694599224224-c0ea8185-a22f-432a-bbad-662b61b1dae4-259755.png)



> 更新: 2025-07-16 14:06:52  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/snp2kn0tod1yc28o>