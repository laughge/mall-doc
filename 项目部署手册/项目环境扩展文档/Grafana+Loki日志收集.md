# Grafana+Loki 日志收集

##### <font style="color:rgb(34, 34, 38);">Grafana+Loki+Promtail 搭建轻量级日志收集系统</font>
##### 前言
Grafana 提供 Loki 中捕获的日志行的可视化与搜索平台。

Loki 是日志记录存储与检索引擎。

Promtail 做为日志采集器，从 flog 中抓取日志行，并通过网关将它们推送给 Loki。

Promtail 是运行环境的代理（或客户端），它捕获日志行并通过网关将它们推送到 Loki 集群。在典型环境中，生成日志的应用程序和代理一起运行，但位置与 Loki 集群不同。Grafana 提供了一种对 Loki 中存储的日志进行查询并可视化查询结果的方法。



##### 安装loki
  1.1 **切换到工作目录下，如果自己创建的不是这个目录下边启动容器的映射也得改**

```shell
mkdir -p /etc/loki/conf && cd /etc/loki/conf && chmod 0777 -R /etc/loki
```

 1.2 **下载配置文件**

```shell
wget https://raw.githubusercontent.com/grafana/loki/master/cmd/loki/loki-local-config.yaml
```

  1.3 **配置文件详解**

```shell
auth_enabled: false  # 是否启用鉴权
 
server:
  http_listen_port: 3100   #http访问端口
  grpc_listen_port: 9096   #rpc访问端口
 
common:
  path_prefix: /tmp/loki    #loki
  storage:
    filesystem:
      chunks_directory: /tmp/loki/chunks    #记录块存储目录，默认chunks块上的日志数量或到期后，将chunks数据打标签后存储
      rules_directory: /tmp/loki/rules      #规则配置目录
  replication_factor: 1
  ring:
    instance_addr: 192.168.1.1   #修改为自己的IP
    kvstore:
      store: inmemory
 
query_range:         #查询规则
  results_cache:     #结果缓存
    cache:
#      embedded_cache:  #默认开启后会有提示，未配置缓存项，暂不开启
#        enabled: true
#        distributed: true
#        max_size_mb: 100
 
schema_config:      #配置索引信息
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_    #索引前缀
        period: 24h       #索引时长
 
ruler:
  alertmanager_url: http://192.168.1.1:9093   #告警通知url，修改为自己的IP
```

  1.4 **启动服务**

```shell
docker run -d --name loki --privileged=true \
--restart always -p 3100:3100 -p 9096:9096 \
-e TZ="Asia/Shanghai" -m 512m \
-v /etc/localtime:/etc/localtime:ro \
-v /usr/share/zoneinfo/:/usr/share/zoneinfo/:ro \
-v /etc/loki/conf:/mnt/config grafana/loki:2.8.2 \
-config.file=/mnt/config/loki-config.yam
```

##### 安装 Promtail
  2.1 **切换到工作目录下，如果自己创建的不是这个目录下边启动容器的映射也得改**

```shell
cd /etc/loki/conf
```

  2.2 **下载配置文件**

```shell
wget https://raw.githubusercontent.com/grafana/loki/main/clients/cmd/promtail/promtail-local-config.yaml
```

  2.3 **配置文件详解**

```shell

server:
  http_listen_port: 9080
  grpc_listen_port: 0
 
positions:
  filename: /tmp/positions.yaml   #用于记录每次读取日志文件的索引行数，如：promtail重启后从该配置中恢复日志文件的读取位置
 
clients:
  - url: http://192.168.1.1:3100/loki/api/v1/push   #推送日志流到Loki中的api
 
scrape_configs:   #发现日志文件的位置并从中提取标签
- job_name: bbb   #任务名称
  static_configs:    # 目录配置
  - targets:         # 标签
      - 192.168.1.1
    labels:
      job: bbb   #子任务名称，通常以项目命名
      __path__: /var/log/*log   #要读取的日志文件的位置，允许使用通配符/*log或/**/*.log

- job_name: aaa   # 读取多个项目的日志文件
  static_configs:
  - targets:
      - 192.168.1.1
    labels:
      job: aaa
      __path__: /var/log/test/aaa.log # 定义不同的日志文件路径
```

  2.4 **创建服务**

```shell
docker run -d --name promtail   --privileged=true  \
--restart always   -e TZ="Asia/Shanghai"  -m 512m \
-v /etc/localtime:/etc/localtime:ro   \
-v /etc/loki/conf/:/mnt/config   -v /var/log:/var/log \
grafana/promtail:2.8.2  \
-config.file=/mnt/config/promtail-config.yaml
```

##### 安装granafa
  3.1 **创建工作目录并加权**

```shell
chmod -R 0777 /etc/loki/grafana-storage
```

  3.2 **创建服务**

```shell
docker run -d  -p 3000:3000  --name=grafana  -m 512m   \
-v /etc/loki/grafana-storage:/var/lib/grafana  grafana/grafana
```

  3.3 **浏览器访问 IP:3000 （安全组记得开这个端口）**

        **<font style="color:rgb(77, 77, 77);">默认用户名和密码：admin/admin</font>**

**<font style="color:rgb(77, 77, 77);"></font>**

**<font style="color:rgb(77, 77, 77);">  </font>**<font style="color:rgb(77, 77, 77);">3.4 </font>**<font style="color:rgb(77, 77, 77);">修改为中文</font>**

![1703052944634-6468b4c4-541f-4da2-910f-212ebf529567.png](./img/tE8yx_T8MG_jpsDD/1703052944634-6468b4c4-541f-4da2-910f-212ebf529567-592790.png)

![1703053360810-f7724c73-6afc-4d44-8de4-2c31589afdce.png](./img/tE8yx_T8MG_jpsDD/1703053360810-f7724c73-6afc-4d44-8de4-2c31589afdce-379596.png)

  3.5 **添加loki插件**

![1703053435466-8d9f8ea4-4494-4021-b693-fed9536f5e5a.png](./img/tE8yx_T8MG_jpsDD/1703053435466-8d9f8ea4-4494-4021-b693-fed9536f5e5a-973414.png)

![1703053438370-c62b7e3b-d663-4dbd-a8bd-a58f844376b1.png](./img/tE8yx_T8MG_jpsDD/1703053438370-c62b7e3b-d663-4dbd-a8bd-a58f844376b1-542416.png)

![1703053610634-13bec0c6-3eb3-40cf-b5bf-5df13420130d.png](./img/tE8yx_T8MG_jpsDD/1703053610634-13bec0c6-3eb3-40cf-b5bf-5df13420130d-512302.png)

![1703053621368-cf5ec53b-b118-4764-90ae-9c39d969f2c1.png](./img/tE8yx_T8MG_jpsDD/1703053621368-cf5ec53b-b118-4764-90ae-9c39d969f2c1-207507.png)

![1703053628448-9988b0a2-db4a-42a3-be6c-5df6304d826c.png](./img/tE8yx_T8MG_jpsDD/1703053628448-9988b0a2-db4a-42a3-be6c-5df6304d826c-667809.png)

3.6** 查看日志**

![1703053702401-a830efe9-fe84-4e12-baf5-502a1b32381b.png](./img/tE8yx_T8MG_jpsDD/1703053702401-a830efe9-fe84-4e12-baf5-502a1b32381b-273564.png)

![1703053936850-119f70a1-3f23-4359-8aba-2b178dfdade1.png](./img/tE8yx_T8MG_jpsDD/1703053936850-119f70a1-3f23-4359-8aba-2b178dfdade1-280211.png)

**上方正则筛选日志介绍**

对于查询表达式的标签部分，将放在 {} 中，多个标签表达式用逗号分隔：

{app="mysql",name="mysql-backup"}

支持的符号有：

=：完全相同。

!=：不平等。

=~：正则表达式匹配。

!~：不要正则表达式匹配。

过滤表达式

编写日志流选择器后，您可以通过编写搜索表达式进一步过滤结果。搜索表达式可以文本或正则表达式。

如：

{job=“mysql”} |= “error”

{name=“kafka”} |~ “tsdb-ops.*io:2003”

{instance=~“kafka-[23]”,name=“kafka”} != kafka.server:type=ReplicaManager

支持多个过滤：

{job=“mysql”} |= “error” != “timeout”

目前支持的操作符：

|= line 包含字符串。

!= line 不包含字符串。

|~ line 匹配正则表达式。

!~ line 与正则表达式不匹配。

<font style="color:rgb(77, 77, 77);"></font>



> 更新: 2025-07-16 14:06:52  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/sq26lbgx6ygd8l05>