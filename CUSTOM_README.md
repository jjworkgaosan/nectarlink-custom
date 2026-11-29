# NectarLink 定制版 · 持久/永久远控

> 基于 [`thtbee/nectarlink`](https://github.com/thtbee/nectarlink) 完整 fork 定制 —— 扫码配对一次，即可获得持久/永久的远控授权，支持手机、电脑多端互控。

这是一个跨平台的设备互联与远程控制工具。原项目实现了设备发现、扫码配对、屏幕镜像与远程输入；本定制版在此基础上，把「配对」和「远控授权」打通，新增**三档远控策略**，让配对一次后远控状态持久保持，同时保留随时撤销的开关。

## ✨ 核心特性

- **扫码配对，持久授权**：配对完成后自动开启远控，重连、重启后依然有效，无需每次请求。
- **三档策略可选**：`Off`（每次询问）/ `Persistent`（持久，可撤销）/ `Permanent`（永久，绕过逐设备开关）。
- **四方向互控**：手机控电脑、电脑控手机、手机控手机、电脑控电脑。
- **随时可撤销**：设置页一键撤销所有授权，也可单独关闭某台设备。
- **全平台覆盖**：Android / Windows / macOS / Linux 均有可安装包。

## 📦 下载安装

到本仓库 [Releases](https://github.com/jjworkgaosan/nectarlink-releases/releases) 页面下载对应平台的安装包：

| 平台 | 文件 | 说明 |
|------|------|------|
| Android | `Nectarlink-0.1.5-android.apk` | 双 ABI（arm64 / arm32），**debug 签名** |
| Windows | `Nectarlink-0.1.5-x64-setup.exe` | NSIS 安装向导，x64 |
| macOS | `Nectarlink-0.1.5-macos-arm64.dmg` | Apple Silicon（M1–M4） |
| Linux | 自包含目录 / deb | 见本地交付或自行构建 |

> **Android 注意**：APK 使用 debug key 签名，无法覆盖安装官方版。如已安装官方 NectarLink，请**先卸载**再安装。
>
> **macOS 注意**：DMG 未签名，首次打开需**右键 → 打开**（或「系统设置 → 隐私与安全性 → 仍要打开」）。

## 🚀 快速开始

1. 在两台设备上各安装本定制版（手机装 APK，电脑装对应安装包）。
2. 打开应用，用一台设备扫码配对另一台。
3. 配对成功后，远控自动授权（默认 `Persistent` 档）。
4. 需要调整时，到 **设置 → 设备 → 持久远控** 选择策略档位，或用 **Revoke all** 撤销。

> 手机作为**被控端**时（电脑控手机 / 手机控手机），仍需首次手动开启 Android **无障碍服务**或 **Elevated 授权** —— 这是 Android 系统强制要求，任何远控工具都无法绕过。开启一次后即持久生效。

## 🎛 三档远控策略

| 策略 | 行为 | 撤销 |
|------|------|------|
| `Off` | 关闭自动授权，恢复原项目「每次询问」语义 | — |
| `Persistent`（默认） | 配对时自动授权所有设备，开关持久保存 | 可随时单设备或全部撤销 |
| `Permanent` | 授权无条件生效，逐设备开关失效 | 需先降到其他档位才能撤销 |

策略存储于本地 SQLite 的 `meta` 表（key `auto_grant_remote_control`），旧版布尔值自动兼容映射。三档判定统一走同一函数，覆盖主注入路径与镜像输入路径，确保 `Permanent` 在**所有四个方向**都生效。

## 🔧 工作原理

原项目中配对关系本身是持久的（存 SQLite，设备自动重连），但远控是独立的 per-device 开关，默认关闭，每次需手动允许。

本定制在 `complete_pairing()` 阶段按当前策略自动打开 `remote_input` 开关并持久化；同时抽出统一的 `control_granted_by(policy, toggle)` 判定，让主输入路径（`remote.rs`）和镜像/反向镜像路径（`mirror.rs`，即电脑控手机的触屏注入）共用，保证三档策略在所有方向行为一致。

代码改动集中在 Rust core，通过 FFI 作用于桌面端与手机端；桌面 UI 新增三档选择与撤销按钮。

## 🏗 构建方式

四个平台的安装包均由 GitHub Actions 真机编译：

- **源码仓库**：`https://github.com/jjworkgaosan/nectarlink-custom`（main 分支）
- **成品仓库**：`https://github.com/jjworkgaosan/nectarlink-releases`（本仓库）
- Android workflow：源码仓库 `.github/workflows/build-android.yml`
- Windows/macOS workflow：源码仓库 `.github/workflows/build-cross.yml`

本地一键构建脚本见源码仓库 `跨平台构建/` 目录（Windows PowerShell / macOS shell），不依赖 GitHub 也能出包。

## ⚠️ 已知限制

1. **手机被控需一次性系统授权**：Android 无障碍服务 / Elevated 是系统强制，首次需手动开启，之后天然持久。
2. **Android APK 为 debug 签名**：需先卸载官方版才能安装；无法覆盖升级。
3. **macOS DMG 未签名**：首次右键打开绕过 Gatekeeper。
4. **自动授权即信任**：配对成功即允许对方控制，请只与信任的设备配对。

## ✅ 验证状态

- `cargo test -p nectarlink-core`：130 单元 + 136 集成 + doc 测试，全部通过
- `cargo check -p nectarlink-ffi`：通过
- 桌面端 release 编译通过；Linux 包纯净环境启动通过、`ldd` 0 缺失库
- 三平台安装包校验通过（APK 含 FFI 库、EXE 为 NSIS PE32、DMG 格式有效）
- 完整改动补丁在干净 HEAD 上 `git apply --check` 通过

## 📄 许可与致谢

本项目基于 [`thtbee/nectarlink`](https://github.com/thtbee/nectarlink)（GPL-3.0）fork 定制，版权归原作者及贡献者所有。定制部分遵循原项目许可。
