# Docker国内无法拉取镜像问题处理

:::color4
有两种方法：

第一种（有自己的技术的话建议）：使用国内镜像仓库，把docker官方的镜像拉到本地然后在上传到自己的国内镜像仓库，比如华为云SWR都是有免费资源的。



第二种：使用我们公司自己搭建的docker镜像加速源



第三种：使用我们的镜像，中间件镜像我们是已经公开下载了，可以直接使用

swr.cn-east-3.myhuaweicloud.com/plugins/openjdk:17-jdk-slim-buster

swr.cn-east-3.myhuaweicloud.com/plugins/nginx:latest

swr.cn-east-3.myhuaweicloud.com/plugins/mysql:8.0

swr.cn-east-3.myhuaweicloud.com/plugins/mq-image:3.8

swr.cn-east-3.myhuaweicloud.com/plugins/redis:latest

swr.cn-east-3.myhuaweicloud.com/plugins/xxl-job:2.3.1

swr.cn-east-3.myhuaweicloud.com/plugins/nacos-server:v2.1.0

swr.cn-east-3.myhuaweicloud.com/plugins/elasticsearch:7.14.0

:::



第一种示例：

```shell
# 这边要求本地是需要有基础镜像的，比如Mysql:8.0

docker tag mysql:8.0 swr........myhuaweicloud.com/plugins/mysql:8.0  # 这个是自己的私仓地址
docker login -u ... -p ...  swr........myhuaweicloud.com    # 登录私仓
docker push swr........myhuaweicloud.com/plugins/mysql:8.0

# 这样之后就可以使用自己的私仓镜像了，这样速度即快又不用担心网络访问的问题
```

第二种示例：

```shell
# 修改docker配置文件
vim /etc/docker/daemon.json
# 加上下边这个url地址
{
    "registry-mirrors": ["https://docker.7skj.cn"],
}

# 修改完之后需要重启docker，这个要注意这样会重启docker部署的服务，所以自己注意
systemctl daemon-reload 
systemctl restart docker

# 然后测试
docker pull mysql:8.0
```



> 更新: 2025-07-16 14:06:50  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/gbyu3yq92k71udz3>