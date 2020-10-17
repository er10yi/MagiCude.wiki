## 防火墙配置

### 开启iptables

部署脚本会关闭防火墙

```shell
systemctl stop firewalld.service # firewalld
systemctl disable firewalld.service # firewalld
systemctl stop iptables.service # iptables
systemctl disable iptables.service # iptables
```

**如果是生产服务器，建议配置防火墙，内网部署可酌情配置，以iptables为例，firewall自行搜索配置**

1. 停用firewall，如果已是iptables，跳过此步骤

```shell
systemctl stop firewalld.service 
systemctl disable firewalld.service
firewall-cmd --state
```

2. 安装iptables，如果已安装，跳过此步骤

```shell
 yum -y install -y iptables iptables-services
 systemctl start iptables.service # 运行
 systemctl enable iptables.service # 开机启动
```

3. 确认已成功运行

```shell
 service iptables status
```

![运行iptables](https://github.com/er10yi/MagiCude/raw/master//使用说明图1/运行iptables.png)

### 运行的程序及端口

|       软件        |       部署位置       |               端口               |
| :---------------: | :------------------: | :------------------------------: |
|   eurekaapp.jar   |     center服务器     |               8686               |
|   centerapp.jar   |     center服务器     |             53 9001              |
|   agentapp.jar    |     agent服务器      |               9991               |
|  magicude_mysql   | center服务器的docker |               3306               |
|  magicude_redis   | center服务器的docker |               6379               |
| magicude_rabbitmq | center服务器的docker | 4369 5671 5672 15671 15672 25672 |
|     nginxApp      | center服务器的docker |                80                |

**注意：直接在服务器INPUT链上限制docker的端口是没用的，需要在docker的转发链上限制，参考下文脚本说明**

### 生产环境配置参考

系统仅需以下端口，即可正常运行；如果有更多的端口需求，如本地访问服务器数据库或Redis，可参考下文脚本说明

![生产环境防火墙配置](https://github.com/er10yi/MagiCude/blob/master/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E5%9B%BE1/%E7%94%9F%E4%BA%A7%E7%8E%AF%E5%A2%83%E9%98%B2%E7%81%AB%E5%A2%99%E9%85%8D%E7%BD%AE.png)

### center防火墙配置脚本说明

这里是iptables的规则，第三和第四步**agent的ip和本地出口ip按实际修改**

```shell
# 1.禁止访问8686、9001、9991
iptables -I INPUT -p tcp --dport 8686 -j DROP -m comment --comment "禁止访问8686端口"
iptables -I INPUT -p tcp --dport 9001 -j DROP -m comment --comment "禁止访问9001端口"
iptables -I INPUT -p tcp --dport 9991 -j DROP -m comment --comment "禁止访问9991端口" # 如果center服务器上没有部署agent，这条不执行也可以

# 2.增加127.0.0.1对8686、9001、9991的访问
iptables -I INPUT -s 127.0.0.1 -p tcp --dport 8686 -j ACCEPT -m comment --comment "localhost对8686端口的访问"
iptables -I INPUT -s 127.0.0.1 -p tcp --dport 9001 -j ACCEPT -m comment --comment "localhost对9001端口的访问"
iptables -I INPUT -s 127.0.0.1 -p tcp --dport 9991 -j ACCEPT  -m comment --comment "localhost对9001端口的访问" # 如果center服务器上没有部署agent，这条不执行也可以

# 3.增加agent对8686端口的访问，如有多个agent，需要加多个
iptables -I INPUT -s agent 2的ip -p tcp --dport 8686 -j ACCEPT -m comment --comment "agent2对8686端口的访问"
iptables -I INPUT -s agent 3的ip -p tcp --dport 8686 -j ACCEPT -m comment --comment "agent3对8686端口的访问"

# 4.增加本地出口ip对8686、9001、9991的访问
iptables -I INPUT -s 本地出口ip -p tcp --dport 9001 -j ACCEPT -m comment --comment "本地出口ip对9001端口的访问"
iptables -I INPUT -s 本地出口ip -p tcp --dport 8686 -j ACCEPT -m comment --comment "本地出口ip对8686端口的访问"
iptables -I INPUT -s 本地出口ip -p tcp --dport 9991 -j ACCEPT -m comment --comment "本地出口ip对9991端口的访问" # 这条不加也行，agent只与center通信

service iptables save
service iptables restart
```

这里是iptables的DOCKER规则，第三步和第四步**本地出口ip和agent的ip按实际修改**

**需要保持Accept -> Reject -> docker Accept的顺序**，即严格按照以下顺序操作

```shell
# 1.docker启动所需软件，如果是运行部署脚本之后才执行，需要先重启docker和魔方后再操作
# 重启docker
systemctl restart docker
# 重启魔方
./magicude start

# 2.插入规则
iptables -I DOCKER -p tcp --dport 80 -j REJECT
iptables -I DOCKER -p tcp --dport 3306 -j REJECT
iptables -I DOCKER -p tcp --dport 25672 -j REJECT
iptables -I DOCKER -p tcp --dport 15672 -j REJECT
iptables -I DOCKER -p tcp --dport 15671 -j REJECT
iptables -I DOCKER -p tcp --dport 5672 -j REJECT
iptables -I DOCKER -p tcp --dport 5617 -j REJECT
iptables -I DOCKER -p tcp --dport 4369 -j REJECT
iptables -I DOCKER -p tcp --dport 6379 -j REJECT

# 3.本地出口ip访问docker容器，这里全部端口允许，本地出口ip按实际修改
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 80 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 3306 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 6379 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 25672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 15672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 15671 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 5672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 5617 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s 本地出口ip --dport 4369 -j ACCEPT

# 4.agent访问center，有多个agent按实际修改
iptables -I DOCKER -p tcp -m tcp -s agent 2的ip --dport 6379 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 2的ip --dport 25672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 2的ip --dport 15672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 2的ip --dport 15671 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 2的ip --dport 5672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 2的ip --dport 5617 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 2的ip --dport 4369 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 3的ip --dport 6379 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 3的ip --dport 25672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 3的ip --dport 15672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 3的ip --dport 15671 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 3的ip --dport 5672 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 3的ip --dport 5617 -j ACCEPT
iptables -I DOCKER -p tcp -m tcp -s agent 3的ip --dport 4369 -j ACCEPT
```

### agent防火墙配置脚本说明

第三步和第四步**center的ip和本地出口ip按实际修改**

``` shell
# 1.禁止对9991的访问
iptables -I INPUT -p tcp --dport 9991 -j DROP  -m comment --comment "禁止访问9991端口"

# 2.增加127.0.0.1对9991的访问
iptables -I INPUT -s 127.0.0.1 -p tcp --dport 9991 -j ACCEPT -m comment --comment "localhost对9991端口的访问"

# 3.增加center对9991的访问，center的ip
iptables -I INPUT -s center的ip -p tcp --dport 9991 -j ACCEPT  -m comment --comment "center对9991端口的访问"

# 4.增加本地出口ip对9991的访问（其实没啥必要，agent只与center通信），本地出口ip按实际修改
iptables -I INPUT -s 本地出口ip -p tcp --dport 9991 -j ACCEPT -m comment --comment "本地出口ip对9991端口的访问"
```

### 脚本执行结果参考

```shell
iptables --line -nvL INPUT # 查看服务器防火墙规则
```

![center防火墙规则](https://github.com/er10yi/MagiCude/raw/master//使用说明图1/center防火墙规则.png)

```shell
iptables -L DOCKER -n --line-number # 查询DOCKER表并显示规则编号
```

![center docker防火墙规则](https://github.com/er10yi/MagiCude/blob/master/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E5%9B%BE1/center%20docker%E9%98%B2%E7%81%AB%E5%A2%99%E8%A7%84%E5%88%99.png)