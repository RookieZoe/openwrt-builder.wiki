默认 ip: 192.168.1.1
默认用户 root, 没有密码（n1 以及 s905x3 设备的固件密码是: password）

### 本 repo build 的 openwrt 固件版本区别如下:

luci-apps：

| app | x86_64 | aarch64 | x86_64-samba4 |
| -: | :- | :- | :- |
| luci-app-adguardhome | ✅ | ✅ | ✅ |
| luci-app-amlogic | - | ✅ | - |
| luci-app-arpbind | ✅ | ✅ | ✅ |
| luci-app-diskman | - | - | ✅ |
| luci-app-fileassistant | ✅ | ✅ | ✅ |
| luci-app-firewall | ✅ | ✅ | ✅ |
| luci-app-hd-idle | - | - | ✅ |
| luci-app-netdata | ✅ | ✅ | ✅ |
| luci-app-opkg | ✅ | ✅ | ✅ |
| luci-app-passwall | ✅ | ✅ | ✅ |
| luci-app-ramfree | ✅ | ✅ | ✅ |
| luci-app-samba4 | - | - | ✅ |
| luci-app-smartdns | ✅ | ✅ | ✅ |
| luci-app-ttyd | ✅ | ✅ | ✅ |
| luci-app-turboacc | ✅ | ✅ | ✅ |
| luci-app-vlmcsd | ✅ | ✅ | ✅ |
| luci-app-zerotier | ✅ | ✅ | ✅ |

其他软件包：

| package | x86_64 | aarch64 | x86_64-samba4 |
| -: | :- | :- | :- |
| bash | ✅ | ✅ | ✅ |
| bird2 | ✅ | ✅ | ✅ |
| bird2c | ✅ | ✅ | ✅ |
| iperf3 | ✅ | ✅ | ✅ |
| keepalived | ✅ | ✅ | ✅ |
| shadow-all | - | - | ✅ |
| ssh | ✅ | ✅ | ✅ |
| sshd | ✅ | ✅ | ✅ |
| tar | ✅ | ✅ | ✅ |
| vim | ✅ | ✅ | ✅ |

### Release 附件说明:

| 附件 | 说明 |
| -: | :- |
| openwrt-armvirt-64-default-rootfs.tar.gz | aarch64 rootfs |
| openwrt-armvirt-64-default_packages.tar.gz | aarch64 ipk packages |
| openwrt-x86-64-generic-squashfs-combined.img.gz | x64 img 固件，可用于系统安装、升级 |
| openwrt-x86-64-generic-squashfs-combined_samba4.img.gz | x64 img 固件(包含 samba4)，可用于系统安装、升级 |
| openwrt-x86-64-generic_packages.tar.gz | x64 ipk packages |
| openwrt-x86-64-generic_packages_samba4.tar.gz | x64 ipk packages (包含 samba4) |
| openwrt_s905d_n1_v*_k*-flippy-*.img.gz | n1 img 固件 |
| openwrt_s905x3_multi_v*_k*-flippy-*.img.gz | s905x3 设备 img 固件 |

### 关于 x86_64 下的 vmdk 文件

不再提供 vmdk 文件，可以自行下载 img 固件然后用工具转

```bash
# Linux / MacOS
qemu-img convert -f raw openwrt-x86-64-generic-squashfs-combined.img -O vmdk openwrt-x86-64-generic-squashfs-combined.vmdk

# On ESXi
vmkfstools -i openwrt-x86-64-generic-squashfs-combined.vmdk -d thin openwrt-x86-64.vmdk
```

