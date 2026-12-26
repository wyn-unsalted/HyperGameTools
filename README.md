# HyperGameTools Releases

HyperGameTools（小米 HyperOS 游戏工具箱美化与竞技仪表 LSPosed 模块）成品发布仓库。

> 本仓库仅用于发布安装包（APK）与版本更新说明，请前往 [Releases](https://github.com/wyn-unsalted/HyperGameTools-releases/releases) 页面下载最新版本。

## 核心特性

- **竞技仪表模式（GameMonitor）**：实时 FPS / 采样均值 / 1% Low 曲线、CPU / GPU / 内存 / 电池温度与放电功率监控、帧率录制与历史性能回放、桌面悬浮监控条、全量工具网格与自定义外观。
- **大肥鱼主题（Whale V9.1）**：专属双模式视觉、交互对话反馈与二级/三级界面统一样式适配。
- **MIUIX 原生风格设置页**：支持自由背景定制（静态图片 / GIF / 视频）、性能卡片图标自定义、原厂工具独立开关与首页快速重启安全服务。
- **广泛兼容**：适配 HyperOS 1 / 2 / 3 / 4 多版本安全服务（SecurityCenter），支持原厂工具完整展示及 `com.xiaomi.migameservice`（1.5.1 / 3.0.0）自动适配。

## 安装与使用

1. 前往 [Releases](https://github.com/wyn-unsalted/HyperGameTools-releases/releases/latest) 下载对应版本的 `*-debug.apk`（已签名，可直接安装；`*-release-unsigned.apk` 需自行签名）。
2. 安装后在 **LSPosed** 中启用 **HyperGameTools**，作用域勾选 **安全服务（`com.miui.securitycenter`）**。
3. 打开 HyperGameTools，点击首页右上角 **重启安全服务** 按钮（或手动重启安全服务 / 设备），进入游戏侧滑呼出工具箱即可生效。

## 校验说明

每个 Release 均附带 `SHA256SUMS.txt`，可在安装前核对 APK 文件的 SHA-256 摘要。
