# CICD流程部署

**主流程成为：**

+ **Gitlab（或其他代码仓库）----> Jenkins 构建 ----> Linux服务器启动服务**

****

#### **gitlab 搭建**
```shell
mkdir /opt/gitlab                # 创建项目工作
export GITLAB_HOME=/opt/gitlab   
cd /opt/gitlab

vim docker-compose.yaml

# 下方IP改为自己服务器的内网IP
version: '3'
services:
  gitlab:
    image: 'gitlab/gitlab-ce:latest'
    container_name: gitlab
    restart: always
    hostname: '192.168.1.16:8081'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://192.168.1.16'
        gitlab_rails['gitlab_ssh_host'] = '192.168.1.16'
        gitlab_rails['gitlab_shell_ssh_port'] = 26013
    ports:
      - '8081:80'
      - '443:443'
      - '26013:22'
    volumes:
      - '$GITLAB_HOME/config:/etc/gitlab'
      - '$GITLAB_HOME/logs:/var/log/gitlab'
      - '$GITLAB_HOME/data:/var/opt/gitlab'

docker-compose up -d  # 执行

浏览器访问 http://IP:8081


如想增加IP白名单参考以下流程
配置IP白名单
docker exec -it gitlab bash
vim /etc/gitlab/gitlab.rb

nginx['custom_gitlab_server_config'] = "location ~* (.*) {
                allow 192.168.1.16;  # 允许哪个IP访问
                allow 127.0.0.1;     # 127.0.0.1 必须加
                allow 192.168.1.58;
                deny all;            # 除了以上的IP其他IP都拒绝访问
                proxy_cache off;
                proxy_pass  http://gitlab-workhorse;
                root   html;
                index  index.html index.htm;}\n"

gitlab-ctl reconfigure        # 刷新配置
```

#### **Jenkins搭建**
```shell
1. 创建服务
docker run -p 8080:8080 -p 50000:50000 -itd --privileged=true --restart always  \
--name jenkins  -v /var/lib/jenkins:/var/jenkins_home  jenkins/jenkins:lts

2. 查看初始化密码，以下有截图示例
docker logs -f --tail=200 jenskin

3. 拷贝setting.xml到指定服务，这里必须为容器映射目录要不容器里用不了
cp setting.xml /var/lib/jenkins

4. 服务器上安装jdk17，注意！！！这边必须切到容器映射目录内安装，要不容器内是用不了！！！
下边为一条命令直接复制执行即可
cd /var/lib/jenkins/  &&  wget https://repo.huaweicloud.com/openjdk/17.0.2/openjdk-17.0.2_linux-x64_bin.tar.gz &&  tar -zxvf openjdk-17.0.2_linux-x64_bin.tar.gz &&  rm -rf openjdk-17.0.2_linux-x64_bin.tar.gz  &&  
echo "
export JAVA_HOME=/var/lib/jenkins/jdk-17.0.2
export CLASSPATH=.:\$JAVA_HOME/lib/dt.jar:\$JAVA_HOME/lib/tools.jar
export PATH=\$JAVA_HOME/bin:\$PATH"  >> /etc/profile  && source /etc/profile &&  java -version && chmod -R 0777 jdk-17.0.2
到这边以上是一个命令
```

**<font style="color:#DF2A3F;">查看初始密码</font>**

![1704855726604-e4042d02-3f16-4c74-bc57-8cd93ceb87b8.png](./img/XJYGTGmx4VU12IR0/1704855726604-e4042d02-3f16-4c74-bc57-8cd93ceb87b8-777426.png)

**<font style="color:#DF2A3F;">登录Jenkins</font>**

![1704855698771-b1f02d86-d8ea-4070-b447-44a3e437d327.png](./img/XJYGTGmx4VU12IR0/1704855698771-b1f02d86-d8ea-4070-b447-44a3e437d327-677516.png)

**<font style="color:#DF2A3F;">安装插件</font>**

![1704855760505-6bf1b8f4-d9ea-4c7c-aa0b-f76944019109.png](./img/XJYGTGmx4VU12IR0/1704855760505-6bf1b8f4-d9ea-4c7c-aa0b-f76944019109-812969.png)

**<font style="color:#DF2A3F;">直接admin用户继续</font>**

![1704856421767-95083f7e-132b-41a5-90d9-acfbef44c345.png](./img/XJYGTGmx4VU12IR0/1704856421767-95083f7e-132b-41a5-90d9-acfbef44c345-245380.png)

**<font style="color:#DF2A3F;">保存并完成</font>**

![1704856430007-95d68662-4fbd-49f9-8a9c-bc4354202a17.png](./img/XJYGTGmx4VU12IR0/1704856430007-95d68662-4fbd-49f9-8a9c-bc4354202a17-236306.png)

**<font style="color:#DF2A3F;">点击配置选项</font>**

![1704856541566-c3624a0f-a0d7-43c0-9604-116cd517e139.png](./img/XJYGTGmx4VU12IR0/1704856541566-c3624a0f-a0d7-43c0-9604-116cd517e139-471864.png)

**<font style="color:#DF2A3F;">点击配置</font>**

![1704856801885-983ac2ba-1385-46d4-bb79-d1fdd74a4d66.png](./img/XJYGTGmx4VU12IR0/1704856801885-983ac2ba-1385-46d4-bb79-d1fdd74a4d66-888500.png)

**<font style="color:#DF2A3F;">配置setting.xml文件地址</font>**

![1704865975333-361eda8e-3475-48ce-8818-5521413b9693.png](./img/XJYGTGmx4VU12IR0/1704865975333-361eda8e-3475-48ce-8818-5521413b9693-619460.png)

**<font style="color:#DF2A3F;">安装jdk17，复制命令直接执行即可，安装到容器映射目录</font>**

```shell
cd /var/lib/jenkins/  &&  wget https://repo.huaweicloud.com/openjdk/17.0.2/openjdk-17.0.2_linux-x64_bin.tar.gz &&  tar -zxvf openjdk-17.0.2_linux-x64_bin.tar.gz &&  rm -rf openjdk-17.0.2_linux-x64_bin.tar.gz  &&  
echo "
export JAVA_HOME=/var/lib/jenkins/jdk-17.0.2
export CLASSPATH=.:\$JAVA_HOME/lib/dt.jar:\$JAVA_HOME/lib/tools.jar
export PATH=\$JAVA_HOME/bin:\$PATH"  >> /etc/profile  && source /etc/profile &&  java -version  && chmod -R 0777 jdk-17.0.2
```



**<font style="color:#DF2A3F;">配置jdk路径</font>**

![1704865981384-f14cc89e-14f3-4a19-9a56-30f1bafa0517.png](./img/XJYGTGmx4VU12IR0/1704865981384-f14cc89e-14f3-4a19-9a56-30f1bafa0517-720003.png)

**<font style="color:#DF2A3F;">配置maven，3.8.7版本</font>**

![1704857183802-6785191f-ff02-431c-bc8c-fd1b12b36bbb.png](./img/XJYGTGmx4VU12IR0/1704857183802-6785191f-ff02-431c-bc8c-fd1b12b36bbb-037279.png)



**<font style="color:#DF2A3F;">如果部署的服务器不是安装Jenkins的这台机器，则需要配置以下服务器用户凭据，部署在Jenkins安装的服务器上则跳过</font>**

![1704857812245-ebc90eb6-09ee-4248-9adb-f98e6468ec88.png](./img/XJYGTGmx4VU12IR0/1704857812245-ebc90eb6-09ee-4248-9adb-f98e6468ec88-132064.png)

**<font style="color:#DF2A3F;">配置服务器用户凭据</font>**

![1704857814676-15d87e98-ccf1-43f1-ad58-97a917a17811.png](./img/XJYGTGmx4VU12IR0/1704857814676-15d87e98-ccf1-43f1-ad58-97a917a17811-106714.png)



![1704857817522-d0ca518e-c6bc-45de-b930-06ad23a42bfe.png](./img/XJYGTGmx4VU12IR0/1704857817522-d0ca518e-c6bc-45de-b930-06ad23a42bfe-087644.png)



![1704857802253-93156312-0840-4e94-ac11-ae60b388763e.png](./img/XJYGTGmx4VU12IR0/1704857802253-93156312-0840-4e94-ac11-ae60b388763e-131668.png)

**<font style="color:#DF2A3F;">安装ssh插件</font>**

![1704863723875-d0fc3097-014b-4535-80ac-8f8cf9d61621.png](./img/XJYGTGmx4VU12IR0/1704863723875-d0fc3097-014b-4535-80ac-8f8cf9d61621-557597.png)

![1704863731707-9e5fc33d-7465-4dc3-8249-9f45ebd17d9d.png](./img/XJYGTGmx4VU12IR0/1704863731707-9e5fc33d-7465-4dc3-8249-9f45ebd17d9d-581352.png)

**<font style="color:#DF2A3F;">添加ssh服务器信息</font>**

![1704863946963-ada6c5cb-b711-4637-b8cb-8e60c015fed6.png](./img/XJYGTGmx4VU12IR0/1704863946963-ada6c5cb-b711-4637-b8cb-8e60c015fed6-426460.png)

![1704863955033-4f3fd887-5c61-4875-8eb4-a0797ab0dfa1.png](./img/XJYGTGmx4VU12IR0/1704863955033-4f3fd887-5c61-4875-8eb4-a0797ab0dfa1-303691.png)

![1704863959441-15d84e48-4148-4654-b9da-8ea4b950df1e.png](./img/XJYGTGmx4VU12IR0/1704863959441-15d84e48-4148-4654-b9da-8ea4b950df1e-244594.png)

![1704863968332-5f10a174-ea8d-4b74-af4e-f24d062146da.png](./img/XJYGTGmx4VU12IR0/1704863968332-5f10a174-ea8d-4b74-af4e-f24d062146da-309240.png)

**<font style="color:#DF2A3F;">到这里远程部署服务到其他机器的配置就完了，如果是部署在安装Jenkins的服务器上则跳过</font>**

**<font style="color:#DF2A3F;"></font>**

**<font style="color:#DF2A3F;">上传项目构建脚本到服务器上，最好为/var/lib/jenkins 因为需要把这个映射到容器内，里面有变量需要修改</font>**

[app.zip](https://meizi2022.yuque.com/attachments/yuque/0/2025/zip/430360/1752646012184-d927824b-bb29-4c79-b1db-04a6bc080678.zip)

1. 把这个app.zip 用idea打开
2. 批量修改里面的变量

![1704873913132-0f7c5d99-2bf3-48e2-b93a-2c5023b5c35a.png](./img/XJYGTGmx4VU12IR0/1704873913132-0f7c5d99-2bf3-48e2-b93a-2c5023b5c35a-025031.png)

3. 修改完之后重新压缩，上传到服务器/var/lib/jenkins下并解压

![1704874001960-906d50c7-3e4e-4f2b-9c62-75117746a17e.png](./img/XJYGTGmx4VU12IR0/1704874001960-906d50c7-3e4e-4f2b-9c62-75117746a17e-389565.png)

4. 切到这个目录下看下目录结构，项目目录必须为这个app目录内的第一级

![1704874139196-87fae37f-d3f8-4ad1-95c4-153925601e6f.png](./img/XJYGTGmx4VU12IR0/1704874139196-87fae37f-d3f8-4ad1-95c4-153925601e6f-804374.png)

5. 加权，要不Jenkins内无法执行这个脚本

![1704874242553-64575150-90ae-4962-ab04-5d37eabb97ed.png](./img/XJYGTGmx4VU12IR0/1704874242553-64575150-90ae-4962-ab04-5d37eabb97ed-420821.png)



**<font style="color:#DF2A3F;"></font>**

**<font style="color:#DF2A3F;">创建项目，每一个项目都需要一个jobs，jobs名称为项目的目录名称最好</font>**

![1704872699186-29e97787-96cd-49c9-b874-55620a6860d9.png](./img/XJYGTGmx4VU12IR0/1704872699186-29e97787-96cd-49c9-b874-55620a6860d9-483420.png)

**<font style="color:#DF2A3F;">配置git代码仓库地址</font>**

![1704873012703-f0890755-a70e-4c8d-a0c4-a3da7e0ca0d6.png](./img/XJYGTGmx4VU12IR0/1704873012703-f0890755-a70e-4c8d-a0c4-a3da7e0ca0d6-810146.png)

**<font style="color:#DF2A3F;">配置maven</font>**

![1704873020299-18a6ad2f-835f-478e-9a2f-fab3b15895cd.png](./img/XJYGTGmx4VU12IR0/1704873020299-18a6ad2f-835f-478e-9a2f-fab3b15895cd-619799.png)

**<font style="color:#DF2A3F;">配置maven参数：clean install -Dmaven.test.skip=true -Dmaven.repo.local=/var/jenkins_home/repo</font>**

![1704873025903-5f337d06-57e1-48bd-a569-c95054ce2194.png](./img/XJYGTGmx4VU12IR0/1704873025903-5f337d06-57e1-48bd-a569-c95054ce2194-621632.png)

**<font style="color:#DF2A3F;">配置shell脚本，编译完之后自动构建docker镜像</font>**

![1704873029122-3be986ab-0060-4464-adf5-f6446dd22fbb.png](./img/XJYGTGmx4VU12IR0/1704873029122-3be986ab-0060-4464-adf5-f6446dd22fbb-180333.png)



> 更新: 2025-07-16 14:06:52  
> 原文: <https://meizi2022.yuque.com/pm14ry/qn7run/uuhc5c1x3sgpheog>