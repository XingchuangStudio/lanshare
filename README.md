# LANShare 局域网快传

零流量、跨设备极速互传的局域网快传工具。无需移动数据、无需登录账号，同一 Wi-Fi 下即可在手机与电脑之间高速传输文件。

## 功能特性

- **零流量传输**：所有数据走局域网，不消耗移动数据
- **跨设备互传**：Android / Windows / Linux 三端互通
- **自动发现**：基于局域网广播，自动识别同网段设备
- **多文件并发**：支持批量选择、断点续传
- **连接保活**：应用层心跳 + 断线自动重连，后台保持连接
- **消息提醒**：后台或其他页面收到文字/文件时弹出通知

## 下载安装

- **Android APK**：[点此下载](https://github.com/XingchuangStudio/lanshare/releases/download/v1.1.5/LANShare-v1.1.5-android.apk)（v1.1.5，约 4.37 MB）
- **Windows 版**：[点此下载](https://github.com/XingchuangStudio/lanshare/releases/download/v1.1.5/LANShare-v1.1.5-windows.exe)（v1.1.5，约 43.29 MB）
- **Linux x64 版**：[点此下载](https://github.com/XingchuangStudio/lanshare/releases/download/v1.1.5/LANShare-v1.1.5-linux-x64.tar.gz)（v1.1.5，约 36.36 MB，带桌面快捷方式）
- 或在本仓库 Releases 中获取历史版本

> 安装时如提示"未知来源"，请在系统设置中允许浏览器安装应用。

## 源码

源码打包在 `lanshare-src.zip` 中，包含 Windows / Android / iOS 三端工程：

- Windows / Linux：C#（.NET 8 / Avalonia）源码，目录 `Windows/`
- Android：Kotlin 源码，目录 `Android/`
- iOS：SwiftUI 源码，目录 `iOS/`

## 本地构建

- **Android**：需要 JDK 11 与 Android SDK 33，在 `Android/` 目录执行 `./gradlew assembleRelease`，产物在 `app/build/outputs/apk/release/`
- **Windows / Linux**：需要 .NET 8 SDK，在 `Windows/` 目录使用 `dotnet publish` 发布对应 RID 的单文件
- **iOS**：使用 Xcode 打开 `iOS/LANShare.xcodeproj` 构建

## 技术栈

- Android：Kotlin + 标准 Android SDK，基于 UDP 广播设备发现、自建 TCP 协议传输
- Windows / Linux：C# / .NET 8 / Avalonia 桌面框架
- iOS：SwiftUI
- 前台服务 / 心跳保活维持长连接

## 许可

本仓库源码仅供学习交流使用。APK 仅供个人安装使用，未经许可不得用于商业用途。
