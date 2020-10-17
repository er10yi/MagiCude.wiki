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

