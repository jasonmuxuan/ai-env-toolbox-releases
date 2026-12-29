# 无敌环境 toolBox（AI Env Toolbox）— 官方下载与使用说明

<p align="center">
  <img src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E8%81%94%E7%B3%BB-guoduai01-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="微信号 guoduai01" />
  <a href="https://github.com/jasonmuxuan/ai-env-toolbox-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/jasonmuxuan/ai-env-toolbox-releases?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=for-the-badge&color=2563EB" alt="最新版本" />
  </a>
</p>

> **内置代理内核，无需另装 Clash**。专为 **Claude / Claude Code / ChatGPT / Codex / Gemini / Antigravity / Meta Muse / xAI Grok** 打造的独立网络分流与防封隔离工作台，支持 **macOS / Windows 双端** 与 **应用内自动热更新**。

---

## 💬 联系作者 / 交流与技术支持

> [!IMPORTANT]
> ### 🔥 微信联系 / 进群交流 / 售后支持
> ## 微信号：`guoduai01`（点击右侧复制按钮直接复制）
> 遇到安装、节点配置、防风控体检或新版本使用问题，欢迎扫码或直接添加微信号 **`guoduai01`** 联系！

<div align="center">
  <img src="./assets/wechat-qr.jpg" alt="作者微信二维码（微信号：guoduai01）" width="240" />
  <br />
  <h3>👆 微信扫码添加 · 微信号：<code>guoduai01</code> 👆</h3>
</div>

---

## 一、下载与安装（最新 `v1.7.24`）

前往 **[Releases 最新版本页](https://github.com/jasonmuxuan/ai-env-toolbox-releases/releases/latest)** 下载对应系统安装包：

| 系统 | 下载文件（自动指向最新版） | 安装说明 |
| :--- | :--- | :--- |
| **Windows (x64)** | [AI-Env-Toolbox-windows-x64-setup.exe](https://github.com/jasonmuxuan/ai-env-toolbox-releases/releases/latest/download/AI-Env-Toolbox-windows-x64-setup.exe) | 双击运行安装程序，按提示下一步完成安装即可。 |
| **macOS (Apple Silicon / M 芯片)** | [AI-Env-Toolbox-macos-arm64.zip](https://github.com/jasonmuxuan/ai-env-toolbox-releases/releases/latest/download/AI-Env-Toolbox-macos-arm64.zip) | 解压后将 `无敌环境toolBox.app` 拖入「应用程序」；若提示无法验证开发者，在「系统设置 → 隐私与安全性」点击「仍要打开」。 |

> 已安装旧版本的用户，可直接在软件左侧 **「设置」→「检查更新」** 一键热更新到最新版。

---

## 二、`v1.7.24` 核心更新亮点

- **双端内核级防泄露护盾**：新增 `tun_baseline` 与 `restart_shield` 双端内核级防护、精准 `kill-tcp` 强拆残留直连与零空窗原子切核，大幅降低切线/重启瞬间的出口泄露风险。
- **不开启严格锁线同样 4 招防直连泄露**：补齐双端进程监控、Claude 专属断网查杀与未开严格锁线场景下的防直连加固。
- **Claude 设备审批 hCaptcha 防超时与防分裂**：修复设备审批阶段 hCaptcha 验证超时与出口分裂，补齐 hCaptcha 体检探针及 `ant-device-registry` 深度清理。
- **单实例唤窗与交互优化**：防止重复多开冲突，重复打开图标直接唤醒已有主窗口。
- **延续 `v1.7.20 ~ v1.7.23` 全量能力**：内置专用指纹隔离浏览器 `Fingerprint Chromium 148`、Meta Muse / xAI Grok 独立分流、最多 6 个自定义 AI 客户端槽位、7890 风险端口与 `hosts` 体检。

---

## 三、小白首次使用 4 步上手

打开软件后，按左侧菜单从上到下跟着点这 4 步：

### 第 1 步：导入你的机场 / 住宅订阅
1. 点击左侧菜单 **「节点与订阅」**。
2. 找到 **「多订阅管理」**，输入一个订阅名称，粘贴你的订阅链接（或 Clash 配置）。
3. 点击 **「新增并预览」** → 看到支持的节点数量后，点击 **「确认新增到节点库」**。

### 第 2 步：测速并设一个默认节点
1. 在节点列表点击 **「一键全部测速」**（或对单个节点测速）。
2. 挑一个延迟低、绿色的可用节点，点击 **「设为默认」**。

### 第 3 步：一键连接内置网络
1. 点击左侧菜单 **「网络总览」**。
2. 首次使用保持默认的 **「系统代理（默认）」** 和 **「规则分流」** 即可（按需开启 TUN 或严格锁线）。
3. 点击 **「一键连接」**，等待状态变为 **「已连接」**。

### 第 4 步：给 Claude / AI 工具指定专属线路
1. 点击左侧菜单 **「AI 客户端分流」**。
2. 找到你要用的工具（如 **Claude / Claude Code / ChatGPT / Codex / Gemini / Antigravity / Muse / Grok**），在右侧下拉框为它指定稳定节点（推荐为 Claude 绑定静态住宅 IP 节点）。
   - 想让同一家公司的所有工具走同一条线，可点 **「整家 … 统一应用」**。
3. 点击 **「一键检测全部」**，看到绿色通过后即可打开对应 AI 工具正常使用。

---

## 四、常用进阶功能（按需使用）

* **独立工作区（防关联多开）**：在 **「独立工作区」** 点击「创建窗口」→ 绑定专属节点并点「测试代理」→ 选择平台模板后「创建并打开」，使用内置指纹浏览器隔离环境，互不串号。
* **账号快切与深度指纹清理**：支持保存与一键切换账号，切号时可自动清理 Claude 桌面端与 CLI 残留指纹文件。
* **全面防风控体检**：点 **「诊断与保护」→「一键全面体检」**，检测出口 IP、hCaptcha/Turnstile 连通性、`7890` 风险端口与 `hosts` 篡改。
* **合盖休眠不断连 & 自动热更新**：支持电脑合盖唤醒后自动检测自愈；后续新版本可在软件 **「设置」** 页一键检查更新并自动安装。

---

<div align="center">
  <b>💬 需要帮助、反馈建议或交流防风控配置？添加作者微信：<code>guoduai01</code></b>
</div>
