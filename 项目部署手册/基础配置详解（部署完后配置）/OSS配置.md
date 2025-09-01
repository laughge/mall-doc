# OSS配置

**<font style="color:#DF2A3F;">注： 创建存储桶时【访问权限】权限为【公有读私有写】</font>**

**<font style="color:#DF2A3F;">       除了腾讯云其他都需要自定义域名，附带教程链接</font>**

#### <font style="color:rgb(51,51,51);">一、腾讯云配置</font>
![1743577225716-b1729a98-4dd4-469e-955e-aad3f76e26c9.png](./img/67MZNY-9zE1isM2F/1743577225716-b1729a98-4dd4-469e-955e-aad3f76e26c9-459014.png)

> **<font style="color:#DF2A3F;">域名：</font>****<font style="color:rgb(51,51,51);">控制台搜索【对象存储】 ‐‐> 存储桶列表‐‐> 对应存储桶名称 ‐‐> 概览 --> 域名信息栏 --> 访问域名</font>**
>
> **<font style="color:#DF2A3F;">路径前缀：</font>****<font style="color:rgb(51,51,51);">控制台搜索【对象存储】 ‐‐> 存储桶列表‐‐> 对应存储桶名称 ‐‐> 任意目录名称 注: / 不需要加上 </font>**
>
> **<font style="color:#DF2A3F;">应用ID: </font>****<font style="color:rgb(51,51,51);">右上角头像‐‐>账号信息 ‐‐>APPID </font>**
>
> **<font style="color:#DF2A3F;">密钥ID: </font>****<font style="color:rgb(51,51,51);">右上角头像 ‐‐> 访问管理 ‐‐>访问密钥‐‐>SecretId </font>**
>
> **<font style="color:#DF2A3F;">密钥Key:</font>****<font style="color:rgb(51,51,51);"> 右上角头像 ‐‐> 访问管理 ‐‐>访问密钥‐‐>SecretKey</font>**
>
> **<font style="color:#DF2A3F;">存储桶名称：</font>****<font style="color:rgb(51,51,51);">控制台搜索【对象存储】 ‐‐> 存储桶列表‐‐> 任意存储桶名称 不包含【‐数字】 </font>**
>
> **<font style="color:#DF2A3F;">存储桶所属地区:  </font>****<font style="color:rgb(51,51,51);">控制台搜索【对象存储】 ‐‐> 存储桶列表‐‐> 对应存储桶名称 ‐‐>所属地域 注：括号里面的内容 </font>**
>



#### 二丶华为云
![1743576827613-2083f096-00c0-4ba6-9507-ba10b7c51073.png](./img/67MZNY-9zE1isM2F/1743576827613-2083f096-00c0-4ba6-9507-ba10b7c51073-414629.png)

> **<font style="color:#DF2A3F;">应用ID:  </font>****<font style="color:rgb(51,51,51);">控制台--> 右上角个人信息栏选择我的凭证 --> 访问密钥 --> 新增访问密钥 --> 生成后打开密钥文件 --> 截取以逗号分隔第二段</font>**
>
> **<font style="color:#DF2A3F;">访问密钥:  </font>****<font style="color:rgb(51,51,51);">SecretKeysecret，同上截取以逗号分隔第三段</font>**
>
> **<font style="color:#DF2A3F;">端点:  </font>****<font style="color:rgb(51,51,51);">控制台搜索【对象存储】 ‐‐> 存储桶列表‐‐> 点击创建的存储桶--> 左上角概览 --> Endpoint</font>**
>
> **<font style="color:#DF2A3F;">存储桶名称：</font>****<font style="color:rgb(51,51,51);"> 控制台搜索【对象存储】 ‐‐> 存储桶列表‐‐> 存储桶名称（BucketName）</font>**
>
> **<font style="color:#DF2A3F;">域名：</font>****<font style="color:rgb(51,51,51);">控制台搜索【对象存储】 ‐‐> 存储桶列表‐‐> 点击创建的存储桶--> 左上角概览 --> 访问域名 记得加https://</font>**
>
> **<font style="color:#DF2A3F;">路径前缀:  </font>****<font style="color:rgb(51,51,51);">存储桶内创建的文件名称</font>**
>

**<font style="color:#DF2A3F;">华为云自定义域名教程：</font>**[配置自定义域名_对象存储服务 OBS_控制台指南_数据访问](https://support.huaweicloud.com/usermanual-obs/obs_03_0032.html)



#### 三丶阿里云
![1743576789553-ebe7221d-73b3-4ab3-8728-a7b79651c625.png](./img/67MZNY-9zE1isM2F/1743576789553-ebe7221d-73b3-4ab3-8728-a7b79651c625-229753.png)

> **<font style="color:#DF2A3F;">域名：</font>****<font style="color:rgb(51,51,51);">阿里云控制台 ‐‐> 对象存储OSS ‐‐>Bucket列表 ‐‐>对应Bucket名称 ‐‐></font>****<font style="color:rgb(51, 51, 51);">Bucket 配置 </font>****<font style="color:rgb(51,51,51);">‐‐> 域名管理（配好自定义域名后这边写 https://oss.abcd.com  oss.abcd.com是示例替换为自己的就行） </font>**
>
> **<font style="color:#DF2A3F;">路径前缀：</font>****<font style="color:rgb(51,51,51);"> 阿里云控制台 ‐‐> 对象存储OSS ‐‐>Bucket列表 ‐‐>对应Bucket名称 ‐‐>文件管理 ‐‐> </font>**
>
> **<font style="color:rgb(51,51,51);">文件列表‐‐>任意目录名称 注: / 不需要加上 </font>**
>
> **<font style="color:#DF2A3F;">端点：</font>****<font style="color:rgb(51,51,51);">阿里云控制台 ‐‐> 对象存储OSS ‐‐>Bucket列表 ‐‐>对应Bucket名称 ‐‐>概览‐‐>外网访 </font>**
>
> **<font style="color:rgb(51,51,51);">问对应的 Endpoint（地域节点）  </font>**
>
> **<font style="color:#DF2A3F;">访问密钥ID：</font>****<font style="color:rgb(51,51,51);">右上角头像 ‐‐> AccessKey管理 ‐‐> AccessKey ID </font>**
>
> **<font style="color:#DF2A3F;">访问密钥Key：</font>****<font style="color:rgb(51,51,51);">右上角头像 ‐‐> AccessKey管理 ‐‐> 查看 Secret（AccessKeySecret）</font>**
>
> **<font style="color:#DF2A3F;">存储桶名称: </font>****<font style="color:rgb(51,51,51);"> 阿里云控制台 ‐‐> 对象存储OSS ‐‐>Bucket列表 ‐‐>任意⼀个Bucket名称 </font>**
>

**<font style="color:#DF2A3F;">阿里云自定义域名教程：</font>**[绑定自定义域名至Bucket默认域名实现预览文件_对象存储(OSS)-阿里云帮助中心](https://help.aliyun.com/zh/oss/user-guide/map-custom-domain-names-5?spm=5176.8466032.help.dexternal.471d1450CfGYNB)



#### 四丶MINIO
![1743577247352-7d54f7cc-141e-4f53-b76a-154f2f1c4fdd.png](./img/67MZNY-9zE1isM2F/1743577247352-7d54f7cc-141e-4f53-b76a-154f2f1c4fdd-465623.png)

> **<font style="color:#DF2A3F;">Key：</font>**** 用户名**
>
> **<font style="color:#DF2A3F;">秘钥：</font>****用户登录密码**
>
> **<font style="color:#DF2A3F;">端点：</font>****http://ip:9000（上传端口，这边服务默认启动的9000端口，如果有映射其他端口对应替换一下）**
>
> **<font style="color:#DF2A3F;">存储桶：</font>****左侧菜单栏 --> Buckets --> 创建的存储桶名称**
>
> **<font style="color:#DF2A3F;">域名：</font>****http://ip:9000/存储桶名称（这边服务默认启动的9000端口，如果有映射其他端口对应替换一下）**
>

**<font style="color:#DF2A3F;">注释：MINIO部署教程</font>**[minio本地存储搭建配置](https://meizi2022.yuque.com/pm14ry/crpsvw/gxmce71aq63tw1on)

**<font style="color:#DF2A3F;">         如果想通过https://访问 Nginx 加以下配置</font>**

```shell
nginx.conf 添加：
    location /minio/ {
       proxy_pass http://ip:9000/;
}

对应修改配置：
端点：https://域名
域名：https://域名/存储桶名称
```

#### 五丶本地存储
平台端配置

域名：https://域名/gruul-mall-carrier-pigeo

存储路径：/

![1743577260758-5dc8b5f9-99e7-4b54-9ef1-ddbb259cf798.png](./img/67MZNY-9zE1isM2F/1743577260758-5dc8b5f9-99e7-4b54-9ef1-ddbb259cf798-934136.png)

更新gruul-mall-carrier-pigeo服务，执行下边两个命令，中文的都换成自己的信息比如Nacos命名空间和IP

docker rm -f gruul-mall-carrier-pigeo

docker run -d --name gruul-mall-carrier-pigeo --restart always -p 8480:8480 -p 18480:18480  --memory 800m  -e spring.profiles.active=nacos命名空间 -e DUBBO_IP_TO_REGISTRY=内网IP  -e spring.cloud.nacos.server-addr=nacosIP:端口 -v /opt/gruul-mall-carrier-pigeon/gruul/oss/:/root/gruul/oss/    -e spring.cloud.nacos.discovery.ip=内网IP  gruul-mall-carrier-pigeo:2.0.8



nginx添加下边配置，配置在前端项目下边就行

  location /gruul-mall-carrier-pigeon/ {

       root /opt;

}

nginx -t

nginx -s reload





> 更新: 2025-07-16 14:06:49  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/qblpsob7cpvesy1q>