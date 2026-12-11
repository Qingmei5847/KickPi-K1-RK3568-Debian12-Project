KickPi K1 RK3568 Debian 12 — SDK 修改补丁
版本：Beta 0.9 / 2026-12-11

适用基线
========

KickPi / Rockchip SDK
  tag:    rk356x-linux-2026060111
  commit: 44bfe6dd4551cb019689f18c933f9704c4ff325f

说明
====

本目录只包含发布相关的修改，不包含完整 SDK、编译产物、
rootfs12.raw 或 update.img。

文件
====

sdk-tracked-changes.patch
  已跟踪文件的 git diff，包含内核、U-Boot、recovery、
  buildroot、debian、device 等修改。

untracked-files.tar.zst
  新增但未被 git 跟踪、且与发布相关的文件：
    - buildroot 的两个补丁
    - Debian overlay 下的 lightdm、adbd、psplash、壁纸等
  解压后覆盖到 SDK 根目录。

untracked-files.txt
  untracked-files.tar.zst 的文件清单。

status.txt
  生成补丁时的 git status 快照，用于核对。

已排除的备份文件
================

生成时排除了：
  - *.bak
  - *.bak-*
  - *_bak_orig
  - brmake.bak-*

这些是开发过程中的历史备份，不属于发布内容。

应用方式
========

注意：source-sdk.tar.zst 里已经是修改后的源码树，
不要再对已经修改过的源码树重复应用补丁。

补丁用于“干净的相同基线 SDK”：

  git apply --binary patches/sdk-tracked-changes.patch

然后解压新增文件：

  tar -I zstd -xf patches/untracked-files.tar.zst -C .

检查：

  git status --short

如果补丁不能直接应用，请先确认 SDK 基线 commit 是否一致。
不要在不匹配的 SDK 上强行应用。

构建
====

只修改 rootfs 时：

  ./build.sh updateimg

如果修改了内核、DTS、U-Boot 或模块，需要按项目完整构建流程处理。

许可
====

本目录中的补丁用于修改第三方 GPL 组件，补丁本身按对应组件的
原始许可证处理，不应被单独声明为 MIT。

项目原创脚本和工具仍按仓库根目录的 LICENSE 处理。
