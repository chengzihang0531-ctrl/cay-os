# 🐱 Cay OS — 第一版 v1.0 / First Release

**mac 的优雅，Windows 11 的手感，Linux 的自由。**
**The elegance of macOS, the feel of Windows 11, the freedom of Linux.**

Cay OS 是基于 Debian 13 的桌面系统，带一整套自研桌面层。不是换个壁纸的发行版——开始菜单、Dock、分组卡片、桌面小组件、中键轮盘、设置中心、文件管理器、灵动胶囊，全部为 Cay 而写。

Cay OS is a Debian 13-based desktop system with a fully custom desktop layer. Not a re-skinned distro — start menu, Dock, grouping cards, desktop widgets, middle-button wheel, settings center, file manager and dynamic capsule, all built for Cay.

## ✨ 卖点 / Highlights

- 🍎 **mac 风 Dock** — 悬浮半透明、自动隐藏、贴底唤出，全屏和最大化不误触
- 🪟 **Win11 风开始菜单与设置** — 不透明、圆角、动画顺滑，Windows 用户零学习成本
- 🗂️ **桌面分组卡片** — 应用按组收纳，折叠不藏应用，拖拽吸附不重叠
- 🎡 **GTA 式中键轮盘** — 按住中键滑动选应用，松手打开，快到上瘾
- 🧩 **桌面小组件** — 天气、预报、日历、网速、番茄钟，自由开关
- 🇨🇳 **中文开箱即用** — Fcitx5 拼音 + Noto CJK，默认简体中文 / Asia/Shanghai
- 💻 **老机器友好** — XFCE 轻量桌面，4GB 内存的老笔记本也能跑
- 📦 **开箱即用** — Firefox ESR、LibreOffice、Calamares 图形安装器、non-free 固件（Wi-Fi/显卡）

- 🍎 **mac-style Dock** — floating, translucent, auto-hide, edge-summoned; never triggers in fullscreen/maximized
- 🪟 **Win11-style start menu & settings** — opaque, rounded, smooth; zero learning curve for Windows users
- 🗂️ **Desktop grouping cards** — apps grouped, collapse never hides apps, drag with snap
- 🎡 **GTA-style middle-button wheel** — hold, slide, release to launch
- 🧩 **Desktop widgets** — weather, forecast, calendar, network speed, Pomodoro
- 🇨🇳 **Chinese out of the box** — Fcitx5 pinyin + Noto CJK, zh_CN by default
- 💻 **Old-hardware friendly** — lightweight XFCE, runs on 4 GB laptops
- 📦 **Ready to use** — Firefox ESR, LibreOffice, Calamares installer, non-free firmware included

## ⬇️ 下载 / Download

见 Releases：ISO 约 1.3GB，分 3 卷（part00/part01/part02）+ `.sha256`。合并：`cat CayOS-1.0-debian13-amd64.iso.part* > CayOS-1.0-debian13-amd64.iso`（Windows 用 `copy /b` 按 part00+part01+part02 顺序合并）。

See Releases: ISO ~1.3 GB in 3 parts + `.sha256`; merge with the command above.

SHA256: `b80cb3e6c22808d785f7366d597d4a1cea12a56cbc8fec72492f6fc08c4fe262`

## 🚀 测试方法 / How to test

Ventoy/Rufus 写 8GB U 盘，BIOS 选 U 盘启动进 live 桌面；或 VirtualBox 新建 64 位 Linux 虚拟机挂载 ISO。

Write to an 8 GB USB drive with Ventoy/Rufus and boot from it, or attach the ISO to a 64-bit Linux VM in VirtualBox.

## ⚠️ 已知不足 / Known limitations (v1.0 第一版)

如实说，这是第一版：

- **未做真机/虚拟机启动测试**，请勿用于重要数据。Not yet boot-tested; do not use with important data.
- 仅 BIOS (isolinux) 引导，UEFI 机器需开 CSM。BIOS boot only; UEFI needs CSM.
- Cay 组件在 /etc/skel，桌面自启未配置，首登需手动启动。Autostart not configured yet.
- 系统名仍显示 Debian 13，品牌化未完成。os-release branding incomplete.
- Wine / Waydroid 未预置。Not preinstalled.

发现问题欢迎提 Issue，一起把 Cay OS 做得更好 🐱
Issues welcome — help make Cay OS better 🐱
