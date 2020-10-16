## 说明

1. **本文档为快速部署说明，快速上手见[《快速上手指南》](https://github.com/er10yi/MagiCude/blob/master/%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E6%8C%87%E5%8D%97.md )，分布式部署及详细使用说明文档见[《使用说明》](https://github.com/er10yi/MagiCude/blob/master/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md )，开发说明见[《开发说明》](https://github.com/er10yi/MagiCude/blob/master/%E5%BC%80%E5%8F%91%E8%AF%B4%E6%98%8E.md )**

2. 如果部署在生产环境，请参考使用说明配置防火墙

3. 前端项目见 [MagiCude-admin](https://github.com/er10yi/MagiCude-admin)

## 要求

1. 所有内容编码均为utf-8

2. 服务器系统要求 CentOS 7.x

## 三步快速部署

### 1.生成配置文件

[Releases页面](https://github.com/er10yi/MagiCude/releases)下载最新部署包解压后，deploy目录下双击```GenPass.bat```（Windows下，*uinx/mac直接执行```GenPass.bat```里面的内容就行了），将在当前目录生成newPass.txt，新的配置文件和初始化脚本会自动复制到MagiCude目录下

### 2.将deploy目录下的MagiCude上传到服务器root目录下

### 3.初始化环境并运行系统

终端执行```sh initCenterEnvironmentAndStart.sh```，初始化环境和数据并启动系统

**需要手动选择center的ip地址**

![选择ip](https://github.com/er10yi/MagiCude/blob/master/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E5%9B%BE1/%E9%80%89%E6%8B%A9ip.png)

安装结束时，如果没有错误信息，则成功安装

## 登录魔方-MagiCude

访问服务器ip登录

```
账号：MagiCude
密码：见newPass.txt（admin那行，用户名是MagiCude，不是admin）
```

![登录页面](https://github.com/er10yi/MagiCude/tree/master/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E5%9B%BE1/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png )
