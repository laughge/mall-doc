# EFK

> 注释：
>
> + Elasticsearch丶Filebeat丶Kibnan的版本必须统一，这边使用的都是和我们业务相同的 7.14.0 版本
> + Elasticsearch 可以选择线上的也可以在搞一下，看自己
> + 这边 Filebeat 的 input 是用的 log 类型，output使用的 Elasticsearch
> + 
>

#### 第一步丶映射日志文件
[update-file.sh](https://meizi2022.yuque.com/attachments/yuque/0/2025/sh/430360/1752646012251-dc05ac4d-513c-4d31-9877-697f25a7d9bc.sh)

> **下载上方脚本在服务部署主机上执行，主要作用为删除原有服务容器，重新创建一个新的容器并且添加 logs 日志文件映射参数 -v /var/log/gruul/服务名:/logs ，把容器里的logs日志文件映射到宿主机上，方便Filebeat采集，此操作会短暂影响项目运行状态，生产环境慎用。**
>
> ****
>
> **示例效果：**![1715930903132-859aaced-3cb7-42c0-9629-d3350c1d5519.png](./img/mK-lml15OtxuwVUf/1715930903132-859aaced-3cb7-42c0-9629-d3350c1d5519-918678.png)
>

#### **第二步丶部署Filebeat**
> **这边直接跳过部署Elasticsearch了，可以参考中间件部署文档**
>
> **这边挂一下官方链接，可以自行学习其他：**
>
> **官网文档地址： **[**https://www.elastic.co/guide/index.html**](https://www.elastic.co/guide/index.html)
>
> **rpm包/源码下载地址：**[**https://www.elastic.co/cn/downloads**](https://www.elastic.co/cn/downloads)
>
> **filebeat rpm包下载：wget **[**https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.14.0-x86_64.rpm**](https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.14.0-x86_64.rpm)
>
> **filebeat官方文档：**[**https://www.elastic.co/guide/en/beats/filebeat/7.14/configuration-filebeat-options.html**](https://www.elastic.co/guide/en/beats/filebeat/7.14/configuration-filebeat-options.html)
>

2-1）安装 Filebeat

```shell
# 切到一个单独目录
mkdir /opt/es  && cd /opt/es

# 安装filebeat  跟ES版本一致
wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.14.0-x86_64.rpm
yum -y localinstall  filebeat-7.14.0-x86_64.rpm
```

2-2）创建配置文件

```yaml
# 创建配置文件
vim filebeat.yml

filebeat.inputs:                             # Filebeat 的输入配置开始的地方
- type: log                                  # 这是一个日志输入类型从文件中获取
  enabled: true                              # 这个输入被启用
  paths:                                     # 这个输入会读取以下路径的日志文件
    - /var/log/gruul/addon-rebate/*.log*     # 这是要读取的日志文件的路径
  tags: ["addon-rebate"]                     # 这个输入的日志会被添加 "addon-rebate" 标签方便筛选日志
  multiline.type: pattern                    # 指定多行匹配的类型，可选值为"pattern","count"
  multiline.pattern: '^\d{4}'                # 数字开头的行匹配四次,也就是以年份为开头的是一行,不是以年份开头的拼接到上一行
  multiline.negate: true
  multiline.match: after

- type: log                                  # 这是另一个日志输入类型
  enabled: true                              # 这个输入也被启用
  paths:                                     # 这个输入会读取以下路径的日志文件
    - /var/log/gruul/addon-distribute/*.log* # 这是要读取的日志文件的路径
  tags: ["addon-distribute"]                 # 这个输入的日志会被添加 "addon-distribute" 标签方便筛选日志
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after
  
- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-invoice/*.log*
  tags: ["addon-invoice"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-live/*.log*
  tags: ["addon-live"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-bargain/*.log*
  tags: ["addon-bargain"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after
  
- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-matching-treasure/*.log*
  tags: ["addon-matching-treasure"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after  

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-coupon/*.log*
  tags: ["addon-coupon"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-shop-store/*.log*
  tags: ["addon-shop-store"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-full-reduction/*.log*
  tags: ["addon-full-reduction"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-team/*.log*
  tags: ["addon-team"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-integra/*.log*
  tags: ["addon-integra"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-seckill/*.log*
  tags: ["addon-seckill"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-member/*.log*
  tags: ["addon-member"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-platform/*.log*
  tags: ["addon-platform"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-freight/*.log*
  tags: ["addon-invoice"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/addon-intra-city-distribution/*.log*
  tags: ["addon-live"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after


- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-carrier-pigeon/*.log*
  tags: ["addon-coupon"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-cart/*.log*
  tags: ["gruul-mall-cart"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-order/*.log*
  tags: ["gruul-mall-order"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-payment/*.log*
  tags: ["gruul-mall-payment"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-search/*.log*
  tags: ["gruul-mall-search"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-afs/*.log*
  tags: ["gruul-mall-afs"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-shop/*.log*
  tags: ["gruul-mall-shop"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-storage/*.log*
  tags: ["gruul-mall-storage"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-user/*.log*
  tags: ["gruul-mall-user"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after
  
- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-goods/*.log*
  tags: ["gruul-mall-goods"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after
  
- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-uaa/*.log*
  tags: ["gruul-mall-uaa"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after
  
- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-live/*.log*
  tags: ["gruul-mall-live"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

- type: log 
  enabled: true
  paths:
    - /var/log/gruul/gruul-mall-overview/*.log*
  tags: ["gruul-mall-overview"]
  multiline.type: pattern
  multiline.pattern: '^\d{4}'
  multiline.negate: true
  multiline.match: after

output.elasticsearch:                  # Filebeat 的输出配置开始的地方，这里配置了 Elasticsearch 作为输出
  hosts: ["http://192.168.1.12:9200"]  # ES主机地址
  username: "elastic"                  # 连接 Elasticsearch 的用户名
  password: "123qqq...A"               # 连接 Elasticsearch 的密码
  indices:                             # 针对不同的日志，定义不同的索引名规则
    - index: "addon-rebate-%{+yyyy.MM.dd}"      # 当标签包含 "addon-rebeat" 时，使用这个索引名规则
      when.contains:                                               # 当满足以下条件时
        tags: "addon-rebate"                                       # 日志的标签包含 "addon-rebeat" 的创建到一个索引中
   
    - index: "addon-distribute-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-distribute"  

    - index: "addon-invoice-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-invoice"  
		
    - index: "addon-live-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-live" 

    - index: "addon-bargain-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-bargain" 
        
    - index: "addon-matching-treasure-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-matching-treasure"  
		
    - index: "addon-coupon-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-coupon" 

    - index: "addon-shop-store-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-shop-store" 
		
    - index: "addon-full-reduction-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-full-reduction"  
		
    - index: "addon-team-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-team" 

    - index: "addon-integral-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-integral" 
		
    - index: "addon-seckill-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-seckill"  
		
    - index: "addon-member-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-member" 

    - index: "addon-platform-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-platform" 
		
    - index: "addon-freight-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-freight"  
		
    - index: "addon-intra-city-distribution-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "addon-intra-city-distribution" 

    - index: "gruul-mall-carrier-pigeon-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-carrier-pigeon" 
		
    - index: "gruul-mall-cart-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-cart"  
		
    - index: "gruul-mall-order-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-order" 

    - index: "gruul-mall-payment-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-payment" 
		
    - index: "gruul-mall-search-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-search"  
		
    - index: "gruul-mall-afs-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-afs" 

    - index: "gruul-mall-shop-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-shop" 
		
    - index: "gruul-mall-storage-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-storage"  
		
    - index: "gruul-mall-uaa-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-uaa" 

    - index: "gruul-mall-user-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-user" 
		
    - index: "gruul-mall-goods-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-goods"  
		
    - index: "gruul-mall-live -%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-live " 

    - index: "gruul-mall-overview-%{+yyyy.MM.dd}"       
      when.contains:                                             
        tags: "gruul-mall-overview" 
		
# 禁用索引生命周期管理
setup.ilm.enabled: false
# 设置索引模板的匹配模式
setup.template.name: "gruul,addon"
# 设置索引模板的匹配模式
setup.template.pattern: "gruul*,addon*"
#覆盖已有的索引模板
setup.template.overwrite: false
# 配置索引模板，分片和副本
setup.template.settings:
  index.number_of_shards: 1
  index.number_of_replicas: 0
```



3）运行测试效果

```shell
filebeat -e -c filebeta.yml
```







> 更新: 2025-07-16 14:06:52  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/bo2i89lg4yx5xda2>