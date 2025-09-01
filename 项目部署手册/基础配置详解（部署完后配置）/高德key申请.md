# 高德key申请

[https://lbs.amap.com/](https://lbs.amap.com/)



下方为申请个人的为例，企业的自行申请

![1704521813257-59738b68-4897-48cb-a965-b4aa2f7cab39.png](./img/ykHjga4GFuATiGFM/1704521813257-59738b68-4897-48cb-a965-b4aa2f7cab39-895667.png)

![1704521987173-c753915d-d91b-45dc-8a2a-086c11b93435.png](./img/ykHjga4GFuATiGFM/1704521987173-c753915d-d91b-45dc-8a2a-086c11b93435-345591.png)

![1704521990765-f60dcad6-575d-43fc-b341-577b0597669e.png](./img/ykHjga4GFuATiGFM/1704521990765-f60dcad6-575d-43fc-b341-577b0597669e-222720.png)

![1704521993543-8de65a8e-110f-460d-b066-1211ba0ecc77.png](./img/ykHjga4GFuATiGFM/1704521993543-8de65a8e-110f-460d-b066-1211ba0ecc77-539114.png)

![1704528125292-25804e3e-9409-419f-ba0c-dd970c7509df.png](./img/ykHjga4GFuATiGFM/1704528125292-25804e3e-9409-419f-ba0c-dd970c7509df-693378.png)



**<font style="color:#DF2A3F;">对应配置  安全密钥可不配置 通过nginx 来完成</font>**

![1743577985658-8cb3ff61-1d1d-4cba-92be-a1072e9863dd.png](./img/ykHjga4GFuATiGFM/1743577985658-8cb3ff61-1d1d-4cba-92be-a1072e9863dd-720338.png)

> ![1743578011557-71398f78-db92-4e5a-bc3b-6108d213298a.png](./img/ykHjga4GFuATiGFM/1743578011557-71398f78-db92-4e5a-bc3b-6108d213298a-609254.png)
>



**nginx 配置**

************************ 替换为 你的JSAPI安全密钥**



 location /_AMapService/ {

            set $args "$args&jscode=**********************";

                      proxy_pass [https://restapi.amap.com/;](https://restapi.amap.com/;)

  }





> 
>




> 更新: 2025-07-16 14:06:49  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/nmc9mbv5qx2se22i>