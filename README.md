<div align="center">
  <img src="./assets/pinemark-icon-512.png" alt="Pinemark Icon" width="108" height="108" />

  # Pinemark

  **一页宣纸，安静管好待办。**  
  *One sheet of paper, for calmer tasks on macOS.*

  **Mac 原生菜单栏待办助手 · 6 款低饱和宣纸配色 · AI 群通知摘要 · 中英双语 · 100% 本地明文存储**

  [![Version](https://img.shields.io/badge/version-v1.19.1-2D5542?style=flat-square)](https://github.com/Byron993/Pinemark/releases/latest)
  [![Platform](https://img.shields.io/badge/macOS-14.0%2B-1D1D1F?style=flat-square)](https://pinemark-51o.pages.dev)
  [![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20(M1--M6)%20%26%20Intel-33658A?style=flat-square)](https://pinemark-51o.pages.dev)
  [![Size](https://img.shields.io/badge/DMG-3.7%20MB-7D533C?style=flat-square)](https://github.com/Byron993/Pinemark/releases/latest)

  <p>
    <a href="https://pinemark-51o.pages.dev"><strong>🌐 访问官方网站 (Official Website)</strong></a> ·
    <a href="https://pinemark-51o.pages.dev/releases/Pinemark-1.19.1-Universal.dmg"><strong>📥 官网高速下载 (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/releases/latest/download/Pinemark-1.19.1-Universal.dmg"><strong>💿 GitHub 备用直链 (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/issues"><strong>💬 问题反馈 (Issues)</strong></a>
  </p>
</div>

---

## ✨ 为什么做 Pinemark？ (Why Pinemark?)

日常用 Mac 办公、回工作群、推进多线程项目和安排生活琐事时，市面上的待办软件往往要么几百兆占内存，要么满屏红字催命，还要按月交订阅费。

**Pinemark** 是一款采用纯原生架构打磨的 **macOS 菜单栏宣纸待办助手**（通用版安装包仅 **3.7 MB**，同时支持 Apple Silicon `M1–M6` 与 `Intel` 全系 Mac）：

- 🎨 **6 款低饱和护眼宣纸主题色**：内置 **松叶青 (Pine)、樱花粉 (Sakura)、燕麦拿铁 (Oat Latte)、海盐蓝 (Sea Salt)、薰衣草 (Lavender)、蜜桃橘 (Peach)**，纸张底色与分割线全局联动。
- ⚡ **工作群长通知 → 1 秒浓缩成待办胶囊**：将几百字群通知直接粘贴进「智能摘要」，自动精准提炼**时间、实体地点与待办事项**，长网址与联系电话自动折叠为可一键点击/复制的胶囊。支持自配 `DeepSeek`、`OpenAI`（密钥安全存于本机 macOS 钥匙串），亦支持直连本机免费 **`Ollama`** 100% 离线摘要。
- ⌨️ **平时隐身菜单栏，`⌥ + Q` 呼之即来**：无 Dock 图标打扰；全屏办公时原位秒开秒收，收起后自动将键盘焦点归还给上一个窗口，完全不断思路。
- 🍃 **反焦虑「左轨手账」与习惯不标红**：多线程大项目首页只保留当前 1 个「下一步」，远期安排自动收起不刷屏；每周运动、阅读等日常习惯即使漏打卡也始终保持平静灰字，绝不标红制造焦虑。
- 💳 **每月例行 & 账单分期自动倒数**：勾选完成一次自动扣减剩余期数与待还金额（如 `本期 ¥800 · 剩 3 期 / 待还 ¥2,400`），尾期结清后**自动停止循环**。
- 🛡️ **100% 本地明文隐私 & iCloud 双机同步**：无需注册登录，所有数据以明文 `JSON` 保存在本机（支持一键导出 `JSON` / `Markdown` 与备份导入导出）；将数据目录选入 `iCloud Drive` 即可在办公室与家里的两台 Mac 间免费自动同步。
- 🌍 **原生中 / EN 双语界面**：支持跟随 macOS 系统语言或手动一键切换简体中文 / 纯净 English 界面。

---

## 🖼️ 界面预览 (Screenshots)

<p align="center">
  <img src="./assets/01-theme-cover.png" alt="Pinemark 6 款宣纸主题色" width="48%" />
  &nbsp;
  <img src="./assets/02-ai-notice-summary.png" alt="Pinemark AI 群通知智能摘要" width="48%" />
</p>
<p align="center">
  <img src="./assets/03-menubar-flow.png" alt="Pinemark 菜单栏秒开交互" width="48%" />
  &nbsp;
  <img src="./assets/05-monthly-repayment.png" alt="Pinemark 账单分期自动倒数" width="48%" />
</p>

---

## ⌨️ 全局与面板快捷键 (Shortcuts)

| 快捷键 | 功能说明 | Shortcut Action |
| :--- | :--- | :--- |
| `⌥ + Q` (`Option + Q`) | 在当前屏幕原位唤起 / 收起 Pinemark，关闭自动归还焦点 | Toggle Pinemark popover in place |
| `⌥ + W` (`Option + W`) | 在「待办清单」与「主题项目」视图间秒切 | Switch between Tasks & Topics |
| `⌥ + F` (`Option + F`) | 全局秒搜未完成与已完成历史记录 | Instant search across all tasks |

---

## 📥 下载与授权说明 (Download & License)

- **系统要求**：`macOS 14.0 (Sonoma)` 及以上，原生支持 Apple Silicon (`arm64`) 与 Intel (`x86_64`)。
- **免费完整试用**：下载即享 **7 天全功能无限制免费体验**（无需注册、无需绑卡；试用到期后仍始终开放一键导出 `JSON` / `Markdown` 与访达定位，绝不锁死用户数据）。
- **永久买断**：一次买断，无任何月租订阅；**1 枚激活码可同时激活 2 台 Mac**，支持在旧电脑设置内一键自助解绑换机，日常断网 100% 离线可用。
  - 🌐 **官方网站与主题交互预览**：[https://pinemark-51o.pages.dev](https://pinemark-51o.pages.dev)
  - 🔑 **永久买断通道（爱发电早鸟价）**：[前往购买激活码](https://afdian.com/item/56a2256efc7e11f1a7ee52540083324c)
  - 🧾 **24h 凭订单号自助秒领激活码**：[https://pinemark-51o.pages.dev/claim.html](https://pinemark-51o.pages.dev/claim.html)

### 最新版本校验 (`v1.19.1`)
- **安装包**：`Pinemark-1.19.1-Universal.dmg`
- **SHA-256**：`11ff54309c9859da8468b935eb0a707ea31880f695028813482921cb9fcc5958`

---

## 📝 最近更新日志 (Changelog)

### `v1.19.1` (2026-12-21)
- 智能摘要升级「时间、地点、做什么」三要素铁律与确定性兜底，精准保留楼栋/房间等实体地点与具体截止时刻
- 修复中文冒号紧接日期被防幻觉校验误拦问题，新增标题年份防干扰纠偏与截止日期强兜底
- 修复 12 小时制截止时刻解析边界，构建自动清理隔离属性更顺滑

### `v1.19.0` (2026-12-21)
- 新增 6 套低饱和宣纸主题配色：松叶青、樱花粉、薰衣草、蜜桃橘、海盐蓝、燕麦拿铁
- 新增简体中文 / English 完整双语界面，支持跟随系统或手动切换
- 支持本地备份文件导入与导出，换机迁移更顺滑

### `v1.18.5` (2026-12-20)
- 接入 1 码 2 机离线 Ed25519 验签与一键自助解绑体系（Apple Silicon + Intel 通用二进制）
- 统一全局快捷键：`⌥+Q` 唤起、`⌥+W` 切换视图、`⌥+F` 全局秒搜
- 试用到期页内置一键导出 `JSON` / `Markdown` 与访达定位

---

## 💬 反馈与建议 (Feedback)

本仓库为 **Pinemark 官方发布、更新日志与用户反馈门户**。使用中遇到任何 Bug 或有新功能建议，欢迎直接提交 [GitHub Issue](https://github.com/Byron993/Pinemark/issues)！

---

<div align="center">
  <sub>Copyright © 2026 Byron. All rights reserved. Pinemark is commercial software distributed with a 7-day free full-featured trial.</sub>
</div>
