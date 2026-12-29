# rk3399_linux
项目介绍：RK3399 Linux BSP 与 Full Image 制作目标 开发环境：Ubuntu、交叉编译工具链、开发板型号 源码获取：Firefly SDK、U-Boot、Kernel、Buildroot 目录结构：工程各目录的用途 编译步骤：U-Boot、Kernel、RootFS 镜像制作：update.img 和 sdcard.img 烧录方法：SD 卡、eMMC 问题记录：Google Drive 下载配额、编译和启动问题 学习进度：10 周实验计划及完成状态 版本记录：Git Commit、SDK 版本、镜像 SHA256

## 在其他机器上同步 Firefly RK3399 SDK v2.5.1e

[Ubuntu 24.04 修复覆盖清单](local_manifests/90-rk3399-ubuntu24.xml)
只将 `u-boot` 和 `kernel` 改为从 `banboo8321` 的 fork 获取，并固定到已验证的修复提交。
两个源码目录不变，其余 SDK 项目仍使用 Firefly 原始清单中的来源和版本。
该文件是 local manifest，不是 `repo init -m` 的替代文件。

在空的 SDK 目录中，用支持本机 Python 版本的 `repo` 工具执行：

```bash
repo init -u https://github.com/Firefly-rk-linux/manifests.git -b master \
  -m rk3399/rk3399_linux_release_20241224_v2.5.1e.xml
git clone https://github.com/banboo8321/rk3399_linux.git ../rk3399_linux-manifest
mkdir -p .repo/local_manifests
cp ../rk3399_linux-manifest/local_manifests/90-rk3399-ubuntu24.xml \
  .repo/local_manifests/
repo sync
```

已有相同版本 SDK 的机器可跳过 `repo init`；请先提交或备份本地改动，
并确认没有其他 local manifest 同时覆盖这两个项目。只更新这两个项目可运行
`repo sync u-boot kernel`，不需要强制同步。

同步后可用 `git -C u-boot rev-parse HEAD` 和 `git -C kernel rev-parse HEAD`
与覆盖清单中的两个 `revision` 对照。`upstream` 指定获取对象所用的远端分支，
不会将固定提交改为跟随分支最新版本。
