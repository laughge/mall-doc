# middleware中间件部署文档详解

**<font style="color:#DF2A3F;">这边详解中只要Centos的，Ubuntu对于没有改什么东西，大差不差。</font>**

```shell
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



# 获取变量修改配置文件
replace_string_in_file() {
  local original_string=$1
  local  replacement_string=$2
  shift 2
  local files=("$@")
  for file in "${files[@]}";
    do
      sed -i "s!${original_string}!${replacement_string}!g" "$file"
    done
}
#replace_string_in_file 在文件中替换指定的字符串
# 举例 replace_string_in_file '127.0.0.1' "${mysql_host}"  '.env'   将.env文件内 127.0.0.1 替换成 ${mysql_host} 也就是 192.168.0.180
replace_string_in_file '127.0.0.1' "${mysql_host}"  '.env'
replace_string_in_file 'mysqlrootpassword' "${mysql_root_password}" '.env'
replace_string_in_file '3305' "${mysql_port}" '.env'
replace_string_in_file 'mysqlservicepassword' "${mysql_service_password}" 'mysql_docker/user.sql'  '.env'
replace_string_in_file 'mysqlserviceuser' "${mysql_service_user}" 'mysql_docker/user.sql'  '.env'



echo "替换基础信息完成"

# 获取现有服务器资源剩余内存
memory=$(free -g | awk 'NR==2{print $7}')
cpu=$(top -bn1 | grep "Cpu(s)" | awk '{print $8}')
disk=$(df -h / | awk 'NR==2{print $4}')

echo "剩余内存资源：${memory}GB"
echo "剩余CPU资源：${cpu}%"
echo "剩余硬盘空间：${disk}"

# 关闭firewalld,selinux
systemctl stop firewalld.service && systemctl  disable firewalld.service &&  setenforce 0
#!/biin/bash

# 检查SELINUX是否被禁用
if grep -q "^SELINUX=disabled$" /etc/selinux/config; then
  echo "SELINUX已禁用"
else
  echo "SELINUX未禁用，正开始替换..."

  # 使用sed命令替换SELINUX的值为disabled
  sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config

  echo "替换完成"
fi

# 导入yum源   该处要对应yum源     
# 华为 https://repo.huaweicloud.com/repository/conf/CentOS-8-reg.repo
# 阿里 http://mirrors.aliyun.com/repo/Centos-7.repo
# 腾讯 http://mirrors.cloud.tencent.com/repo/centos7_base.repo


# 检查Docker是否安装
if ! [ -x "$(command -v docker)" ]; then
  yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo  && sudo yum install -y docker-ce-20.10.17  &&  systemctl start docker  && touch /etc/docker/daemon.json && 
echo "{   
    \"registry-mirrors\": [\"https://mirror.ccs.tencentyun.com\",\"http://mirrors.163.com/\",\"https://registry.docker-cn.com\"], 
    \"log-driver\":\"json-file\",
	\"live-restore\": true,
    \"log-opts\":{
        \"max-size\" :\"50m\",
        \"max-file\":\"1\"
}
}"   > /etc/docker/daemon.json  && sudo systemctl daemon-reload && sudo systemctl restart docker.service && echo "Docker已成功安装" 
else
  echo "Docker已安装"
fi
  # 检查Docker Compose是否安装
  if ! [ -x "$(command -v docker-compose)" ]; then
    cp -r ./image/docker-compose /usr/local/bin/docker-compose && chmod +x /usr/local/bin/docker-compose
    docker-compose -v && echo "Docker-compose已安装"
  else
    echo "Docker Compose已安装"
  fi

# 重启docker
sudo systemctl start docker
sudo systemctl enable docker

# 开始部署中间件 mysql:8.0,xxl-job,rabbitmq,redis,nacos,es
# 判断服务端口是否占用
port_services=(
  "mysql 3305"
  "xxl-job 9010"
  "nacos 8884 7884 9884"
  "redis 6378"
  "rabbitmq 5673 15673 61616"
  "es 9199"
)
for port_service in "${port_services[@]}"; do
  service_name=$(echo "$port_service" | awk '{print $1}')
  ports=$(echo "$port_service" | awk '{for(i=2; i<=NF; i++) print $i}')

  port_in_use=0
  for port in $ports; do
    if ! netstat -tuln | awk -v port="$port" '$4 ~ /:'"$port"'/ {exit 1}'; then
      port_in_use=1
      echo "服务端口 $port 被占用"
      break
    fi
  done

  if [ $port_in_use -eq 1 ]; then
    break
  fi
done

if [ $port_in_use -eq 0 ]; then
  echo "服务端口正常"
fi

# 启动中间件服务
echo "安装中间件"
if docker-compose up -d; then
  echo "中间件已安装,请耐心等待启动完成"
else
  echo "中间件安装失败"
  exit 1
fi
sleep 40

# 拷贝初始化sql文件到容器内并导出,配置数据库严格模式
if docker cp  ./mysql_docker/user.sql  mysql8.0:/user.sql && docker cp  ./mysql_docker/init.sql  mysql8.0:/init.sql &&
   sleep 20 &&
   docker exec -it mysql8.0 bash -c "mysql --default-character-set=utf8mb4 -uroot -p${mysql_root_password} < /init.sql" &&
   docker exec -it mysql8.0 bash -c "mysql -uroot -p${mysql_root_password} < /user.sql" &&
   docker exec -it mysql8.0 bash -c "mysql -uroot -p${mysql_root_password} -e \"SET GLOBAL sql_mode='STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';\""; then
  echo "已经复制并执行 SQL 文件，并设置了 SQL 模式"
else
  echo "复制或执行 SQL 文件，或设置 SQL 模式失败"
  exit 1
fi
# 创建rabbitmq用户,并重启相关中间件连接数据库 用户 prodstomp 密码 prodstompadmin 虚拟机 prodstomp
if docker exec rabbitmq bash -c 'rabbitmqctl add_user prodstomp prodstompadmin && rabbitmqctl set_user_tags prodstomp management && rabbitmqctl   add_vhost /prodstomp && rabbitmqctl set_permissions -p /prodstomp  prodstomp ".*"  ".*" ".*"' &&
   sleep 5 &&
   docker restart xxl-job nacos; then
   echo "已经设置 RabbitMQ 并重新加载服务"
else
  echo "设置 RabbitMQ 或重新加载服务失败"
  exit 1
fi


# 拉取ES镜像
echo "vm.max_map_count=262144" >> /etc/sysctl.conf && sysctl -p
docker pull swr.cn-east-3.myhuaweicloud.com/plugins/elasticsearch:7.14.0
# 创建工作目录和ES低权限用户
useradd elsearch && echo "elsearchpassword" | passwd --stdin "elsearch" && cd /usr/local && mkdir -p es/data && chown -R elsearch:elsearch ./es && chmod 777 ./es 
cd $(dirname "$(realpath "$0")") && mkdir -p es/data && chown -R elsearch:elsearch ./es && chmod 777 -R ./es 
# 创建ES容器
docker run -itd --name elasticsearch --privileged -m 3g -p 9199:9200 -v ./es/data:/opt/es/7.14.0/data  swr.cn-east-3.myhuaweicloud.com/plugins/elasticsearch:7.14.0
echo "请耐心等待 Elasticsearch 启动成功" && sleep 200
# 配置ES密码
(echo "y";) | docker exec -i elasticsearch su - elsearch -c 'sh /opt/es/7.14.0/bin/elasticsearch-setup-passwords auto' > es-password
declare -A password
password["apm_system"]=$(awk '{print $4}' es-password | tail -n 20 | head -n 1)
curl -XPOST -u apm_system:${password["apm_system"]} "$ip:9199/_security/user/apm_system/_password" -H 'Content-Type: application/json' -d'{"password" : "'${espassword}'"}' && echo "=== ES apm_system 用户密
码修改成功 ==="
password["kibana_system"]=$(awk '{print $4}' es-password | tail -n 17  | head -n 1)
curl -XPOST -u kibana_system:${password["kibana_system"]} "$ip:9199/_security/user/kibana_system/_password" -H 'Content-Type: application/json' -d'{"password" : "'${espassword}'"}' && echo "=== ES kibana_system 用户密码修改成功 ==="
password["kibana"]=$(awk '{print $4}' es-password | tail -n 14 | head -n 1)
curl -XPOST -u kibana:${password["kibana"]} "$ip:9199/_security/user/kibana/_password" -H 'Content-Type: application/json' -d'{"password" : "'${espassword}'"}' && echo "=== ES kibana 用户密码修改成功 ==="
password["logstash_system"]=$(awk '{print $4}' es-password | tail -n 11 | head -n 1)
curl -XPOST -u logstash_system:${password["logstash_system"]} "$ip:9199/_security/user/logstash_system/_password" -H 'Content-Type: application/json' -d'{"password" : "'${espassword}'"}' && echo "=== ES logstash_system 用户密码修改成功 ==="
password["beats_system"]=$(awk '{print $4}' es-password | tail -n 8 | head -n 1)
curl -XPOST -u beats_system:${password["beats_system"]} "$ip:9199/_security/user/beats_system/_password" -H 'Content-Type: application/json' -d'{"password" : "'${espassword}'"}' && echo "=== ES beats_system 用户密码修改成功 ==="
password["remote_monitoring_user"]=$(awk '{print $4}' es-password | tail -n 5 | head -n 1)
curl -XPOST -u remote_monitoring_user:${password["remote_monitoring_user"]} "$ip:9199/_security/user/remote_monitoring_user/_password" -H 'Content-Type: application/json' -d'{"password" : "'${espassword}'"}' && echo "=== ES remote_monitoring_user 用户密码修改成功 ==="
password["elastic"]=$(awk '{print $4}' es-password | tail -n 2  | head -n 1)
curl -XPOST -u elastic:${password["elastic"]} "$ip:9199/_security/user/elastic/_password" -H 'Content-Type: application/json' -d'{"password" : "'${espassword}'"}' && echo "=== ES elastic 用户密码修改成功 ==="
sudo rm -f es-password




```



> 更新: 2025-07-16 14:06:50  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/meno1slwgmri9bwt>