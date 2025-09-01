# 一键采集(99api)

 **<font style="color:#DF2A3F;">https://user.99api.com   第三方官网</font>**



![1708666790278-8946f78b-7931-45a8-87d2-37cc32676fb7.png](./img/VOy35Fo830ktLzbD/1708666790278-8946f78b-7931-45a8-87d2-37cc32676fb7-184684.png)

![1708666793707-3fc6accc-3049-44ee-a48c-d7dae40094ed.png](./img/VOy35Fo830ktLzbD/1708666793707-3fc6accc-3049-44ee-a48c-d7dae40094ed-077387.png)

![1708665987933-85638052-c541-4eb0-909c-1955da062627.png](./img/VOy35Fo830ktLzbD/1708665987933-85638052-c541-4eb0-909c-1955da062627-245354.png)

![1708665995920-5618cfab-48a0-46f5-8b19-8f04fff9956f.png](./img/VOy35Fo830ktLzbD/1708665995920-5618cfab-48a0-46f5-8b19-8f04fff9956f-241770.png)

![1708667154378-f78234b6-ab49-428a-a705-f8c6d9ef8345.png](./img/VOy35Fo830ktLzbD/1708667154378-f78234b6-ab49-428a-a705-f8c6d9ef8345-520274.png)

![1708666540131-db666347-f3bf-4318-b147-ad76e2a47142.png](./img/VOy35Fo830ktLzbD/1708666540131-db666347-f3bf-4318-b147-ad76e2a47142-145280.png)

![1708666000453-d7713042-fc44-4bc3-b26b-4146fb5b27e3.png](./img/VOy35Fo830ktLzbD/1708666000453-d7713042-fc44-4bc3-b26b-4146fb5b27e3-244499.png)

**<font style="color:#DF2A3F;">拿到上面的key之后替换到项目中：</font>**

> **微服务项目：**
>
> **1）打开nacos ---> 找到 gruul-mall-goods.yml**
>
> **2）把自己的key替换进去保存**
>
> **3）服务器执行 docker restart gruul-mall-goods 重启服务读取一下配置文件，重启后1-2分钟测试即可**
>
> ![1743578124130-ab44866f-6605-42e4-ba81-6adebc1a7ef2.png](./img/VOy35Fo830ktLzbD/1743578124130-ab44866f-6605-42e4-ba81-6adebc1a7ef2-017073.png)
>



> **单体项目：**
>
> **1）单体部署目录中打开 gruul-mall-single/single.sh**
>
> **2）找到apikey=把自己的key填写上去，保存退出**
>
> **3）重新执行一下single.sh文件重载容器，等1-2分钟测试即可**
>
> ![1708666093505-13be8765-c1a4-45e3-beaf-7ef0aa8a0066.png](./img/VOy35Fo830ktLzbD/1708666093505-13be8765-c1a4-45e3-beaf-7ef0aa8a0066-626823.png)
>



> 更新: 2025-07-16 14:06:49  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/zqzbsogchb8tzhpg>