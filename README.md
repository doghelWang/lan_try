# lan_try
内网穿透研究

Headscale 自建局域网小记
1. 简介
什么是 Tailscale 与 Headscale？
Tailscale 是一款基于 WireGuard 协议的零配置 VPN 工具，它可以轻松地将处于不同网络环境（NAT 后）的设备组成一个虚拟局域网。

Tailscale 的商业模式是：客户端（Control Plane）开源，但控制服务器（Control Server）闭源且收费（虽然有免费额度，但受限于设备数量和自定义功能）。

Headscale 是 Tailscale 控制服务器的开源实现。通过自建 Headscale，我们可以：

解除设备数量限制。

完全掌控网络数据隐私。

自定义网段和路由规则。

本文记录了在一台云服务器（Ubuntu）上部署 Headscale，并将 Linux（树莓派）、macOS 和云主机本身组建到一个虚拟局域网的过程。

2. 环境准备
服务端：一台拥有公网 IP 的云主机（本文示例 IP：1.2.3.4，系统：Ubuntu 22.04）。

客户端 A：树莓派 5（位于家庭宽带 NAT 后）。

客户端 B：Mac mini（M4 芯片，位于公司网络）。

软件版本：Headscale v0.23+ （注意：新版本命令有较大变化）。

3. 服务端部署 (Headscale)
3.1 安装
直接从 GitHub Release 页面下载 .deb 包安装（推荐）或使用 Docker。

Bash

# 下载最新版本 (示例)
wget https://github.com/juanfont/headscale/releases/download/v0.23.0/headscale_0.23.0_linux_amd64.deb

# 安装
sudo dpkg -i headscale_0.23.0_linux_amd64.deb

# 设置开机自启
sudo systemctl enable headscale
3.2 配置
编辑配置文件 /etc/headscale/config.yaml。核心修改以下几项：

YAML

# 监听地址，设置为 0.0.0.0 以允许外网访问
listen_addr: 0.0.0.0:8080

# 极其重要：客户端连接的地址
# 如果没有域名，直接用 http://<公网IP>:8080
server_url: http://1.2.3.4:8080

# IP 前缀，也就是虚拟局域网的网段
ip_prefixes:
  - 100.64.0.0/10
启动服务：

Bash

sudo systemctl start headscale
# 查看端口占用确认启动成功
sudo netstat -tulnp | grep 8080
4. 用户与鉴权管理
在 Headscale v0.23+ 版本中，CLI 命令发生了变化，不再支持直接通过用户名生成 Key，必须使用用户 ID。

4.1 创建用户
Bash

headscale users create myadmin
4.2 获取用户 ID (关键步骤)
由于新版命令限制，必须先查出用户的 uint ID：

Bash

headscale users list
输出示例：

Plaintext

ID | Name    | Created
1  | myadmin | 2024-01-01 10:00:00
记下这里的 ID，假设为 1。

4.3 生成预共享密钥 (Preauthkey)
使用查到的 ID 生成一个 24 小时有效的密钥：

Bash

# -e 指定过期时间，--user 指定用户ID
headscale preauthkeys create --user 1 -e 24h
输出示例： 0123456789abcdef0123456789abcdef (请复制保存)

5. 客户端接入
5.1 Linux 客户端 (树莓派)
安装 Tailscale：

Bash

curl -fsSL https://tailscale.com/install.sh | sh
注册到 Headscale：

Bash

# --accept-routes 用于接收子网路由
sudo tailscale up --login-server http://1.2.3.4:8080 --authkey <刚才生成的Key> --accept-routes
验证： 执行 tailscale status，状态应为 active。

5.2 macOS 客户端 (Mac mini)
注意：建议使用 Tailscale 官网下载的 Standalone 版本（.dmg），不要使用 App Store 版本，因为 Standalone 版本对命令行支持更好。

安装：拖入应用程序文件夹并运行。

设置别名 (可选，方便操作)：

Bash

alias tailscale="/Applications/Tailscale.app/Contents/MacOS/Tailscale"
完全退出旧账号 (如果之前登录过)：

Bash

tailscale logout
注册到 Headscale： 你需要为 Mac 生成一个新的 Key，或者使用之前的 Key（如果创建时加了 --reusable）。

Bash

tailscale up --login-server http://1.2.3.4:8080 --authkey <新生成的Key> --accept-routes
5.3 服务端自身接入 (容易被忽略的一步)
误区：Headscale 服务端本身只是“控制塔台”，默认并不在虚拟局域网的“飞机编队”里。如果希望云主机也能被内网访问（ping 通），它自己也必须安装 Tailscale 客户端。

在云主机安装 Tailscale：同 Linux 客户端安装步骤。

注册自己：

Bash

# 注意 login-server 可以写回环地址
tailscale up --login-server http://127.0.0.1:8080 --authkey <新生成的Key>
6. 网络管理与测试
回到 Headscale 服务端进行确认。

6.1 查看节点状态
Bash

headscale nodes list
你会看到类似以下的列表：

Plaintext

ID | Hostname        | IP addresses | Connected
1  | raspberrypi     | 100.64.0.1   | online
2  | mac-mini        | 100.64.0.2   | online
3  | server-node     | 100.64.0.3   | online
6.2 节点重命名 (DNS 优化)
如果有节点的 Hostname 显示为 invalid-xxx，建议重命名以便记忆和通过主机名互访：

Bash

# 将 ID 为 2 的节点重命名为 macmini
headscale nodes rename -i 2 macmini
6.3 连通性测试
在任意一台设备上（例如 Mac mini）：

Bash

# Ping 树莓派的内网 IP
ping 100.64.0.1

# 甚至可以直接 Ping 主机名 (MagicDNS)
ping raspberrypi
7. 踩坑总结
Headscale 参数报错：invalid argument ... parsing "username"。

原因：新版 Headscale 的 --user 参数强制要求输入 User ID (数字)，不再支持直接输用户名。必须先 list 获取 ID。

云主机无法 Ping 通内网。

原因：Headscale 服务端程序不等于 Tailscale 客户端。服务端所在的主机也需要运行 tailscale up 加入网络。

macOS 登录服务器参数。

注意：拼写是 --login-server，不是 --login-servr。

8. 结语
至此，通过一台云主机，成功将家庭网络的树莓派、公司网络的 Mac 和云端服务器连接在了一个大局域网内。后续可以在此基础上玩出更多花样，如：

Exit Node：让所有流量走云主机出口。

Subnet Router：让 Mac 可以直接访问树莓派所在家庭局域网的其他设备（如 192.168.1.x）。
