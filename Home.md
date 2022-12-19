默认 ip: 首次安装启动会使用 DHCP 获取 ip，请自行根据网络环境获取。
默认用户 root, 没有密码（n1 以及 s905x3 设备的固件密码是: password）

PS：使用 Release v22.09.22 之前的固件安装的系统，在使用 img.gz 包更新系统之前，请到 ttyd 中运行以下命令，以锁死网络配置：

```
uci set network.lan._set_done='1'
uci commit network
uci set dhcp._set_done='1'
uci commit dhcp
```

### 本 repo build 的 openwrt 固件版本区别如下:

| SourceCode | x86_64 | aarch64 | x86_64-samba4 |
| -: | :- | :- | :- |
| https://github.com/Lienol/openwrt | @master | @master | @21.02 |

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
| openwrt-x86-64-generic-squashfs-combined-efi.img.gz | x64 img 固件，可用于系统安装、升级 |
| openwrt-x86-64-generic-squashfs-combined-efi_samba4.img.gz | x64 img 固件(包含 samba4)，可用于系统安装、升级 |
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

