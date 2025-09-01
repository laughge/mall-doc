# minio本地存储搭建配置

教程文档：[分布式文件存储系统Minio实战.pdf](https://meizi2022.yuque.com/attachments/yuque/0/2025/pdf/430360/1752646009666-2a1294aa-eea0-4b1b-afd7-54708451d33d.pdf)

1. 连接到服务器上进行部署

```shell
# 拉取镜像
docker pull minio/minio:latest   


# 启动容器，配置上传端口为9000，web端口为50000，账号密码自己配置
docker run -itd --name minio -p 9000:9000 -p 50000:50000 \
-e MINIO_ROOT_USER=admin -e MINIO_ROOT_PASSWORD=123456 \
-v /mnt/data:/data -v /mnt/config:/root/.minio minio/minio \
server --console-address ":50000" /data


# 前端页面打开 http://IP:50000 就能访问控制台页面了（安全组记得放开这俩端口）

# 如果想配置域名访问上传地址的话在nginx server栏中添加以下配置
# 这样通过你这台服务器的域名 加后缀就可以上传文件了
    location /minio/ {
       proxy_pass http://IP:9000/;
}
```



> 更新: 2025-07-16 14:06:49  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/gb1x0ebzmmr10i1d>