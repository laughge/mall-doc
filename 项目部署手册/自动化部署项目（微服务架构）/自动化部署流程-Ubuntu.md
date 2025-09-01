# 自动化部署流程-Ubuntu

### **<font style="color:#DF2A3F;"> </font>**![1715331137335-170a5820-08a4-4ca2-9fa2-ca51928fa16f.png](./img/x864lWnziI0vttnW/1715331137335-170a5820-08a4-4ca2-9fa2-ca51928fa16f-335858.png)**<font style="color:#DF2A3F;"> Ubuntu 系统</font>**
#### ![1715146546361-b0eea55d-f273-48f0-badb-7d0d22305c57.png](./img/x864lWnziI0vttnW/1715146546361-b0eea55d-f273-48f0-badb-7d0d22305c57-179871.png) 安装前必看
> + **<font style="color:#DF2A3F;">1-1）自动化部署文档上传</font>****<font style="color:rgb(32, 45, 64);">  
</font>****<font style="color:rgb(32, 45, 64);">自动化部署脚本在需单独在售后群内获取</font>**
> + **<font style="color:#DF2A3F;">1-2）云服务器安全组开通中间件使用端口</font>****<font style="color:rgb(32, 45, 64);">  
</font>****<font style="color:rgb(32, 45, 64);">服务器内如有服务已占用了以下端口，部署之前请修改docker-compose.yml文件内映射端口  
</font>****<font style="color:rgb(32, 45, 64);">Mysql: 3305      Rabbitmq：5673,15673,61613 </font>**
>
> **<font style="color:rgb(32, 45, 64);">       Redis：6378      Nacos：7884,8884,9884 </font>**
>
> **<font style="color:rgb(32, 45, 64);">       ES：9199          xxl-job：9100     Nginx：80,443</font>**
>
> + **<font style="color:#DF2A3F;">1-3）自动化部署</font>**
>
> **<font style="color:rgb(32, 45, 64);">       自动化部署是依靠编写的 middleware.sh 脚本来做的，所有在执行安装之前记得打开 middleware.sh 修改里面的变量为自己         的参数，脚本执行过程中只要没自动退出请不要手动终止</font>**
>



#### ![1715146690016-f288acdb-47eb-406d-9157-a8d05ae5bab1.png](./img/x864lWnziI0vttnW/1715146690016-f288acdb-47eb-406d-9157-a8d05ae5bab1-657011.png)<font style="color:rgb(32, 45, 64);"> 部署文档内容介绍</font>
> **3.0.0--3.0.1 非升级可不关注     字面意思 如果新购版本为3.0.1 请忽略**
>
> **docker-compose             	  中间件自动化构建目录**
>
> **es-plugins                                ES服务依赖分词器（解压到es目录下，如果本地有则替换）**
>
> **nacos_config               	         nacos配置文件 导入前请全局替换配置**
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
> ![1735208617532-b2d1432a-0baa-45ac-94e2-c87994d56684.png](./img/x864lWnziI0vttnW/1735208617532-b2d1432a-0baa-45ac-94e2-c87994d56684-870572.png)
>

#### ![1715146876552-2508b2aa-d126-46ea-9b0e-08bf5641ff05.png](./img/x864lWnziI0vttnW/1715146876552-2508b2aa-d126-46ea-9b0e-08bf5641ff05-676919.png)<font style="color:rgb(32, 45, 64);"> docker-compose 内容介绍</font>
> **image                           		 docker-compose软件包**
>
> **mysql_docker               		mysql容器的映射目录，内有初始化数据，mysql配置文件，mysql数据映射文件**
>
> **redis_docker                		redis容器映射目录**
>
> **docker-conpose.yml   		中间件使用docker-compose部署**
>
> **.env                              		docker-compose配置变量文件**
>
> **middleware.sh                       项目自动化部署脚本，执行前打开修改里面变量**
>
> ![1735208643373-4f2527d3-264a-45e4-9715-b3415d5d7556.png](./img/x864lWnziI0vttnW/1735208643373-4f2527d3-264a-45e4-9715-b3415d5d7556-762605.png)
>

<font style="color:rgb(32, 45, 64);"></font>

#### <font style="color:rgb(32, 45, 64);">1️⃣</font><font style="color:rgb(32, 45, 64);"> 第一步（上传安装目录 docker-compose）</font>
注意：xshell 不支持文件上传需要压缩包

![1715328878092-b00f9afb-912e-4c2c-b9d5-54db8d78cfc4.png](./img/x864lWnziI0vttnW/1715328878092-b00f9afb-912e-4c2c-b9d5-54db8d78cfc4-400599.png)

```shell
注：把docker-compose.tar.gz 上传至服务器上并解压（例：/opt 下）

1）解压部署文件，切到工作目录中
unzip docker-compose.zip  && cd docker-compose 

2）看下工作目录中文件
ls
docker-compose.yml  image  install.sh  mysql_docker  nginx  redis_docker
```



#### <font style="color:rgb(32, 45, 64);">2️⃣</font><font style="color:rgb(32, 45, 64);">第二步（修改配置）</font>
> **2-1）获取内网IP地址**
>
> ![1715328815481-712149bb-e9da-4ad4-a717-638180414983.png](./img/x864lWnziI0vttnW/1715328815481-712149bb-e9da-4ad4-a717-638180414983-507607.png)
>
> **2-2）修改脚本中变量参数**
>
> ![1715328836117-283e03cc-0397-45db-a451-a96a68128d87.png](./img/x864lWnziI0vttnW/1715328836117-283e03cc-0397-45db-a451-a96a68128d87-210140.png)
>
> ![1711617871855-d0491a7c-2bcb-415c-8a43-8cb89cf8c33e.png](./img/x864lWnziI0vttnW/1711617871855-d0491a7c-2bcb-415c-8a43-8cb89cf8c33e-517056.png)
>

> ![1715148602492-99a51c87-5bc7-442d-809a-14f1285184d7.png](./img/x864lWnziI0vttnW/1715148602492-99a51c87-5bc7-442d-809a-14f1285184d7-616334.png)**<font style="color:#DF2A3F;">内网IP不要配置127.0.0.1，因为容器没有使用 host 网络模式，如果使用公网需要安全组开所有服务端口所以也不建议）</font>**
>

```powershell
注：变量配置示例

1）vim install.sh

# 内网
ip=192.168.2.8              修改为自己的内网IP
# 公网
net=111.111.111.111         修改为本服务器的公网IP（两种情况: 1.一台服务器就配置本机的公网 2.两台服务器则配置中间件服务器公网）
# 域名
TARGET_URL=test.wziqi.vip   修改为前端访问域名
# ES密码配置
espassword=espassword       配置ES密码

# sb2b2c服务启动参数 (项目版本,私有镜像仓库地址,nacos命名空间,nacos连接地址,服务注册地址)
version=:2.0.6              项目版本不用动
url=swr.cn-east-3.myhuaweicloud.com/s2b2c-${version#*:}/     私有镜像仓库地址不用动
namespace=prod              命名空间不用动
nacos=${ip}:8884            如果是一台服务器则不需要改动，如果服务跟中间件不在一台服务器则修改为${net}

# 下方为mysql用户密码配置,如果密码有特殊符号记得加转义符号‘aaa\@\!aaa’,下方servic用户为低权限用户
mysql_root_password='123qqq...A'       配置Mysql root用户密码
mysql_host=${ip}                       如果是一台服务器则不需要改动，如果服务跟中间件不在一台服务器则修改为${net}
mysql_port=3305                        配置Mysql连接端口
mysql_service_user=service             Mysql低权限用户（不要修改，服务使用的）
mysql_service_password='123qqq...A'    Mysql低权限用户密码配置
```




#### <font style="color:#DF2A3F;">结尾：安装执行中有可能会遇到的问题，还可以参考 </font>[微服务项目维护指导](https://meizi2022.yuque.com/pm14ry/tfimqt/cn6i3y48s6thkw1c)
```plain
如果测试阶段前端页面有报错则参考以下步骤排错：
1. 打开 F12 查看接口信息 例：https://pro.bgniao.cn/api/addon-shop-store/store/list?**************
2. 打开部署项目的服务器使用命令查看相关服务日志排错
   docker  logs -f --tail=200  addon-shop-store
3. 如果还未解决，请把刚才输出的报错截图到技术群让技术协助处理（一定要截全！！！！！！）
```



> 更新: 2025-07-16 14:06:50  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/nekvhks0719m1ixt>