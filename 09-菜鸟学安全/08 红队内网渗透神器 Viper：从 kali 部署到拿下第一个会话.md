原文地址：http://mp.weixin.qq.com/s?__biz=Mzg5NDgzNjU4Mw==&mid=2247489768&idx=1&sn=14399b6be38991cd0bb27194fd5d0a52&chksm=c018d2e0f76f5bf6a09891ae09177bd1bd7a260cef159cd30bf39557d28145e7561df2c35c7c

# 08 红队内网渗透神器 Viper：从 kali 部署到拿下第一个会话

公众号：菜鸟学安全 | 作者：炫彩之星 | 发布时间：2026-11-22 00:00

![封面图](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_01.jpg)


内网渗透的工具有不少，但多数要么命令行敲到手软，要么配置复杂直接劝退。最近发现一款很强大的内网渗透工具 Viper——把会话管理、信息收集、文件管理这些内网渗透的高频操作全部做成了 Web 图形界面，浏览器里点点就能干活。

这篇文章带你把它完整跑起来：kali 上用 docker 部署 Viper，从装 docker、写 docker-compose.yml、设置登录密码，到启动登录一气呵成；然后用它生成 exe 载荷，结合已经拿到的 shell 投到靶机执行，拿下第一个会话，再演示权限查看、进程管理、文件管理这些基础操作。

整个过程照抄命令就能复现，唯一的前提是一台装好 kali 的机器——如果是 VPS 部署，文章里也给了内存不足时的虚拟内存处理办法。

## 一、安装准备：docker 与 docker-compose

Viper 基于 docker 部署，先把环境装齐。打开 kali 终端，切换到 root 用户，以下操作都在 root 下进行：

```
sudo -s
```

![kali 终端切换 root 用户](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_02.png)

安装 docker 并启动：

```
curl -sSL https://get.daocloud.io/docker | sh
service docker start
```

如下图就表示 docker 安装成功：

![docker 安装成功](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_03.png)

接着安装 docker-compose：

```
curl -L https://get.daocloud.io/docker/compose/releases/download/1.25.5/docker-compose-`uname -s`-`uname -m` > /usr/bin/docker-compose
chmod +x /usr/bin/docker-compose
```

如下图表示安装成功：

![docker-compose 安装成功](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_04.png)

如果 VPS 内存小于 2G，需要先增加 2G 虚拟内存再部署：

```
dd if=/dev/zero of=/root/swapfile2 bs=1M count=2048
chmod 0600 /root/swapfile2
mkswap /root/swapfile2
swapon /root/swapfile2
sysctl vm.swappiness=60
echo '/root/swapfile2 swap swap defaults' >> /etc/fstab
```

![增加 2G 虚拟内存](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_05.png)

## 二、部署 Viper：配置文件、密码与启动

先设置安装目录并进入：

```
export VIPER_DIR=/root/VIPER
mkdir -p $VIPER_DIR && cd $VIPER_DIR
```

![设置安装目录](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_06.png)

生成 docker-compose.yml：

```
tee docker-compose.yml <<-'EOF'
version: "3"
services:
  viper:
    image: registry.cn-shenzhen.aliyuncs.com/toys/viper:latest
    container_name: viper-c
    network_mode: "host"
    restart: always
    volumes:
      - ${PWD}/loot:/root/.msf4/loot
      - ${PWD}/db:/root/viper/Docker/db
      - ${PWD}/module:/root/viper/Docker/module
      - ${PWD}/log:/root/viper/Docker/log
      - ${PWD}/nginxconfig:/root/viper/Docker/nginxconfig
    command: ["VIPER_PASSWORD"]
EOF
```

![生成 docker-compose.yml](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_07.png)

外网 VPS 部署的话，可以把深圳的镜像源换成香港源，拉取更快：

```
registry.cn-shenzhen.aliyuncs.com/toys/viper:latest
↓ 替换为
registry.cn-hongkong.aliyuncs.com/toys/viper:latest
```

Viper 不允许使用默认密码，要先设置自定义登录密码（这里我设成 2000），再把密码写进 docker-compose.yml：

```
export VIPER_PASSWORD=diypassword
sed -i "s/VIPER_PASSWORD/$VIPER_PASSWORD/g" docker-compose.yml
```

![设置登录密码](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_08.png)

以上执行正确的话，效果如下：

![密码写入配置文件](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_09.png)

启动 Viper——注意所有 docker-compose 命令必须在安装目录里执行才会有效果：

```
cd $VIPER_DIR
docker-compose up -d
```

等待 15 秒系统启动，访问 `https://yourvpsip:60000` 登录，用户名 root，密码就是刚才自定义的那个。如果你用 VPS 部署，请确认防火墙开放了 60000 端口以及后续监听需要的端口。

![启动 Viper 并访问 60000 端口](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_10.png)

本地实验环境访问 `https://192.168.55.131:60000/#/main`，登录进去后：

![登录 Viper 平台](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_11.png)

## 三、生成载荷，拿下第一个会话

部署完成，接下来演示怎么生成载荷、返回会话。点击「监听载荷」→「新增载荷」：

![监听载荷功能入口](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_12.png)

![新增载荷](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_13.png)

这里我选 Windows 的载荷，也就是 exe，主机填 kali 的 IP 地址：

![选择 Windows 载荷并填写主机](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_14.png)

端口设置为 2000，监听主机就配好了：

![设置监听端口](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_15.png)

这样就会生成一个 exe 木马文件。结合之前已经拿到的 shell，通过文件上传功能把它投上去：

![通过已拿到的 shell 上传载荷](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_16.png)

上传成功，文件就是 shell.exe。进入终端执行它：

![上传成功 shell.exe](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_17.png)

![终端执行载荷](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_18.png)

可以看到目标主机已经上线，返回了一个会话。

## 四、会话信息收集

有了会话，就能做内网信息收集了：

![查看主机信息](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_19.png)

先看权限信息：

![查看权限信息](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_20.png)

进程信息也一目了然，还可以直接在界面上修改或删除进程：

![查看进程信息](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_21.png)

![进程管理操作](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_22.png)

文件管理同样在浏览器里直接完成：

![文件管理](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_23.png)

进入会话查看 IP：

![查看 IP 地址](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_24.png)

最后看看机器有没有加入域：

```
shell wmic computersystem get domain
```

![查询是否存在域](08_红队内网渗透神器_Viper：从_kali_部署到拿下第一个会话_img_25.png)

发现这台机器不存在域、没有加入域内，域渗透的部分就到这里不展开，后面会给大家带来更多渗透测试工具的介绍。

## 写在最后

Viper 的定位很清楚：把 MSF 这类命令行框架的操作搬进浏览器，会话、进程、文件、权限全部图形化，对刚接触内网渗透的人非常友好。这篇文章只走到了「部署 + 上线 + 基础信息收集」，横向移动、权限维持这些进阶玩法，后面配合更多工具慢慢展开。

防御角度提醒一句：这类 C2 平台的载荷落地和上线通信特征是检测重点——终端侧盯 exe 落地和可疑父进程，网络侧对异常外联端口做告警，就能掐断大部分这类上线链路。
