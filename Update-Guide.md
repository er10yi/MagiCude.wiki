
## v2.0.28更新到v2.1

release页面下载[v2.1](https://github.com/er10yi/MagiCude/releases/tag/v2.1)部署包解压

数据库：

1. 本地电脑连接魔方的MySQL数据库后，在```magicude```数据库执行```update.sql```，用于新增表和修改部分表信息

center端：

1. 复制```deploy\MagiCude```的以下文件到center服务器

   ```shell
   centerapp.jar
   agentapp.jar
   update.zip
   ```

2. center服务器```MagiCude```下执行

   ```shell
   ./magicude restart # 重启服务
   sh update.sh # 升级前端
   ```

agent端:

1. 复制```deploy\MagiCude```的以下文件到center服务器

   ```
   agentapp.jar
   ```

2. agent服务器```MagiCude```下执行

   ```shell
   sh stopAgent.sh # 停止agent
   sh runAgent.sh # 启动agent
   ```


***

## v2.0.20更新到v2.0.28

release页面下载[v2.0.28](https://github.com/er10yi/MagiCude/releases/tag/v2.0.28)部署包解压

center端：
1. 复制```deploy\MagiCude```的以下文件到center服务器MagiCude目录
   ```shell
   centerapp.jar
   agentapp.jar
   update.sh
   update.zip
   ```
2. center服务器```MagiCude```下执行
   ```shell
   ./magicude restart # 重启服务
   sh update.sh # 升级前端
   ```
agent端:
1. 复制```deploy\MagiCude```的以下文件到agent服务器MagiCude目录
   ```
   agentapp.jar
   ```
2. 复制```deploy\defaultConf```的以下文件到agent服务器MagiCude目录
   ```
   stopAgent.sh
   ```
3. agent服务器```MagiCude```下执行
   ```shell
   sh stopAgent.sh # 停止agent
   sh runAgent.sh # 启动agent
   ```

***

## 前端更新说明（实验性）
1. 将dist.*.zip更新包和update.sh上传到center服务器的MagiCude目录下
2. 执行update.sh(首次升级需要手动选服务器ip)

***

## v2.0.2更新到v2.0.20
release页面下载v2.0.20部署包解压

center端：
1. center服务器执行 ```magicude stop``` 停止服务
2. 停止nmap和masscan
```
kill -9 $(pidof nmap)
kill -9 $(pidof masscan)
```
3. 复制```deploy\MagiCude```目录下的centerapp.jar和agentapp.jar到服务器
4. 将center服务器MagiCude下的dist文件夹删除
5. 复制```deploy\MagiCude```目录下的dist文件夹到center服务器MagiCude目录下
6. 服务器手动修改api地址，需要手填写实际的ip：```sed -i "s/127.0.0.1/服务器的实际ip/g" root/MagiCude/dist/static/js/app.*.js```
7. 执行 ```magicude start``` 启动服务

agent端:
1. 停止nmap和masscan
```
kill -9 $(pidof nmap)
kill -9 $(pidof masscan)
```
2. agen服务器执行```sh stopAgent.sh```
3. 复制```deploy\MagiCude```目录下的agentapp.jar到agent服务器
4. agen服务器执行```sh runAgent.sh```
***
