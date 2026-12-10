<div align="center">

<img src="docs/assets/icon.png" width="88" alt="Clipboard RS">

# Clipboard RS

**Windows 剪贴板管理器 · 纯 Rust 编写 · 数据只留本地**

复制过的东西，按一下就回来。

[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-4F8CFF?style=flat-square)](#系统要求)
[![Version](https://img.shields.io/badge/version-0.1.0-8B5CF6?style=flat-square)](#下载)
[![Size](https://img.shields.io/badge/size-17.6%20MB-22c55e?style=flat-square)](#下载)
[![License](https://img.shields.io/badge/license-Freeware%20%C2%B7%20Closed%20source-94a3b8?style=flat-square)](LICENSE)

[**⬇ 下载安装包**](https://github.com/LancerYoung/rbclipboard/releases/latest/download/ClipboardRS-Setup.exe) · [所有版本](https://github.com/LancerYoung/rbclipboard/releases) · [宣传主页](https://lanceryoung.github.io/rbclipboard/index.zh.html) · [常见问题](#常见问题)

<sub>[English](README.md) · **简体中文**</sub>

</div>

---

<div align="center">
<img src="docs/assets/shot-overlay.png" width="820" alt="底部搜索浮层：整屏宽度的卡片流">
<br>
<sub>按下 <code>Ctrl+Shift+V</code>，屏幕底部划出一条卡片流</sub>
</div>

---

## 它解决什么问题

Windows 自带的 `Win+V` 只能存一小段纯文本，图片和文件一概不留，搜索也基本指望不上。

Clipboard RS 做的是另一件事：把你复制过的每一样东西安静地存下来，要用的时候从屏幕底部划上来，键盘走位、回车落子。不用切窗口，不用回去翻三小时前那条命令。

## 下载

| | |
|---|---|
| **安装包** | [ClipboardRS-Setup.exe](https://github.com/LancerYoung/rbclipboard/releases/latest/download/ClipboardRS-Setup.exe) · 17.6 MB |
| **系统要求** | Windows 10 / 11，64 位（x86_64） |
| **权限** | 不需要管理员权限，不修改系统设置 |
| **默认位置** | `%LOCALAPPDATA%\Programs\Clipboard RS`（安装时可改） |

### 安装

1. 下载 `ClipboardRS-Setup.exe`
2. 双击运行，想换位置就点「更改文件夹…」
3. 装完自动创建桌面与开始菜单快捷方式，并在「应用和功能」里登记卸载项

也支持命令行指定目录（正斜杠会自动规范成反斜杠）：

```bat
ClipboardRS-Setup.exe --dir D:/Apps/ClipboardRS
```

<div align="center">
<img src="docs/assets/shot-installer.png" width="380" alt="安装向导：显示目标文件夹，可更改文件夹位置">
</div>

### 卸载

在「设置 → 应用 → 已安装的应用」里卸载，或再次运行安装包。卸载按注册表记录的 `InstallLocation` 反查，不会留下空目录。历史数据在 `%LOCALAPPDATA%\clipboard-rs`，需要彻底清空的话手动删掉这个目录。

## 功能

- **七种格式全收** —— 文本 / URL / 颜色 / 图片 / 文件 / HTML / RTF。一次复制带多种格式时全部保存，卡片按主类型展示
- **底部搜索浮层** —— 整屏宽度、严丝合缝贴屏幕底边，150ms 缓出滑入；Win11 走系统级亚克力毛玻璃，老系统自动退化为半透明
- **SQLite + FTS5 全文检索** —— 输入即搜，正文与来源程序一起索引；BLAKE3 内容指纹去重
- **回写看人下菜** —— 一条记录同时写成文件、位图、PNG 和纯文本，由目标程序自己挑（见下节）
- **任意组合键** —— 默认 `Ctrl+Shift+V`，但不止几种预设：点「录制」，想按什么就按什么，冲突或非法组合当场拒绝，可随时恢复默认
- **界面中英双语** —— 设置页可切换，主窗口与浮层立即生效
- **老板键** —— 默认 `Ctrl+Shift+C` 直接打开设置窗口
- **装哪儿你说了算** —— 安装向导可改目录，卸载不留残留
- **不上传、不联网** —— 没有账号、云同步和遥测，数据库和图片都在本地
- **自动清理，收藏除外** —— 历史默认保留 180 天，打了标签或收藏的条目永不清除
- **单实例保护** —— 重复启动只会唤起已有窗口

## 不管什么样的输入框都能贴

粘贴失败最常见的原因不是剪贴板坏了，而是目标程序只认某一种格式。Clipboard RS 一次写入多种格式，让目标自己挑能接受的那一种：

| 目标程序 | 实际拿到 |
|---|---|
| 资源管理器 / 桌面 | `CF_HDROP` 文件，一贴就落盘 |
| 记事本 / 各类输入框 | `CF_UNICODETEXT` 完整路径 |
| Word / 聊天工具 | `CF_DIB` + `PNG` 位图 |
| 浏览器地址栏 | 文本 |

写入前会逐个校验文件是否还存在：

- 能收文件 → 直接给文件
- 只能收文本 → 给完整路径
- **原文件已删除** → 浮层底部直接提示，不会默默粘个空
- 部分文件丢失 → 把还能贴的那部分贴进去，并告诉你少了几个
- 粘贴没成功 → 浮层不消失，失败原因留在原地说清楚

## 快捷键

| 操作 | 按键 |
|---|---|
| 唤起 / 隐藏浮层 | `Ctrl` + `Shift` + `V`（可自定义） |
| 直接打开设置 | `Ctrl` + `Shift` + `C`（可自定义） |
| 左右选择卡片 | `←` `→` |
| 直接粘贴第 1–9 条 | `Ctrl` + `1` … `9` |
| 复制选中项到剪贴板 | `Enter` |
| 关闭浮层 | `Esc` |

浮层失焦会自动隐藏；选中项会自动滚动进视口；纵向滚轮在卡片流里转为横向滚动。

<div align="center">
<img src="docs/assets/shot-settings.png" width="820" alt="设置页：界面语言、皮肤、明暗模式、浮层高度与老板键录制">
<br>
<sub>设置页 · 外观与老板键（可录制任意组合键，冲突当场拒绝）</sub>
</div>

## 数据位置

```
%LOCALAPPDATA%\clipboard-rs\
├─ clipboard.db   SQLite 数据库（WAL 模式，FTS5 索引）
├─ blobs\         图片原图，按月份分桶
└─ thumbs\        缩略图目录（预留）
```

程序没有任何网络请求。断网可用，卸载即清空。

## 常见问题

<details>
<summary><b>支持 Windows 10 吗？</b></summary>

支持。Win11 22H2 及以上用系统级亚克力毛玻璃（`DWMWA_SYSTEMBACKDROP_TYPE`），Win10 上自动退化为半透明背景，功能完全一致。
</details>

<details>
<summary><b>为什么粘贴到某些程序里没反应？</b></summary>

先看浮层有没有自动收起。收起了说明粘贴成功；没收起说明这次没成功，浮层底部会写明原因。绝大多数输入框都能接住多格式写入，个别程序（例如部分终端模拟器）只接受 `Ctrl+V` 之外的粘贴方式。
</details>

<details>
<summary><b>会和我现有的剪贴板工具冲突吗？</b></summary>

同时运行多个剪贴板管理器容易互相抢写入。建议只留一个常驻。
</details>

<details>
<summary><b>是开源软件吗？</b></summary>

不是。本仓库只发布编译好的安装包，不提供源码。安装包可自由用于个人和工作场景，但不可反编译、二次分发或用于商业销售，详见 [LICENSE](LICENSE)。
</details>

## 支持作者

<div align="center">
<img src="docs/assets/qr.png" width="200" alt="微信赞赏码">
<br>
<sub>永久免费 · 无广告 · 不联网。如果它每天帮你省下几分钟，欢迎请作者喝杯咖啡。</sub>
</div>

---

<div align="center">
<sub>© 2026 Clipboard RS · 闭源分发，仅提供安装包 · 不收集任何用户数据</sub>
</div>
