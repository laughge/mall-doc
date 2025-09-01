# skywalking监控Linux服务器

<font style="color:rgb(61, 68, 80);">Linux服务器接入Skywalking也需要两个工具:</font>

<font style="color:#DF2A3F;">node_exporter</font>

<font style="color:#DF2A3F;">pentelemetry-collector</font>

<font style="color:rgb(61, 68, 80);">他们一个负责数据库的数据采集,一个负责将采集到的数据汇总后发送给Skywalking的OAP服务,并最终通过UI展示在界面上.</font>

<font style="color:rgb(61, 68, 80);">所以,我们需要先安装这两个工具,虽然node_exporter支持容器化运行,但是需要额外配置一些其他的东西,所以我们采取直接运行在linux主机上.(官网的最佳实践也是建议直接跑在服务器中)</font>

## <font style="color:rgb(0, 0, 0);">1.我们需要先安装node_exporter,下载地址如下:</font>
[<font style="color:rgb(61, 68, 80);">Release 1.6.1 / 2023-06-17 · prometheus/node_exporter (github.com)</font>](https://github.com/prometheus/node_exporter/releases/tag/v1.6.1)

<font style="color:rgb(61, 68, 80);">各位根据需要,自行下载,(需小技巧上网，或找启山运维要一下)</font>

<font style="color:rgb(61, 68, 80);">然后我们将下好的压缩包复制到服务器上</font>

<font style="color:rgb(61, 68, 80);">通过命令解压,如下:</font>

```shell
tar -xvf node_exporter-1.6.1.linux-amd64.tar.gz
```

<font style="color:rgb(61, 68, 80);">然后,我们需要创建一个系统服务,让node_exporter能够开机自启并通过系统管控,执行命令如下:</font>

```shell
vim /etc/systemd/system/node_exporter.service
```

<font style="color:rgb(61, 68, 80);">复制如下内容:</font>

```shell
[Unit]
Description=node exporter service
Documentation=https://prometheus.io
After=network.target

[Service]
Type=simple
User=root
Group=root
ExecStart=/home/skywalking/node_exporter-1.6.1.linux-amd64/node_exporter #这里是node_exporter的解压地址,修改完记得删除这行注释
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

<font style="color:rgb(61, 68, 80);">执行命令刷新系统服务命令:</font>

```shell
systemctl daemon-reload
```

<font style="color:rgb(61, 68, 80);">开启node_exporter服务命令:</font>

```shell
systemctl start node_exporter
```

<font style="color:rgb(61, 68, 80);">这里服务默认监听9100端口,请勿占用,如需变更,可以自行百度...</font>

<font style="color:rgb(61, 68, 80);">这样就完成了node_exporter的安装</font>

<font style="color:rgb(61, 68, 80);"></font>

## <font style="color:rgb(0, 0, 0);">2.修改pentelemetry-collector的配置</font>
<font style="color:rgb(61, 68, 80);">我们直接修改otel-collector-config.yaml如下:</font>

```shell
receivers:
  prometheus:
    config:
      scrape_configs:
        - job_name: "vm-monitoring" # make sure to use this in the vm.yaml to filter only VM metrics
          scrape_interval: 10s
          static_configs:
            - targets: ['gateway.docker.internal:9100'] # 这里是主机服务器的采集地址
  prometheus/2:
    config:
     scrape_configs:
       - job_name: 'mysql-monitoring'
         scrape_interval: 5s
         static_configs:
           - targets: ['gateway.docker.internal:9104']  # 这里是主机mysql的采集地址
             labels:
               host_name: showcase

processors:
  batch:
  batch/2:

exporters:
  otlp:
    endpoint: gateway.docker.internal:11800 # 这里是OAP Server address

    tls:
      insecure: true
  otlp/2:
    endpoint: gateway.docker.internal:11800  # 这里是OAP Server address
    tls:
      insecure: true
    #insecure: true

service:
  pipelines:
    metrics:
      receivers: [prometheus]
      processors: [batch]
      exporters: [otlp]
    metrics/2:
      receivers: [prometheus/2]
      processors: [batch/2]
      exporters: [otlp/2]
```

<font style="color:rgb(61, 68, 80);">改好配置后,我们重启上面的pentelemetry-collector服务即可</font>

## <font style="color:rgb(0, 0, 0);">3.效果预览</font>
![1697711111572-d0819ab0-50b0-4602-8599-2ae0daf0ecc8.png](./img/QRgEsCkjTVaxQSuH/1697711111572-d0819ab0-50b0-4602-8599-2ae0daf0ecc8-952648.png)



> 更新: 2025-07-16 14:06:52  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/ks2tpgr5vgm473pq>