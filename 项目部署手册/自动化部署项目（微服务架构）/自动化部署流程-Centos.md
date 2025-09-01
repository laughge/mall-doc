# 自动化部署流程-Centos

**<font style="color:#DF2A3F;"> </font>**![1715146546361-b0eea55d-f273-48f0-badb-7d0d22305c57.png](./img/fiooBNY2FJ4zubfw/1715146546361-b0eea55d-f273-48f0-badb-7d0d22305c57-203810.png) 安装前必看

> + **<font style="color:#DF2A3F;">1-1）自动化部署文档上传</font>****<font style="color:rgb(32, 45, 64);">  
</font>****<font style="color:rgb(32, 45, 64);">自动化部署脚本在 ---> 交付的代码中有个 "doc*.zip" 的压缩包 ---> docker-compose ---> 上传到服务器上</font>**
> + **<font style="color:#DF2A3F;">1-2）云服务器安全组开通中间件使用端口</font>****<font style="color:rgb(32, 45, 64);">  
</font>****<font style="color:rgb(32, 45, 64);">服务器内如有服务已占用了以下端口，部署之前请修改docker-compose.yml文件内映射端口  
</font>****<font style="color:rgb(32, 45, 64);">Mysql: 3305      Rabbitmq：5673,15673,61613 </font>**
>
> **<font style="color:rgb(32, 45, 64);">       Redis：6378      Nacos：7884,8884,9884 </font>**
>
> **<font style="color:rgb(32, 45, 64);">       ES：9199          xxl-job：9100     Nginx：80,443</font>**
>
> + **<font style="color:#DF2A3F;">1-3）中间件自动化部署</font>**
>
> **<font style="color:rgb(32, 45, 64);">       自动化部署是依靠编写的 middleware.sh 脚本来做的，所有在执行安装之前记得打开 middleware.sh 修改里面的变量为自己的参数，脚本执行过程中只要没自动退出请不要手动终止</font>**
>



#### ![1715146690016-f288acdb-47eb-406d-9157-a8d05ae5bab1.png](./img/fiooBNY2FJ4zubfw/1715146690016-f288acdb-47eb-406d-9157-a8d05ae5bab1-133084.png)<font style="color:rgb(32, 45, 64);"> 部署文档内容介绍</font>
> **3.0.0--3.0.1 非升级可不关注     字面意思 如果新购版本为3.0.1 请忽略**
>
> **docker-compose             	  中间件自动化构建目录**
>
> **es-plugins                                ES服务依赖分词器（解压到es目录下，如果本地有则替换 不使用我们镜像关注）**
>
> **nacos_config               	         nacos配置文件 导入前请全局替换配置 **
>
> **sql                               	 	 项目初始化数据（内默认创建了 nacos，xxl-job库表）**
>
> **初始化插件 js                            上传到服务目录 /opt/app-view/image/addon-views   映射文件读取**
>
> **后端更新部署脚本                      本地打包二开放入对应文件夹内执行 *.sh**
>
> **启动安装脚本                       	 前后端拉取镜像启动脚本**
>
> **pom.xml                          	 项目父进程打包所需pom文件**
>

![1735208374264-56c9ecbd-2150-475f-87b1-c4547e86b1c0.png](./img/fiooBNY2FJ4zubfw/1735208374264-56c9ecbd-2150-475f-87b1-c4547e86b1c0-811051.png)

#### ![1715146876552-2508b2aa-d126-46ea-9b0e-08bf5641ff05.png](./img/fiooBNY2FJ4zubfw/1715146876552-2508b2aa-d126-46ea-9b0e-08bf5641ff05-565945.png)<font style="color:rgb(32, 45, 64);"> docker-compose 内容介绍</font>
> **image                               docker-compose软件包**
>
> **mysql_docker                  mysql容器的映射目录，内有初始化数据，mysql配置文件，mysql数据映射文件**
>
> **redis_docker                    redis容器映射目录**
>
> **docker-conpose.yml       中间件使用docker-compose部署**
>
> **.env                                  docker-compose配置变量文件**
>
> **middleware.sh                 中间件自动化部署脚本，执行前打开修改里面变量**
>

<font style="color:rgb(32, 45, 64);"></font>

![1744181226080-2ea90c19-0069-411f-85df-4745801246e6.png](./img/fiooBNY2FJ4zubfw/1744181226080-2ea90c19-0069-411f-85df-4745801246e6-085183.png)

<font style="color:rgb(32, 45, 64);"></font>

#### <font style="color:rgb(32, 45, 64);">1️⃣</font><font style="color:rgb(32, 45, 64);"> 第一步（上传安装目录 docker-compose）</font>
注意：xshell 不支持文件上传需要压缩包

![1711616636162-c7fc1c53-8d59-4d6f-8078-4000482d5ad4.png](./img/fiooBNY2FJ4zubfw/1711616636162-c7fc1c53-8d59-4d6f-8078-4000482d5ad4-374219.png)

```shell
注：把docker-compose.tar.gz 上传至服务器上并解压（例：/opt 下）

1）解压部署文件，切到工作目录中
unzip docker-compose.zip  && cd docker-compose 

2）看下工作目录中文件
ls
docker-compose.yml  image  middleware.sh  mysql_docker    redis_docker
```



#### <font style="color:rgb(32, 45, 64);">2️⃣</font><font style="color:rgb(32, 45, 64);">第二步（修改配置）</font>
> **2-1）获取内网IP地址**
>
> ![1744181383999-22637dec-8098-4147-9496-fd4f9cf09a49.png](./img/fiooBNY2FJ4zubfw/1744181383999-22637dec-8098-4147-9496-fd4f9cf09a49-146907.png)
>
> **2-2）修改脚本中变量参数**
>
> 
>

> ![1715148602492-99a51c87-5bc7-442d-809a-14f1285184d7.png](./img/fiooBNY2FJ4zubfw/1715148602492-99a51c87-5bc7-442d-809a-14f1285184d7-730069.png)**<font style="color:#DF2A3F;">内网IP不要配置127.0.0.1，因为容器没有使用 host 网络模式，如果使用公网需要安全组开所有服务端口所以也不建议）</font>**
>

```powershell
注：变量配置示例

1）vim middleware.sh

#注释:  下方变量修改需要注意的点
#    ip=服务器内网ip（ifconfig eth0或ens33的网卡）  
#    nacos=${ip} nacos注册地址,两种情况对应的配置: 1.只有一台服务器则不需要修改   2.两台服务器中间件跟服务不在一台上则修改为nacos=${net}
#    mysql_host=${ip} 修改nacos配置文件的mysql连接地址, 两种情况对应的配置: 1.只有一台服务器则不需要修改   2.两台服务器中间件跟服务不在一台上则修改为mysql_host=${net}                              


# 内网       
ip=192.168.0.180
# 公网
net=124.70.184.112

# ES密码配置
espassword=espassword


# 下方为mysql用户密码配置,如果密码有特殊符号记得加转义符号‘aaa\@\!aaa’,下方servic用户为低权限用户
mysql_root_password='public2020'
mysql_host=${ip}
mysql_port=3305

# 该处会生成一个mysql 低权限用户 内容可更改 nacos链接配置时也要更改  具体实现查看 mysql_docker/user.sql
mysql_service_user=service
mysql_service_password='public2020'


```



#### <font style="color:#DF2A3F;">结尾：安装执行中有可能会遇到的问题，还可以参考 </font>[微服务项目维护指导](https://meizi2022.yuque.com/pm14ry/tfimqt/cn6i3y48s6thkw1c)
```plain
如果测试阶段前端页面有报错则参考以下步骤排错：
1. 打开 F12 查看接口信息 例：https://pro.bgniao.cn/api/addon-shop-store/store/list?**************
2. 打开部署项目的服务器使用命令查看相关服务日志排错
   docker  logs -f --tail=200  addon-shop-store
3. 如果还未解决，请把刚才输出的报错截图到技术群让技术协助处理（一定要截全！！！！！！）
```



> 更新: 2025-07-16 16:18:37  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/fn3zzecwy0w5bszx>