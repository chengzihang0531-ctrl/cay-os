# Cay OS

基于 Debian 13 (trixie) 的桌面系统，带 Cay 自研桌面层：开始菜单、Dock、分组卡片、桌面小组件、中键轮盘、设置中心、文件管理器、灵动胶囊。

A Debian 13 (trixie) based desktop system with the Cay desktop layer: start menu, Dock, grouping cards, desktop widgets, middle-button wheel, settings center, file manager, and dynamic capsule.

## 下载 / Download

见 Releases 中的 `CayOS-1.0-debian13-amd64.iso`（约 1.3GB），校验文件 `.sha256` 一并提供。

See `CayOS-1.0-debian13-amd64.iso` (~1.3 GB) in Releases, with a `.sha256` checksum file.

SHA256: `b80cb3e6c22808d785f7366d597d4a1cea12a56cbc8fec72492f6fc08c4fe262`

## 内容 / What's inside

- Debian 13 + XFCE 4.20 + LightDM，内核 6.12
- 中文：Fcitx5 拼音 + Noto CJK，默认 zh_CN / Asia/Shanghai
- non-free-firmware 固件（Wi-Fi/显卡/微码）
- Cay 桌面层七组件 + 定稿 logo + 极光壁纸
- Calamares 安装器、Plank、picom、Firefox ESR、LibreOffice

## 已知不足 / Known limitations (v1.0)

- **未做真机/虚拟机启动测试**，请勿用于重要数据。Not yet boot-tested on real hardware or VM; do not use with important data.
- 仅 BIOS (isolinux) 引导，UEFI 机器需开 CSM。BIOS boot only; UEFI machines need CSM enabled.
- Cay 组件在 /etc/skel，桌面自启服务未配置，首登需手动启动。Cay components ship in /etc/skel; autostart services are not configured yet.
- 系统名仍显示 Debian 13，品牌化未完成。os-release branding is incomplete.
- Wine / Waydroid 未预置。Wine and Waydroid are not preinstalled.

## 测试方法 / How to test

Ventoy/Rufus 写 8GB U 盘，BIOS 选 U 盘启动进 live 桌面；或 VirtualBox 新建 64 位 Linux 虚拟机挂载 ISO。

Write to an 8 GB USB drive with Ventoy/Rufus and boot from it, or attach the ISO to a 64-bit Linux VM in VirtualBox.
