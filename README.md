# HyperGameTools

小米 HyperOS 游戏工具箱美化与竞技仪表 LSPosed 模块。

本仓库仅用于公开发布成品安装包（APK）与版本更新日志，不包含源码。

## 功能亮点

- **竞技仪表模式（GameMonitor）**
  - 六区座舱布局：状态栏、实时帧率曲线、性能参数网格、均衡/性能滑动胶囊、全量原厂工具区、底部四快捷栏，支持横竖屏独立布局与按游戏包名覆盖。
  - 6 套竞技座舱配色方案，支持叠加静态图、GIF、动态 WebP 或短视频自定义背景。
  - 多维度实时监控：支持真实呈现帧率、采样均值、`1% Low`、`0.1% Low`、CPU 使用率与核心簇主频、GPU、内存、电池温度与电池端充放电功率。
  - 性能录制与历史分析：支持后台连续录制、事件打点、触摸穿透悬浮性能窗（HUD）、历史曲线回放、双会话对比及 ZIP 报告导出。
- **大肥鱼主题（Whale）**
  - 双模式视觉（「白饭模式」浅色与「深度思考」暗色）与交互反馈，覆盖全部二级及三级工具箱页面。
- **MIUIX 风格管理端与背景定制**
  - 原生 MIUIX 界面与流畅过渡动效，首页直达「竞技仪表设置」「大肥鱼主题设置」「原厂功能」与「快速重启安全服务」。
  - 实比例实时预览画廊，支持主面板、应用侧栏、二级页面、更多工具与性能卡片图标独立定制，支持 GIF / 动态 WebP / 短视频动态背景。
- **原厂工具全量适配**
  - 覆盖安全服务全量网格原厂工具与快捷入口，支持开关态高亮与原厂二/三级界面统一主题适配。
  - 支持 `com.xiaomi.migameservice`（1.5.1 / 3.0.0 系列）自动检测，仅在当前游戏受支持时显示 AI 助手入口，避免空白页面。

## 使用教程

### 1. 环境要求
- 小米 / REDMI 设备，运行 HyperOS（Android 12+ / minSdk 31）。
- 已安装并启用 **LSPosed** 框架。

### 2. 安装与激活
1. 前往本仓库的 [Releases](https://github.com/wyn-unsalted/HyperGameTools-releases/releases) 页面下载最新成品包。
2. 安装 APK（推荐直接安装已签名的 `*-debug.apk`；`*-release-unsigned.apk` 需自行签名后安装）。
3. 打开 **LSPosed 管理器 → 模块 → HyperGameTools**，启用模块并在作用域中勾选 **安全服务（`com.miui.securitycenter`）**。
4. 打开 **HyperGameTools**，点击首页右上角 **重启安全服务** 按钮（需 Root 权限），或手动重启安全服务 / 重启手机。
5. 进入任意游戏，从屏幕边缘呼出游戏工具箱即可使用。

## 下载指引

- **最新发布页**：https://github.com/wyn-unsalted/HyperGameTools-releases/releases/latest
- **成品说明**：
  - `HyperGameTools-1.1-build93-debug.apk`：已使用测试证书签名，下载后可直接安装或同签名覆盖升级。
  - `HyperGameTools-1.1-build93-release-unsigned.apk`：未签名 Release 包，适合需要自行签名的用户。
  - `SHA256SUMS.txt`：各成品文件的 SHA-256 校验值，建议安装前核对完整性。
