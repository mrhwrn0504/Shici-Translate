<div align="center">

<img src="icon.webp" width="96" alt="拾词图标" />

# 翻译 (Shici)

**轻快翻译，2027 元旦鎏金版 · 拍照识词、课文词库与跨软件划词朗读。**

拍照识词 · 课文词库 · 跨软件悬浮取词朗读 · ML Kit 离线整句翻译

[![Release](https://img.shields.io/github/v/release/mrhwrn0504/shici?style=flat-square&color=c9a259&label=Latest)](https://github.com/mrhwrn0504/shici/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-3DDC84?style=flat-square&logo=android&logoColor=white)](release-v0.17.10/shici-0.17.10-arm64.apk)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a-4d6555?style=flat-square)](release-v0.17.10/shici-0.17.10-arm64.apk)
[![Size](https://img.shields.io/badge/APK-14.91%20MB-5b7a68?style=flat-square)](release-v0.17.10/shici-0.17.10-arm64.apk)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[📥 下载最新安装包 (v0.17.10 · 14.91 MB)](release-v0.17.10/shici-0.17.10-arm64.apk) · [🇨🇳 GitCode 国内镜像](https://gitcode.com/m0_72524113/shici) · [📦 历史版本](https://github.com/mrhwrn0504/Shici-Translate/releases) · [📝 更新日志](CHANGELOG.md) · [🚀 快速开始](QUICKSTART.md) · [❓ 常见问题](FAQ.md) · [💬 问题反馈](https://github.com/mrhwrn0504/Shici-Translate/issues/new/choose)

</div>

---

## ✨ 核心特性

| 能力 | 说明 |
| --- | --- |
| 📷 **毫秒级离线书页 OCR** | 内置 Google ML Kit Latin 离线文字识别，整页书本秒扫提取生词，支持按课文原序展示与中英文检索 |
| 📖 **4.5 万词本地 IPA 词典** | 内置精简英汉词库与词形还原、词缀助记；词卡极简显示 1 条核心释义，点击展开音标、词性与课文原句 |
| 🫧 **跨应用悬浮取词 ＋ 自动朗读** | 在 **X (Twitter)**、浏览器、阅读器里选中或复制英文后轻点悬浮窗，立刻弹出释义并自动播报统一清晰女声 |
| 🌐 **默认离线 ＋ 在线竞速双模翻译** | 翻译页默认离线免流量互译，支持 450ms 自动翻译与固定可滑长文框；一键切换在线（有道移动 + Google 双引擎并发） |
| 🔊 **统一神经女声 ＋ 本地秒播缓存** | 全端统一国内直连百度神经网络清晰女声，自动缓存至本地磁盘，重复单词/句子 `<5ms` 瞬时播放 |
| 🎨 **5 套质感主题 ＋ 隐私优先** | 内置「元旦鎏金」「深色」「深海蓝」「森林绿」「暖羊皮」5 套配色与 2027 飘雪彩蛋；无账号、无广告、数据全留本机 |

---

## ⚡ 跨软件查词方式

| 触发方式 | 所需权限 | 适用场景 |
| --- | --- | --- |
| **🫧 桌面悬浮翻译球** | 悬浮窗权限 | 贴边半隐不挡屏幕；在任意软件复制英文后轻点即译＋自动朗读，再点一下收起（支持翻译页右上角一键开关 & 桌面权限快捷方式） |
| **♿ 免复制长按取词（可选）** | 无障碍权限 | 配合悬浮球或控制中心，在 **X (Twitter)**、浏览器等软件长按选词后无需手动点「复制」直接查词 |
| **🎛️ 控制中心「拾词翻译」磁贴** | 无需额外权限 | 下拉系统控制中心一键呼出译文卡片（Android 13+ 支持设置页一键添加） |
| **👆 系统长按菜单「拾词翻译」** | 无需权限 | 在支持 `PROCESS_TEXT` 的浏览器、笔记、阅读器中长按选词直接翻译 |

---

## 📱 界面结构

![拾词扫描、课文词库、翻译和设置的结构示意](UI-OVERVIEW.svg)

> 上图为依据核心功能绘制的结构示意图；实际配色、毛玻璃壁纸、飘雪动效与排版以最新安装包为准。

---

## 📶 离线与联网能力说明

| 功能 | 离线可用 | 联网增强 |
| --- | --- | --- |
| 拍照/相册 OCR、课文词库、IPA 音标、原图查词 | ✅ 完全支持（随 APK 内置，无需额外下载） | — |
| 整段翻译（中英互译） | ✅ 默认离线模式（内置词库＋高频短语） | ✅ 切换「在线翻译」走有道/Google 双引擎长段神经翻译 |
| 单词与句子朗读 | ✅ 缓存命中 `<5ms` 播；未缓存回退系统 TTS | ✅ 国内直连百度神经网络清晰女声并自动写入本地缓存 |
| 备份导出 / 恢复 / 检查更新 | ✅ 完整 ZIP 备份导入导出 | ✅ GitHub Release 在线检查更新 |

---

## 📥 安装与升级

- **系统要求**：Android 8.0（API 26）及以上，当前发布 **`arm64-v8a`** 安装包。
- **保留数据升级**：直接下载新版本 APK **覆盖安装**即可保留全部课文、生词本与翻译草稿，**切勿先卸载**。
- **完整性校验**：每个发行目录均附带 `SHA256.txt` 与精简可编译源码归档 `shici-*-source.zip`。

---

## 🗂️ 仓库结构

```text
shici/
├── .github/            # Issue / PR 模板与自动化配置
├── release-v0.15.4/    # 最新版签名 APK、精简源码包与 SHA256 校验
├── README.md           # 项目总览与快速入口
├── CHANGELOG.md        # 全版本详细更新记录
├── FEATURES.md         # 功能与入口详解
├── QUICKSTART.md       # 新手快速上手指南
├── FAQ.md              # 常见问题排查
├── BUILDING.md         # 本地编译与签名指南
├── PRIVACY.md          # 隐私与联网边界说明
└── LICENSE             # MIT 开源协议
```

---

## 🛠️ 技术栈与开源致谢

- **核心框架**：Android SDK 36 · Java 17 / Kotlin · Rust (`shici_core` JNI 原生核心)
- **离线识别与词库**：[Google ML Kit Text Recognition](https://developers.google.com/ml-kit/vision/text-recognition) · [ECDICT](https://github.com/skywind3000/ECDICT) · NYIST-OS/WordList
- **原始项目**：基于 [zkwi/vocab-capture-android](https://github.com/zkwi/vocab-capture-android) 持续演进，遵循 [MIT License](LICENSE)。

<div align="center">
<sub>更多细节请查阅 <a href="FEATURES.md">功能详解</a> · <a href="CHANGELOG.md">版本记录</a> · <a href="PRIVACY.md">隐私说明</a></sub>
</div>
