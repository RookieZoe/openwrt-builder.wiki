默认 ip: 192.168.1.1
默认用户 root, 没有密码

* [固件区别](https://github.com/RookieZoe/openwrt-builder/wiki/%E7%89%88%E6%9C%AC%E5%8C%BA%E5%88%AB)

### Actions 附件说明:

```.
├── all-aarch64-targets # [arm64] 除了 rootfs.tar.gz 以外的所有目标产物
│   ├── config.buildinfo
│   ├── feeds.buildinfo
│   ├── openwrt-armvirt-64-Image
│   ├── openwrt-armvirt-64-Image-initramfs
│   ├── openwrt-armvirt-64-default.manifest
│   ├── openwrt-armvirt-64-root.ext4.gz
│   ├── sha256sums
│   └── version.buildinfo
├── all-x86_64-samba-targets # [amd64-samba] 除了 img.gz 以外的所有目标产物
│   ├── config.buildinfo
│   ├── feeds.buildinfo
│   ├── openwrt-x86-64-combined-squashfs.vmdk # esxi 磁盘文件，用于启动虚拟机，下同
│   ├── openwrt-x86-64-generic.manifest
│   ├── openwrt-x86-64-rootfs-squashfs.img.gz
│   ├── openwrt-x86-64-vmlinuz
│   ├── sha256sums
│   └── version.buildinfo
├── all-x86_64-targets # [amd64] 除了 img.gz 和 rootfs.tar.gz 以外的所有目标产物
│   ├── config.buildinfo
│   ├── feeds.buildinfo
│   ├── openwrt-x86-64-combined-squashfs.vmdk
│   ├── openwrt-x86-64-generic.manifest
│   ├── openwrt-x86-64-rootfs-squashfs.img.gz
│   ├── openwrt-x86-64-vmlinuz
│   ├── sha256sums
│   └── version.buildinfo
├── openwrt-19.07-amd64-rootfs.tar.gz # rootfs 文件打包，用于 build docker 镜像（amd64）
├── openwrt-19.07-arm64-rootfs.tar.gz # rootfs 文件打包，用于 build docker 镜像（arm64）
├── openwrt-19.07-x86_64-samba.img.gz # img 固件，可用于系统安装、升级（系统 --> 备份/升级 --> 刷写固件）（x86）
└── openwrt-19.07-x86_64.img.gz # img 固件，可用于系统安装、升级（系统 --> 备份/升级 --> 刷写固件）（x86）
```
