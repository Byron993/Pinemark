<div align="center">
  <img src="./assets/pinemark-icon-512.png" alt="Pinemark Icon" width="108" height="108" />

  # Pinemark

  **一页宣纸，安静管好待办。**

  **Mac 原生菜单栏待办助手 · 6 款纯色宣纸主题 · 深浅外观 · 内置自动更新 · AI 群通知摘要 · 100% 本地存储**

  [![Version](https://img.shields.io/badge/version-v1.20.7-2D5542?style=flat-square)](https://github.com/Byron993/Pinemark/releases/latest)
  [![Platform](https://img.shields.io/badge/macOS-14.0%2B-1D1D1F?style=flat-square)](https://pinemarkapp.com)
  [![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20(M1--M6)%20%26%20Intel-33658A?style=flat-square)](https://pinemarkapp.com)

  <p>
    <a href="./README.md">English</a> · <strong>简体中文</strong>
  </p>

  <p>
    <a href="https://pinemarkapp.com"><strong>🌐 访问官方网站</strong></a> ·
    <a href="https://pinemarkapp.com/releases/Pinemark-1.20.7-Universal.dmg"><strong>📥 官网高速下载 (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/releases/latest/download/Pinemark-1.20.7-Universal.dmg"><strong>💿 GitHub 备用直链 (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/issues"><strong>💬 问题反馈 (Issues)</strong></a>
  </p>
</div>

---

## ✨ 为什么做 Pinemark？

日常用 Mac 办公、回工作群、推进多线程项目和安排生活琐事时，市面上的待办软件往往要么几百兆占内存，要么满屏红字催命，还要按月交订阅费。

**Pinemark** 是一款采用纯原生架构打磨的 **macOS 菜单栏宣纸待办助手**（通用二进制，同时支持 Apple Silicon `M1–M6` 与 `Intel` 全系 Mac）：

- 🎨 **6 款纯净单色宣纸主题 + 跟随系统 / 浅色 / 深色外观**：内置 **松叶青、樱花粉、燕麦拿铁、海盐蓝、薰衣草、蜜桃橘**，全界面采用 macOS 原生 `SF Pro` + 苹方 + `SF Pro Rounded` 等宽数字字体与独立圆角分卡排版。
- ⚡ **工作群长通知 → 1 秒浓缩成待办胶囊**：将几百字群通知直接粘贴进「智能摘要」，自动精准提炼**时间、实体地点与待办事项**，长网址与联系电话自动折叠为可一键点击/复制的胶囊。内置 `DeepSeek`、`通义千问 (Qwen)`、`豆包 (Doubao)`、`智谱 GLM`、`Kimi`、`腾讯混元`、`OpenAI`、`Claude`、`自定义 (OpenAI 兼容)`（密钥安全存于本机 macOS 钥匙串），亦支持免密钥直连 **`Ollama`**。
- ⌨️ **平时隐身菜单栏，`⌥ + Q` 呼之即来**：无 Dock 图标打扰；全屏办公时原位秒开秒收，收起后自动将键盘焦点归还给上一个窗口，完全不断思路。
- 🍃 **反焦虑「左轨手账」与习惯不标红**：多线程大项目首页只保留当前 1 个「下一步」，远期安排自动收起不刷屏；每周运动、阅读等日常习惯即使漏打卡也始终保持平静灰字，绝不标红制造焦虑。
- 💳 **每月例行 & 账单分期自动倒数**：勾选完成一次自动扣减剩余期数与待还金额（如 `本期 ¥800 · 剩 3 期 / 待还 ¥2,400`），尾期结清后**自动停止循环**。
- 🛡️ **100% 本地明文隐私 & iCloud 双机同步**：无需注册登录，所有数据以明文 `JSON` 保存在本机（支持一键导出 `JSON` / `Markdown` 与备份导入导出）；将数据目录选入 `iCloud Drive` 即可在办公室与家里的两台 Mac 间免费自动同步。
- 🌍 **原生中 / EN 双语界面 & 内置一键软件更新**：支持跟随 macOS 系统语言或手动一键切换；内置零依赖自动更新，支持 SHA-256 + Bundle ID + 代码签名三重校验并一键替换重启。

---

## 🖼️ 界面预览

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

## ⌨️ 全局与面板快捷键

| 快捷键 | 功能说明 |
| :--- | :--- |
| `⌥ + Q` (`Option + Q`) | 在当前屏幕原位唤起 / 收起 Pinemark，关闭自动归还焦点 |
| `⌥ + W` (`Option + W`) | 在「待办清单」与「主题项目」视图间秒切 |
| `⌥ + F` (`Option + F`) | 全局秒搜未完成与已完成历史记录 |

---

## 📥 下载与授权说明

- **系统要求**：`macOS 14.0 (Sonoma)` 及以上，原生支持 Apple Silicon (`arm64`) 与 Intel (`x86_64`)。
- **首次安装说明**：打开 `.dmg` 后将 **Pinemark** 拖入「应用程序」文件夹。由于独立开发软件暂未经过 Apple 公证，首次打开若弹出安全提示，请先点击「完成 / 取消」，随后前往「**系统设置 → 隐私与安全性**」拉到底部点击「**仍要打开**」并验证即可（仅需同意一次）。
- **免费完整试用**：下载即享 **7 天全功能无限制免费体验**（无需注册、无需绑卡；试用到期后仍始终开放一键导出 `JSON` / `Markdown` 与访达定位，绝不锁死用户数据）。
- **永久买断**：一次买断，无任何月租订阅；**1 枚激活码可同时激活 2 台 Mac**，支持在旧电脑设置内一键自助解绑换机，日常断网 100% 离线可用。
  - 🌐 **官方网站与主题交互预览**：[https://pinemarkapp.com](https://pinemarkapp.com)
  - 🔑 **永久买断通道（爱发电早鸟价）**：[前往购买激活码](https://afdian.com/item/56a2256efc7e11f1a7ee52540083324c)
  - 🧾 **24h 凭订单号自助秒领激活码**：[https://pinemarkapp.com/claim.html](https://pinemarkapp.com/claim.html)

### 最新版本校验 (`v1.20.7`)
- **通用版安装包**：`Pinemark-1.20.7-Universal.dmg`
  - **SHA-256**：`5c37e717a4562698743e2043214fd401c69a0942f25c747d4c16561ad52b75b8`
- **应用内更新包**：`Pinemark-1.20.7-Universal.zip`
  - **SHA-256**：`894e4f43976dd0253c07112b38df093dfd3e91553166b39044f078202f8a6da6`

---

## 📝 最近更新日志

### `v1.20.7` (2026-12-23)
- 全面增强**智能摘要**对本地小模型（如 Ollama `qwen2.5:3b` / `llama3.2`）与全系云端模型的日期与时刻解析稳定性：系统提示词自动注入当天星期（如 `2026-12-23（周三）`），Ollama 请求锁定 `temperature=0` 消除随机漏填与算错星期
- 新增**唯一无歧义日期**与**唯一活动开始时刻**确定性本地兜底：即使轻量模型漏填 `dueDate` / `eventTime` 或算错「下周X」，也能稳定补齐截止日期与提前 20 分钟系统提醒（多日期歧义与待定事项仍保持留空不乱猜）

### `v1.20.6` (2026-12-23)
- 移除非上架直装包多余的 App Sandbox 限制，彻底修复旧沙盒版自动更新后触发 macOS 沙盒隔离（`QTN_FLAG_SANDBOX`）导致应用无法打开的问题，现已实现真正的**「一键下载 → 校验 → 自动替换并重启」**（标准用户自动弹系统授权提权）
- 内置首次启动无感容器迁移与目录书签兼容：自动将旧版沙盒容器内的偏好设置、本地数据目录、主题配色与快捷键平滑迁移，数据与激活状态零丢失
- **一次性升级提示**：由 `v1.20.5` 及更早版本升级至 `v1.20.6` 需通过官网 `.dmg` 手动覆盖安装最后一次；自 `v1.20.6` 起后续每次更新均可 100% 一键自动替换并重启

### `v1.20.5` (2026-12-23)
- 修复激活码输入框粘贴多行文本或整段购买通知时因隐藏换行拼接导致的 400 激活失败，现可自动精准提取首枚 `PMK-XXXX-XXXX-XXXX` 激活码
- 优化设置页「授权与激活」反馈位置与窗口最小高度：报错与激活状态直接展示在输入框正下方，不再被滚动区底部裁切

### `v1.20.4` (2026-12-23)
- 全面切换至自有直连域名（`https://api.pinemarkapp.com` 激活接口与 `https://pinemarkapp.com/release.json` 更新源），国内无需梯子即可 100% 直连完成激活与软件更新
- 补齐 App 内购买与自助领码入口：设置页「授权与激活」与试用到期锁定页均提供「购买永久激活码」与「凭订单号自助领码」快捷入口
- 智能摘要 **Ollama** 新增 `/api/tags` 毫秒级连通性与模型校验，自动列出本机已安装模型供一键点选（兼容 `:latest` 标签）

### `v1.20.3` (2026-12-22)
- 智能摘要服务商精简更名并全面扩容：将「本地 Ollama」更名为 **`Ollama`**，新增 **通义千问 (Qwen)**、**豆包 (Doubao / 火山方舟)**、**智谱 GLM**、**Kimi**、**腾讯混元** 一键预设
- 新增 **自定义 (OpenAI 兼容)** 接口，全面兼容 MiniMax、硅基流动、百度千帆、Gemini、OpenRouter 及各类中转站
- 所有 API 服务商均支持自由修改模型名（豆包可直接填模型 ID 或 `ep-…` 接入点 ID）并一键恢复默认，自动兼容剥离推理模型 `<think>` 标签

### `v1.20.2` (2026-12-22)
- 严格「主题单入口」规则：未设为「下一步」的主题子任务即使填写了截止日期，也只安静留在主题详情里，不再侵占首页「待完成」与「未来待办」（循环子任务仍正常进入「周期例行」）
- 升级左轨「主题」分卡优先规则：所有主题的「下一步」（无论有无截止日期）统一收拢进左轨「主题」块，并在行内清晰展示截止日期 / 今天到期 / 逾期状态
- 从 0 选定新「下一步」时保持「主题」左轨块在首页原位不变，并直接插入主题块最上方（第 ① 位），告别带日期子任务跳顶打乱首页排序

### `v1.20.1` (2026-12-22)
- 「待完成」与「周期例行」升级为独立圆角分卡排版（`7pt` 呼吸间距）：连续无左轨普通待办自动并卡，日期/主题聚合块及「每周」「每月」各自独立成卡，层次更清爽
- 重构 macOS 设置面板为苹果原生分组卡片风格：固定顶栏（含版本号胶囊）与底部「完成」操作栏，「软件更新」置顶一目了然
- 统一设置页字号层级（标签 `13pt` / 摘要 `12pt` / 说明 `11.5pt`），并将授权与激活、快捷键、未来待办阈值、本地数据与备份、智能摘要升级为带实时状态摘要的可折叠面板

### `v1.20.0` (2026-12-22)
- 全面焕新苹果原生质感 UI：吸顶常驻顶栏与悬停图标按钮、版本号移入设置页，正文采用原生 `SF Pro` + 苹方字体、数字采用 `SF Pro Rounded` 等宽字体，链接与电话胶囊升级为 SF Symbols 矢量图标
- 新增「跟随系统 / 浅色 / 深色」三档原生外观实时切换，6 套主题色全面统一为纯净单色系
- 内置零依赖「软件更新」一键自动更新：启动静默检测、设置齿轮红点提示，支持 SHA-256 + Bundle ID + 代码签名三重校验并自动替换重启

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

## 💬 反馈与建议

本仓库为 **Pinemark 官方发布、更新日志与用户反馈门户**。使用中遇到任何 Bug 或有新功能建议，欢迎直接提交 [GitHub Issue](https://github.com/Byron993/Pinemark/issues)！

---

<div align="center">
  <sub>Copyright © 2026 Byron. All rights reserved. Pinemark is commercial software distributed with a 7-day free full-featured trial.</sub>
</div>
