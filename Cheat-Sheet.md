# 备忘录

## docker 的一些使用操作

```shell
# 删除镜像
docker rmi 镜像/镜像id
# 删除容器
docker rm 容器/容器id
# 启动容器
docker start 容器/容器id
# 停止容器
docker stop 容器/容器id
# 查看容器日志
docker logs -f 容器
# 重启docker
systemctl restart docker
```

## iptables 的一些操作

```shell
iptables --line -nvL INPUT # 查看服务器防火墙规则
iptables -D INPUT num # 删除服务器防火墙第几num条规则（需要明确的数字）
service iptables save # 保存服务器防火墙规则
service iptables restart # 重启服务器防火墙

iptables -L DOCKER -n --line-number # 查询DOCKER表并显示规则编号
iptables -D DOCKER num # 删除DOCKER表第几num条规则（需要明确的数字）
```

## 解决GitHub图片无法加载问题
[来源参考](https://blog.csdn.net/qq_38232598/article/details/91346392)，host文件加入以下
```
# GitHub Start 
#140.82.113.3      github.com
140.82.114.20     gist.github.com

151.101.184.133    assets-cdn.github.com
151.101.184.133    raw.githubusercontent.com
151.101.184.133    gist.githubusercontent.com
151.101.184.133    cloud.githubusercontent.com
151.101.184.133    camo.githubusercontent.com
151.101.184.133    avatars0.githubusercontent.com
199.232.68.133     avatars0.githubusercontent.com
199.232.28.133     avatars1.githubusercontent.com
151.101.184.133    avatars1.githubusercontent.com
151.101.184.133    avatars2.githubusercontent.com
199.232.28.133     avatars2.githubusercontent.com
151.101.184.133    avatars3.githubusercontent.com
199.232.68.133     avatars3.githubusercontent.com
151.101.184.133    avatars4.githubusercontent.com
199.232.68.133     avatars4.githubusercontent.com
151.101.184.133    avatars5.githubusercontent.com
199.232.68.133     avatars5.githubusercontent.com
151.101.184.133    avatars6.githubusercontent.com
199.232.68.133     avatars6.githubusercontent.com
151.101.184.133    avatars7.githubusercontent.com
199.232.68.133     avatars7.githubusercontent.com
151.101.184.133    avatars8.githubusercontent.com
199.232.68.133     avatars8.githubusercontent.com

# GitHub End
```