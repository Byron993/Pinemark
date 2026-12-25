<div align="center">
  <img src="./assets/pinemark-icon-512.png" alt="Pinemark Icon" width="108" height="108" />

  # Pinemark

  **一页宣纸，安静管好待办。**

  **Mac 原生菜单栏待办助手 · 苹果日历原生联动 · AI 群通知摘要 · 6 款纯色主题与深浅外观 · 100% 本地存储**

  [![Version](https://img.shields.io/badge/version-v1.21.6-2D5542?style=flat-square)](https://github.com/Byron993/Pinemark/releases/latest)
  [![Platform](https://img.shields.io/badge/macOS-14.0%2B-1D1D1F?style=flat-square)](https://pinemarkapp.com)
  [![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20(M1--M6)%20%26%20Intel-33658A?style=flat-square)](https://pinemarkapp.com)

  <p>
    <a href="./README.md">English</a> · <strong>简体中文</strong>
  </p>

  <p>
    <a href="https://pinemarkapp.com"><strong>🌐 访问官方网站</strong></a> ·
    <a href="https://pinemarkapp.com/releases/Pinemark-1.21.6-Universal.dmg"><strong>📥 官网高速下载 (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/releases/latest/download/Pinemark-1.21.6-Universal.dmg"><strong>💿 GitHub 备用直链 (.dmg)</strong></a> ·
    <a href="https://github.com/Byron993/Pinemark/issues"><strong>💬 问题反馈 (Issues)</strong></a>
  </p>
</div>

---

## ✨ 为什么做 Pinemark？

日常用 Mac 办公、回工作群、推进多线程项目和安排生活琐事时，市面上的待办软件往往要么体积臃肿占内存，要么满屏红字催命，还要按月交订阅费。

**Pinemark** 是一款采用纯原生 SwiftUI 架构打磨的 **macOS 菜单栏宣纸待办助手**（通用二进制，同时支持 Apple Silicon `M1–M6` 与 `Intel` 全系 Mac）：

- 📅 **苹果日历原生联动（自动同步 iPhone / iPad / Apple Watch）**：按需开启后在苹果日历中维护独立的「Pinemark」专属日历（绝不改动你的其他日历），经由 iCloud 自动同步至手机与手表；带时刻待办生成时间块、分期例行按剩余期数自动封顶、已完成事项默认标 `✓` 保留 90 天复盘，新建任务时还会实时预警时间冲突。
- ⚡ **工作群文字 / 截图 → 1 秒浓缩成待办胶囊**：将群通知文字或截图直接粘贴（`⌘V` / 选取图片，内置 **Apple Vision 本地离线识字**，0 识字费用、原图不上传云端）进「智能摘要」，自动精准提炼**时间、实体地点与待办事项**，长网址与联系电话自动折叠为可一键点击/复制的胶囊。内置 **DeepSeek、通义千问、豆包、智谱 GLM、Kimi、腾讯混元、OpenAI、Claude**（密钥仅在本机加密保存），亦支持直连本机免费 **`Ollama`** 100% 离线摘要。
- 🎨 **6 款纯净单色宣纸 + 主题限定油画磨砂（深 / 浅外观）**：日常可在 **松叶青、樱花粉、燕麦拿铁、海盐蓝、薰衣草、蜜桃橘** 间一键切换，也可进入「**主题限定 → 圣诞星夜**」体验全背景梵高《星夜 × 雪坡孤树》油画、全窗轻雪与窗内实时折射丝缎磨砂玻璃。
- ⌨️ **平时隐身菜单栏，`⌥ + Q` 呼之即来**：默认靠右停靠在第三方菜单栏最外侧，刘海屏 MacBook 也不怕被挤隐藏（并可选在程序坞显示图标）；全屏办公时原位秒开秒收，收起自动将键盘焦点归还给上一个窗口。
- 🍃 **反焦虑「左轨手账」与账单分期倒数**：多线程大项目首页只保留当前 1 个「下一步」，远期安排自动折叠；每月分期勾选一次自动扣减剩余期数与待还金额，尾期结清后**自动停止循环**。
- 🛡️ **100% 本地明文隐私 & iCloud 双机同步**：无需注册登录，所有数据以明文 `JSON` 保存在本机（支持一键导出 `JSON` / `Markdown` 与备份导入导出）；将数据目录选入 `iCloud Drive` 即可在两台 Mac 间免费自动同步。
- 🌍 **原生中 / EN 双语界面 & 内置一键软件更新**：支持跟随 macOS 系统语言或手动切换；内置零依赖自动更新，支持 SHA-256 + Bundle ID + 代码签名三重校验并一键原子替换重启。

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
- **永久买断（早鸟价 ¥29.9）**：一次买断，无任何月租订阅；**1 枚激活码可同时激活 2 台 Mac**，支持在旧电脑设置内一键自助解绑换机，日常断网 100% 离线可用。
  - 🌐 **官方网站与主题交互预览**：[https://pinemarkapp.com](https://pinemarkapp.com)
  - 🔑 **永久买断通道（爱发电早鸟价 ¥29.9）**：[前往购买激活码](https://afdian.com/item/56a2256efc7e11f1a7ee52540083324c)
  - 🧾 **24h 凭订单号自助秒领激活码**：[https://pinemarkapp.com/claim.html](https://pinemarkapp.com/claim.html)

### 最新版本校验 (`v1.21.6`)
- **通用版安装包**：`Pinemark-1.21.6-Universal.dmg`
  - **SHA-256**：`301a238f7c21cf46c86e3ea4c7dced958470dafa1d01abb445486dbed562d9e8`
- **应用内更新包**：`Pinemark-1.21.6-Universal.zip`
  - **SHA-256**：`d28d7fc1a5d429d74caacba220e30710b38b93752d6f1b7eb89bd252fbb4e485`

---

## 📝 最近更新日志

> 查看完整历史版本请访问 [pinemarkapp.com/changelog.html](https://pinemarkapp.com/changelog.html)。

### `v1.21.6` (2026-12-25)
- **智能摘要「默认提前提醒」可视化配置（默认 30 分钟）**：在「设置 → 更多设置 → 智能摘要」底部新增原生分段条（`10 分钟 / 20 分钟 / 30 分钟 / 自定义`），对全部云端模型及 Ollama 通用；点击「自定义」平滑展开单行输入支持 `0–180` 分钟自由设定（`0` 为准点）
- **苹果日历联动提前量同步适配**：日历时间块锚点与日程冲突检测同步识别所设提前量，同时兼容历史 20 分钟提前的旧待办

### `v1.21.5` (2026-12-25)
- **主面板顶部极简免打扰**：尊重用户自行关闭系统通知的选择，彻底移除主面板顶部常驻的「Mac 通知已关闭…」及授权催促提示行，保持顶部清爽美观
- **设置页权限状态静默化**：未开启通知或未启用「苹果日历联动」时统一以平静中性灰呈现，不再标红显示警示字样或「无权限」催促

### `v1.21.4` (2026-12-24)
- **设置页「日常宣纸｜主题限定」苹果化收纳**：右上角升级为与外观对齐的分段切换，切到「主题限定」后以横向滑选的 Apple 壁纸风油画小卡展示，后续新增任意艺术或季节主题绝不加行
- **首发梵高油画风限定主题「圣诞星夜 / Starry Christmas」**：极简厚涂油画《星夜 × 雪坡孤树》铺满整窗并叠加 24fps 全窗飘雪（收起自动 0% CPU 暂停，尊重系统「减弱动态效果」）；卡片采用窗内坐标实时折射的丝缎磨砂玻璃，滚动列表时弯月、星云与烛光圣诞树柔透浮卡背后，同时保持待办文字高对比聚焦；选中默认自动切换深色星夜模式（仍可自由切回浅色，切回日常宣纸自动还原原外观）

### `v1.21.3` (2026-12-24)
- **Apple Vision 本地截图识字（智能摘要）**：在首页「新建待办 → 智能摘要」与主题「添加子任务 → 智能摘要」中，支持点击「选取图片 / 换图」或直接 `⌘V` 粘贴微信/邮件截图与访达图片文件，全程通过 macOS 内置 Apple Vision 在本机离线识字（0 识字费用、不上传原图、全系 macOS 14+ 可用）
- **沉浸式图片附件卡片**：识字后默认折叠原文不刷屏，点击缩略图可预览原图，展开「查看原文」修改后可重新生成；自动衔接已配置 AI 生成待办草稿，并内置两段式进度提示、无字图零 Token 拦截与模糊图预警

### `v1.21.2` (2026-12-24)
- 菜单栏图标默认站位在第三方区域最右侧（紧挨控制中心），防止 MacBook 刘海屏或多图标环境下被挤掉隐藏（保留用户手动 `⌘` 拖动过的位置）
- 设置面板「交互与通知」新增「在程序坞显示图标」原生滑轨开关（默认关闭），开启后支持点击程序坞图标或 `⌘+Tab` 随时呼出

### `v1.21.1` (2026-12-23)
- 设置面板全部开关升级为 macOS 原生右对齐胶囊滑轨开关并自动跟随主题色着色
- 全面精简中英文设置说明并按 Apple 原生风格润色英文表达

### `v1.21.0` (2026-12-23)
- 新增原生「苹果日历联动」（EventKit）：维护独立「Pinemark」专属日历（绝不改动其他日历，开启 iCloud 自动同步至 iPhone / iPad / Apple Watch）；带时刻待办生成时间块、纯日期待办生成全天事件、周期例行与分期自动展开、已完成任务默认标 `✓` 保留近 90 天复盘
- 新增新建/编辑待办时的当日日程密度提示与时间冲突预警，并支持在首页顶部可选展示「今日日历」折叠卡及顶栏一键打开苹果日历

### `v1.20.9` (2026-12-23)
- 全面打磨英文与海外场景智能摘要精度（地点去重、截止动词识别、欧美街道地址提取与北美电话识别）
- 完善英文版设置内自助领码入口与本机加密保存说明文案

### `v1.20.8` (2026-12-23)
- 新增绑定本机硬件指纹的 AES-256-GCM 加密本地保险库替代传统登录钥匙串保存授权凭证与 AI Key，彻底消除自动更新后钥匙串反复弹密码框的问题
- 彻底修复自动更新时模态弹窗阻挡退出导致的旧进程滞留，一键更新重启更干脆

---

## 💬 反馈与建议

本仓库为 **Pinemark 官方发布、更新日志与用户反馈门户**。使用中遇到任何 Bug 或有新功能建议，欢迎直接提交 [GitHub Issue](https://github.com/Byron993/Pinemark/issues)！

---

<div align="center">
  <sub>Copyright © 2026 Byron. All rights reserved. Pinemark is commercial software distributed with a 7-day free full-featured trial.</sub>
</div>
