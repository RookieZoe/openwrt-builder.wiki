默认 ip: 192.168.1.1
默认用户 root, 没有密码（n1 的固件密码需要接显示器使用 passwd 重置）

### 本 repo build 的 openwrt 固件版本区别如下:

| app | x86_64-samba4 | x86_64 | aarch64 |
| -: | :-: | :-: | :-: |
| luci-app-adguardhome | y | y | y |
| luci-app-amlogic | n | n | y |
| luci-app-arpbind | y | y | y |
| luci-app-diskman | y | n | n |
| luci-app-fileassistant | y | y | y |
| luci-app-firewall | y | y | y |
| luci-app-hd-idle | y | n | n |
| luci-app-netdata | y | y | y |
| luci-app-opkg | y | y | y |
| luci-app-passwall | y | y | y |
| luci-app-ramfree | y | y | y |
| luci-app-samba4 | y | n | n |
| luci-app-smartdns | y | y | y |
| luci-app-ttyd | y | y | y |
| luci-app-turboacc | y | y | y |
| luci-app-vlmcsd | y | y | y |
| luci-app-zerotier | y | y | y |

另外所有固件都包含了：

> * bash
> * bird2 bird2c
> * iperf3
> * keepalived
> * ssh sshd
> * tar
> * vim

### Release 附件说明:

```
openwrt-armvirt-64-default-rootfs.tar.gz # aarch64 rootfs 包
openwrt-x86-64-generic-squashfs-combined.img.gz # img 固件，可用于系统安装、升级（系统 --> 备份/升级 --> 刷写固件）（x86）
openwrt-x86-64-generic-squashfs-combined_samba4.img.gz # 同上
openwrt_s905d_n1_v*_k*-flippy**.img.gz # n1 img 固件
```

### 关于 x86_64 下的 vmdk 文件

不再提供 vmdk 文件，可以自行下载 img 固件然后用工具转
