# 第三方组件与许可证说明

本项目是面向 KickPi K1（RK3568）的 Debian 12 + Xfce 社区移植项目，包含原创代码、配置、文档，以及 Debian 软件包、Rockchip SDK 组件和固件等第三方内容。

本文件说明本项目原创部分与第三方组件的许可证边界。仓库根目录的 MIT `LICENSE` 仅覆盖本项目作者原创的代码和文档，不覆盖镜像内的第三方组件。

> 本说明用于说明许可证归属，不构成法律意见。具体许可证条款以各组件源码、软件包内 `copyright` / `COPYING` / `LICENSE` 文件为准。

## 1. 本项目原创部分

以下内容由 `Qingmei5847 (inkysky)` 编写，除非文件内另有声明，采用 MIT License：

- `xfce-toolbox`：Python/GTK 工具箱代码、构建脚本和文档；
- `blueman-send-safe`：蓝牙安全发送包装器及安装/卸载脚本；
- 项目自己的构建辅助脚本、配置文件和说明文档；
- 仓库中明确标注为原创的其他文件。

`blueman-send-safe` 是独立包装器，通过 `subprocess` 调用系统的 `/usr/bin/blueman-sendto`，不复制或修改 Blueman 主体代码。该包装器采用 MIT License；Blueman 本身仍按其原始 GPL 许可证发布。

## 2. 镜像中的主要第三方组件

| 组件 | 版本/基线 | 许可证 | 说明 |
|---|---|---|---|
| Linux kernel | 5.10.160，基于 KickPi/Rockchip RK3568 SDK | `GPL-2.0-only` | 内核主体为 GPL-2.0；部分用户态 UAPI 头文件带 Linux syscall note；以源码内声明为准 |
| U-Boot | 2017.09，基于 Rockchip/KickPi SDK | `GPL-2.0-or-later` | 可能包含 BSD 等宽松许可证文件，以源码内声明为准 |
| Buildroot | Rockchip/KickPi vendor tree | `GPL-2.0-or-later` | 用于构建 recovery 等组件；具体以 Buildroot 的 `COPYING` 和软件包版权文件为准 |
| Recovery | Rockchip recovery + Buildroot + 本项目修改 | `GPL-2.0-or-later` | 修改部分继续按 GPL 兼容方式提供源码 |
| Debian 12 rootfs | Debian 12.15 arm64 | 多种许可证 | 包含 GPL、LGPL、MIT、Apache-2.0、BSD、OFL 等；以各软件包 `/usr/share/doc/<pkg>/copyright` 为准 |
| Xfce | 4.18 | GPL/LGPL，按软件包区分 | 应用通常为 GPL-2.0-or-later，基础库多为 LGPL-2.1-or-later；以 Debian 软件包版权文件为准 |
| Blueman | 2.3.5-2+b1 | `GPL-3.0-or-later` | 蓝牙管理器；本项目提供独立包装器，不改变 Blueman 本身许可证 |
| BlueZ / bluez-obexd | Debian 12 软件包 | GPL/LGPL，按软件包区分 | 蓝牙协议栈 |
| GTK+ 3 | 3.24.38 | `LGPL-2.1-or-later` | Xfce 工具箱使用的 GUI 库 |
| GLib / PyGObject | Debian 12 软件包 | `LGPL-2.1-or-later` | 以 Debian 软件包版权文件为准 |
| Mesa | Debian 12 软件包 | MIT 及其他宽松许可证 | 部分组件可能带有其他许可证，以 Debian 版权文件为准 |
| Xorg / xserver-xorg | Debian 12 软件包 | 多种许可证 | 包含 MIT、GPL 等，按软件包区分 |
| Linux firmware | Debian 12 软件包 | 多种固件许可证 | 部分固件可能有再分发限制，需逐项确认 |
| 字体、图标、主题 | Debian 12 软件包/项目素材 | OFL、GPL、CC 等 | 以对应软件包版权文件为准 |

## 3. Rockchip 预编译组件与固件

镜像或 SDK 中可能包含 Rockchip 提供的预编译库、固件和工具，例如：

- `libmali` / Mali Bifrost G52 DDK；
- `camera_engine_rkaiq`；
- `rkwifibt` 固件与相关工具；
- `gstreamer1.0-rockchip`、`librga`、`librockchip-mpp1` 等多媒体组件；
- Rockchip 烧录、调试或 recovery 相关二进制。

这些组件通常不采用 GPL/MIT 等开源许可证，而可能使用 Rockchip 或芯片厂商的专有许可。它们不在本项目 MIT `LICENSE` 的覆盖范围内。

包含这些二进制的镜像在再次分发时，分发者应自行确认：

1. 原始 SDK 或厂商许可是否允许再分发；
2. 是否允许随镜像一起提供；
3. 是否需要额外的版权声明或限制说明。

如果无法确认再分发权限，应移除对应组件，或先联系厂商取得授权。

## 4. 对应源码

- Linux kernel、U-Boot、Buildroot/Recovery 的对应源码：Release 页面中的 `source-sdk.tar.zst`；
- 项目原创代码：本仓库；
- Debian 软件包源码：<https://deb.debian.org/debian/>，历史版本见 <https://snapshot.debian.org/>；
- 项目相对 SDK 基线的补丁：仓库中的 `patches/`。

源码包的 SHA-256 和构建说明见 `SOURCE.md`。

## 5. 许可证文本

常见许可证全文可参考：

- GPL-2.0：`/usr/share/common-licenses/GPL-2`
- GPL-3.0：`/usr/share/common-licenses/GPL-3`
- LGPL-2.1：`/usr/share/common-licenses/LGPL-2.1`
- Debian 软件包版权：`/usr/share/doc/<package>/copyright`
- Linux kernel：源码树中的 `COPYING`
- U-Boot：源码树中的 `Licenses/`、`README`
- Buildroot：源码树中的 `COPYING`
- Blueman：上游 `COPYING` 或 Debian 版权文件
- Xfce：各组件源码树中的 `COPYING`

## 6. 分发责任

下载并再次分发本镜像时，分发者同样需要遵守镜像内各第三方组件的许可证，包括：

- 保留版权声明和许可证文本；
- 为 GPL 组件提供对应源码或有效的源码获取方式；
- 不把 GPL 组件重新授权为 MIT；
- 确认 Rockchip 预编译组件和固件允许再分发。

本项目仓库中的 MIT `LICENSE` 不应被理解为对整个 Debian 镜像、内核、U-Boot、recovery、Xfce、Blueman 或 Rockchip 二进制文件的统一授权。

## 7. 相关文件

- `LICENSE`：本项目原创部分的 MIT 许可证；
- `SOURCE.md`：源码版本、构建说明和源码获取方式；
- `patches/`：相对 SDK 基线的修改补丁；
- 项目仓库：<https://github.com/Qingmei5847/KickPi-K1-RK3568-Debian12-Project>
- 最新版本：Beta 0.9 Release：<https://github.com/Qingmei5847/KickPi-K1-RK3568-Debian12-Project/releases/tag/v0.9b>
