# Agent 网络助手（AgentRegionBar）

[English](README.en.md) | 简体中文

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

一个 macOS 菜单栏 / Windows 托盘小工具：定期检测本机当前的出口 IP 所在国家/地区、网络路径和目标服务可达性，把状态直接显示在菜单栏或系统托盘，省去每次手动打开检测网页的麻烦。

## 功能

- 状态栏显示色点 + 国家代码：绿（正常）、红（出口国家命中受限名单）、灰（连不上）、橙（被拒绝或限流）、黄（未取得国家代码）
- 菜单显示：
  - 当前探测目标（默认使用通用 Cloudflare 端点，支持在菜单中切换常见 AI Agent 服务）
  - 出口 IP、Cloudflare 节点、WARP 状态
  - 主/辅目标端点的响应延迟
  - 网络路径：去往目标的实际出接口（TUN 代理 / 系统代理 / 直连）
  - UDP 出口是否与 TCP 一致（需在菜单里开启"UDP 出口探测"，默认关闭）
  - 出口为 IPv6 时的提示
  - 失败原因分类：网络不通、被拒绝（HTTP 状态码）、响应格式异常
- 出口 IP 变化历史（仅保存在本机）
- 登录时自动启动（可开关）
- 状态变化时发送系统通知
- 可选：第三方 IP 风险评分（默认关闭；开启后会把出口 IP 发送给该第三方服务）
- 可选：UDP 出口探测（默认关闭；开启后应用会绑定一个 UDP 套接字，macOS 防火墙可能询问是否允许接收网络连接。应用不监听任何端口，选择允许即可）

## 不做的事

- 不提供代理，不切换节点，不修改任何网络配置
- 不绕过、不规避、不修改任何服务的访问限制
- 只读取并显示本机当前的网络状态

## 合规与免责

- 本项目为独立开源工具，与任何 AI / Agent 服务提供商均无关联，未获其认可、授权或赞助。
- 使用者需自行确保使用行为符合所访问服务的服务条款，以及所在地区的法律法规。
- 工具内的"受限名单"是第三方整理的启发式列表，并非任何 Agent 服务的官方支持地区口径；实际支持范围请以对应服务商官方说明为准。
- 工具默认请求以下公开端点，其可用性与使用条款由各自服务方决定：
  - `https://www.cloudflare.com/cdn-cgi/trace`、`https://1.1.1.1/cdn-cgi/trace`：Cloudflare 边缘的匿名诊断端点，请求不携带登录凭据（在菜单切换其他 Agent 探测目标时，会改为请求对应目标的公开端点）
  - `https://ip.net.coffee/api/iprisk/{ip}`：仅在手动开启"第三方 IP 风险评分"时才会请求

## 环境要求

macOS 版：

- macOS 13 及以上
- Xcode 或 Xcode Command Line Tools（提供 Swift 5.9 及以上）

Windows 版：

- Windows 10 及以上
- .NET 8 SDK

## 构建

```bash
./build.sh
```

产物在 `build/mac/<架构>/AgentRegionBar.app`（例如 `build/mac/arm64/`）。应用图标由 `tools/make-icon.swift` 绘制后合成 `.icns`。

默认按本机架构构建；要交叉编译指定架构：`./build.sh x86_64`（Intel）或 `./build.sh arm64`。

## 使用

```bash
open build/AgentRegionBar.app   # 菜单栏常驻，不在 Dock 显示
```

命令行模式：

| 命令 | 作用 |
| --- | --- |
| `--once` | 检测一次并输出 JSON |
| `--once --target <目标>` | 指定探测目标（默认 `general`） |
| `--once --risk` | 同上，并附带第三方 IP 风险评分 |
| `--once --udp` | 同上，并强制开启 UDP 出口探测 |
| `--notify-status` | 查看系统通知授权状态（需从 .app 包内运行） |
| `--selftest` | 用构造的快照输出各判定分支的菜单文本 |
| `--preview <路径>` | 检测一次，输出菜单文本并渲染状态栏外观 PNG |
| `--autostart on/off/status` | 开启、关闭或查看登录时自动启动 |

自动启动使用 macOS 13+ 原生 `SMAppService.mainApp` 注册到「系统设置 → 通用 → 登录项与扩展」，并会自动清理旧版残留的 `~/Library/LaunchAgents/local.agentregionbar.plist`。

## Windows 版

源码在 `windows/AgentRegionBar/`（C# / .NET 8 / WinForms），与 macOS 版共用同一套判定逻辑，但界面各自实现。

构建单文件 exe（自带运行时，目标机器无需安装 .NET）：

```bash
dotnet publish windows/AgentRegionBar/AgentRegionBar.csproj \
  -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o out
```

产物是 `out/AgentRegionBar.exe`，解压即用，不需要安装程序。仓库里的 `.github/workflows/windows.yml` 会在 windows-latest 上构建并跑冒烟测试（`--once`、`--selftest`、`--render-icon`）。下载下来的产物可以放在 `build/windows/x64/`，与 macOS 的 `build/mac/<架构>/` 对应。

与 macOS 版的差异：

- 状态显示在系统托盘：托盘图标是色点，尺寸足够时叠加国家代码；国家代码和出口 IP 同时写在鼠标悬停提示里。
- 通知用托盘气泡（`ShowBalloonTip`），不需要单独的系统授权。
- 自动启动写在 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`，关闭会删除该键值。
- 设置与出口 IP 历史存在 `%LOCALAPPDATA%\AgentRegionBar`。
- 命令行模式与 macOS 版一致（含 `--udp`），另加 `--render-icon <路径>` 用于离线渲染托盘图标。

## 目录结构

```
Package.swift                 Swift 包定义
build.sh                      构建：编译 → 绘制图标 → 合成 .icns → 组装 .app
Resources/Info.plist          应用配置
tools/make-icon.swift         应用图标绘制
Sources/AgentRegionBar/
  main.swift                  入口：命令行模式与菜单栏启动
  AppDelegate.swift           状态栏项、菜单、定时器、通知、设置
  Checker.swift               网络探测与失败分类
  NetworkProbe.swift          实际出接口判定、系统代理读取、UDP(STUN) 探测
  MenuModel.swift             菜单内容（纯数据，可离线自检）
  Model.swift                 数据模型、判定等级、受限名单
  AutoStart.swift             登录时自动启动
  IPHistory.swift             出口 IP 变化历史
  StatusAppearance.swift      状态栏色点与短文字
  Preview.swift               状态栏外观离线渲染
windows/AgentRegionBar/       Windows 版（C# / .NET 8 / WinForms）
  Program.cs                  入口：命令行模式与托盘启动
  TrayApp.cs                  托盘图标、右键菜单、定时器、气泡通知
  Checker.cs                  网络探测与失败分类
  NetworkProbe.cs             实际出接口判定、系统代理读取、UDP(STUN) 探测
  MenuModel.cs                菜单内容（纯数据，可离线自检）
  Models.cs                   数据模型、判定等级、受限名单
  AutoStart.cs                登录时自动启动（注册表 Run 键）
  IPHistory.cs                出口 IP 变化历史
  StatusIcon.cs               托盘图标绘制
  Settings.cs                 本机设置
  SelfTest.cs / Cli.cs        自检与命令行模式
.github/workflows/windows.yml  Windows 构建与冒烟测试
.github/workflows/release.yml  双平台构建并发布至公开 Release 仓库
```

## 已知限制

- 判定名单是启发式的，可能与服务的实际策略不一致
- 不做 DNS 泄漏检测：原生应用无法从进程内观测系统的 DNS 解析路径
