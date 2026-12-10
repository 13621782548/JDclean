路由器管理工具
适用于 OpenWrt 系路由器（arm_cortex-a53 / musl libc），一键禁用 PCDN/积分服务、关闭自动升级、DNS 封锁、安装开机兜底防复活机制、安装 Dropbear SSH。所有修改均有备份，可完整恢复。

功能特性
推荐清理：一键禁用 PCDN/积分服务、关闭自动升级、DNS 封锁、清理 crontab、安装 Boot Guard 防复活
自定义工具：PCDN / DNS / 升级 / Boot Guard 单项操作
SSH 管理：安装 / 卸载 / 重启 Dropbear SSH
极限模式：禁用全部原厂后台服务
完整备份/恢复：所有删除和修改的文件均备份，可一键恢复
前置条件
路由器已开启 Telnet 或 SSH，可登录获取 root 权限
路由器架构为 arm_cortex-a53，系统为 musl libc（多数原厂 OpenWrt 固件满足）
路由器可访问互联网（用于下载 Dropbear 安装包）
安装
1. 登录路由器
telnet 192.168.1.1
# 或
ssh root@192.168.1.1
（默认 IP 以你的路由器实际地址为准，登录后即为 root）

2. 下载并固化脚本
curl -L -o /usr/bin/jd '<脚本URL>'
chmod +x /usr/bin/jd
脚本安装在 /usr/bin/jd，属于 overlay 分区，重启不会丢失。

3. 运行
直接输入：

jd
即可进入交互菜单。
