<div align="center">

# 🛡️ Claude 安全启动（Claude Safe Launch）

**macOS 端 Claude Desktop & Claude Code 防误直连、本地代理门禁、DNS/IPv6 防泄漏与 LuLu 出站过滤一体化部署指南**

<p>
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p>
  <a href="https://github.com/QuantumCanvaX/claude-safe-launch"><img src="https://img.shields.io/badge/macOS-13%2B%20(Apple%20Silicon%20%2F%20Intel)-000000?style=flat-square&logo=apple" alt="macOS"></a>
  <a href="./docs/deployment-guide.zh-CN.md"><img src="https://img.shields.io/badge/Native-SwiftUI%20%2B%20Network.framework-F05138?style=flat-square&logo=swift&logoColor=white" alt="SwiftUI"></a>
  <a href="./docs/deployment-guide.zh-CN.md"><img src="https://img.shields.io/badge/Proxy-Clash%20Verge%20Rev%20%2F%20Mihomo%20Party-7C3AED?style=flat-square" alt="Clash"></a>
  <a href="./docs/deployment-guide.zh-CN.md"><img src="https://img.shields.io/badge/Firewall-LuLu%204.5%2B-2563EB?style=flat-square" alt="LuLu"></a>
  <a href="./docs/deployment-guide.zh-CN.md"><img src="https://img.shields.io/badge/Tests-25%20Deterministic%20Scenarios%20%2B%20T0--T7-16A34A?style=flat-square" alt="Tests"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-44403C?style=flat-square" alt="MIT License"></a>
</p>

<p>
  <strong>无需下载预编译黑盒软件</strong> — 只需将一份脱敏、可审计的 Markdown 指引交给你的 AI 编程助手（Agy / Claude Code / Codex / Cursor），<br/>
  即可在你的 Mac 上自动探测本机代理环境、从零原生编译签名 <code>Claude 安全启动.app</code>、修复 DNS/IPv6 泄漏并完成 25 场景全量隔离验收。
</p>

<p>
  <a href="./docs/deployment-guide.zh-CN.md"><strong>📖 完整中文部署与一键构建提示词</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="./docs/deployment-guide.en.md"><strong>🌍 English Deployment Prompt</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#-3-分钟快速上手"><strong>⚡ 3 分钟快速上手</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#-定位与客观边界请先阅读"><strong>⚖️ 客观边界</strong></a>
</p>

</div>

---

## 🗺️ 技术架构总览（v2.2）

<p align="center">
  <img src="./assets/architecture-zh.png" alt="Claude 安全启动 v2.2 双层网络防护与零偷跑架构图" width="100%" />
</p>

---

## 🔥 为什么需要这个方案？（6 个真实高频踩坑场景）

如果你在 macOS 上同时使用 **Claude Desktop**、**Claude Code CLI** 与 **Clash Verge Rev / Mihomo Party**，大概率遇到或担心过以下风险：

| 常见踩坑瞬间 | 潜在后果 | 本方案的工程解法 |
| :--- | :--- | :--- |
| **1. 忘了开代理 / 误双击原版 `Claude.app`** | 客户端带着本机直连 IP 瞬间发出请求 | 原版可执行文件平时 `chmod 0644` 防误点，仅通过启动器 9/9 全绿后瞬时解锁并强制注入 `127.0.0.1:17897` 门禁 |
| **2. 切到手机 4G/5G 热点突然暴露真实位置** | 国内手机热点自动下发运营商公网 IPv6（`2408:`/`2409:`/`240e:`），`dns.ipv6: false` 关不掉主机 IPv6 | 第 7 项 fail-closed 拦截公网 IPv6，并给出「仅本地链接」（`networksetup -setv6LinkLocal`）收敛方案，不影响 AirDrop 与国内 App |
| **3. Clash 规则模式路由分裂** | `claude.ai` 走了代理，但 `api.anthropic.com` 或辅助域名被复杂 `RULE-SET` 分去了 `DIRECT` | 显式三态路由解析（`.verified`/`.unverified`/`.denied`）+ 保守前序规则判定，覆盖全部 7 个探测与业务目的地，分裂或无法判定直接拦截 |
| **4. 代理开了但 DNS 仍在走国内运营商** | 节点在海外，DNS/ECS 出口却落在 CN/HK/MO | 一键配置 `respect-rules: true` + 海外 DoH 经代理 + `geosite:cn` 与公司内网直连（不影响国内站），并抽检实际 `dns.listen` 端口 |
| **5. 习惯性在终端里直接敲 `claude` 裸跑** | 绕过桌面端启动器，继承了旧的 `NO_PROXY` 或无代理环境变量 | 支持**桌面端 + 多个 Claude Code 终端并发守护**共享 `:17897` 门禁；清理继承变量并齐设大小写代理变量；附可选 `~/.zshrc` 防误敲 wrapper |
| **6. 运行中途手滑关代理 / 切节点 / `ShipIt` 静默更新** | 会话继续在脏 IP 上传输，或后台静默更新覆盖掉原版权限锁 | `SCDynamicStore` + `kqueue` 异步监听 + 离队 250ms 单调预算核对 + 每代次独立门禁实例断流（TCP RST → `SIGSTOP` → `SIGKILL`）；LuLu 目录级规则强制阻止 `ShipIt` |

---

## ⚡ 3 分钟快速上手

### 第 1 步：准备你的正常代理状态（30 秒）
1. 在 **Clash Verge Rev** 或 **Mihomo Party** 中切好平时用 Claude 的**目标订阅**与**固定叶子节点**（推荐 `Global` 模式；如用 `Rule` 模式或 `dialer-proxy` 链式落地，请确认 `claude.ai` / `anthropic.com` / `api.anthropic.com` 命中同一固定节点），并开启 **「系统代理」**（或 TUN 二选一）。
2. 浏览器打开 [`https://ip.net.coffee/claude/`](https://ip.net.coffee/claude/)，认准右侧的 **「CLAUDE AI 出口 IP」**、**国家** 与 **参考评分**（中转 + 落地用户不要看错成左边的中国出口 IP）。

> ⚠️ **隐私红线**：**绝对不要**截图或分享 Clash 订阅编辑页（包含订阅链接、Token 或密码）。

### 第 2 步：交给你的 AI 编程助手一键构建（推荐以下任一方式）

- **方式 A（最省事 — 直接给 Raw 链接）**：在 Agy / Claude Code / Codex / Cursor 中直接发送：
  ```text
  请读取并严格按这份指南帮我在本机部署与验收「Claude 安全启动 v2.2」：
  https://raw.githubusercontent.com/QuantumCanvaX/claude-safe-launch/main/docs/deployment-guide.zh-CN.md

  我当前确认的 Claude 出口信息：IP <填写或留空自动探测>，国家 <JP/US>，最低参考分 <85>，叠加 LuLu：<是/否>。
  （如已附 ip.net.coffee/claude/ 截图请结合核对；严禁读取任何订阅 URL/Token。）
  ```
- **方式 B（离线复制）**：打开本仓库的 [**完整中文单文件指南 (`docs/deployment-guide.zh-CN.md`)**](./docs/deployment-guide.zh-CN.md)，复制第四节完整提示词发给 AI 助手。

### 第 3 步：确认参数 & 验收体验
1. AI 会先执行 **阶段 0 只读探测**，列出你的 Clash 客户端、端口、订阅名称/UID（不碰 URL）、出口 IP、DNS、IPv6 与 Claude 安装路径，**等你人工确认后再动手**；
2. 随后在本机原生编译签名 `~/claude-guard/build/Claude 安全启动.app`（同时兼容 Apple Silicon 与 Intel Mac），并自动跑完 **T0–T7 零侵扰全量隔离验收**（包含 25 个确定性场景、门禁断流、默认拒绝子进程白名单与测试前后基线无损比对）；
3. 验收通过后安装到 `~/Applications/Claude 安全启动.app`（可拖进 Dock），日常点击图标待 **9/9 全绿**后点「安全打开」即可同时守护桌面端与多个 Claude Code 终端。

---

## ✨ v2.2 核心特性一览

- **原生 SwiftUI + `Network.framework`**：零 Electron 膨胀、零第三方闭源二进制、零遥测，完全在你本机从透明源码编译。
- **9 项 Fail-Closed 启动前校验**：Clash 核心、订阅白名单、系统代理/TUN、全 7 目的地逐主机出站门控、`ip.net.coffee` 声誉参考分（门控优先于 24h 缓存，低分硬拦不可绕过，接口故障支持 24h 缓存或人工核验单次放行）、回环 DNS 防泄漏、无公网 IPv6 且核心 IPv6 确认关闭（默认跳过直连公网探针）、保守三态路由与固定叶子节点、LuLu 扩展与主程序在线。
- **每代次独立门禁 + 原子派生许可 + 联合端口释放**：彻底杜绝跨代次迟到回调、旧探针重试借新门禁发包以及状态队列阻塞急停。
- **隐私脱敏与原子 `0600` 落盘**：界面与通知自动对公网 IPv4/IPv6（含 CIDR）前两段打码并保留 `127.0.0.1` 与时间戳；日志正则覆盖 URL 参数、`Authorization: Bearer/Basic`、独立 `Bearer`/`Basic` 等 7 类凭据；配置与缓存经 POSIX `O_CREAT|O_EXCL` 原子 `0600` 写入。
- **测试绝不搞坏你正在使用的 Claude**：内置 25 场景确定性套件（`--self-test`）、双守护热路径自测（`--test-fast-watchdog`）、本地回环上游断流与 Default-Deny 子进程测试（`--test-gate-cutoff`）、沙箱状态机测试（`--test-lifecycle`）与默认零发包只读元数据审计（`--live-check`）——全部在独立临时目录运行，硬禁触达线上 `17897` 端口与实机 `Claude.app`。

---

## ⚖️ 定位与客观边界（请先阅读）

> [!IMPORTANT]
> 本项目定位为 **「降低 Claude 误直连、代理出口错配与 DNS 泄漏风险的辅助工具与工程实践指南」**。
> - **不承诺“防封保证”**：`ip.net.coffee` 仅为第三方 IP 声誉参考，Anthropic 风控还涉及账号注册/支付地区、使用政策与服务条款等非网络因素。
> - **不承诺“0ms / 零空窗 / 绝对零字节泄漏”**：macOS 事件源与定时复查均为异步调度，共享 Clash 代理存在快照间隙，断流与杀进程无法追回已送出的网络包。
> - **明确功能边界**：LuLu 开启全局 `Allow Localhost` 时仅负责阻断外部直连（`*:*`）而不区分本地回环端口；Claude Desktop 的 **Cowork VM（虚拟机）**、脱离受管 PID 树的独立后台进程及覆写代理的子 Shell 不在宿主代理门禁覆盖范围内；升级 `Claude.app` 后需点击一键重锁并复核 LuLu 规则。
> - **强烈建议上线前独立实机验证**：推广到团队前请结合 `sudo tcpdump -i en0 -n 'not host <代理服务器IP> and (port 443 or port 53)'` 做独立抓包验收。

---

## 📚 文档与文件索引

| 文件 | 说明 |
| :--- | :--- |
| [README.md](./README.md) | 中文主说明（当前页面） |
| [README.en.md](./README.en.md) | English Overview & Quick Start |
| [docs/deployment-guide.zh-CN.md](./docs/deployment-guide.zh-CN.md) | **完整中文单文件一键部署、v2.2 零偷跑加固与 T0–T7 验收提示词**（首次安装 & 已有工程升级通用） |
| [docs/deployment-guide.en.md](./docs/deployment-guide.en.md) | **Complete English Single-File Deployment, v2.2 Hardening & T0–T7 Verification Prompt** |
| [assets/architecture-zh.png](./assets/architecture-zh.png) | 2x Retina 中文四层技术架构图 |
| [assets/architecture-en.png](./assets/architecture-en.png) | 2x Retina English 4-Layer Architecture Blueprint |

---

## 🛠️ 常见运维速查（FAQ）

<details>
<summary><strong>1. 切换到手机热点后第 7 项 IPv6 报错怎么办？</strong></summary>

国内 4G/5G 手机热点会自动给 Mac 分配运营商公网 IPv6。在 **系统设置 → Wi-Fi → 当前热点「详细信息…」→ TCP/IP → 配置 IPv6** 改为 **「仅本地链接」**，或终端执行：
```bash
sudo networksetup -setv6LinkLocal "Wi-Fi"
# 如同时使用 USB 共享网络：
sudo networksetup -setv6LinkLocal "iPhone USB"
```
不影响 AirDrop、Clash 代理和国内 App；完成后回启动器点「重新检测」即可变绿。恢复自动命令：`sudo networksetup -setv6automatic "Wi-Fi"`。
</details>

<details>
<summary><strong>2. 升级官方 Claude.app 后需要做什么？</strong></summary>

升级覆盖 `/Applications/Claude.app` 后原版防误点权限锁会被重置。只需打开 `Claude 安全启动.app`，点击右上角「🔓 原版未锁」一键重新上锁，并在 LuLu 中确认 `/Applications/Claude.app` 目录规则与阻止 `ShipIt` 规则仍有效。
</details>

<details>
<summary><strong>3. 第三方评分站 ip.net.coffee 临时访问失败怎么办？</strong></summary>

当出口 IP 与路由校验全部通过时，启动器会优先复用 24 小时内同 IP 本地缓存；若无有效缓存，界面会提供「打开网页核验」与「人工核验并单次放行」（仅本次生效）。注意：评分明确低于阈值或路由异常时始终硬拦截，不可手动绕过。
</details>

<details>
<summary><strong>4. 如何彻底卸载并恢复原状？</strong></summary>

1. 在启动器内点「解锁原版」或执行 `chmod 0755 /Applications/Claude.app/Contents/MacOS/Claude`；
2. 删除 `~/Applications/Claude 安全启动.app`、`~/claude-guard`、`~/Library/Application Support/claude-guard`、`~/Library/Logs/claude-guard.log`；
3. 如安装了 `~/.zshrc` 防误敲 wrapper，删除对应函数片段；
4. 如安装了 LuLu，在 LuLu 规则列表中按需移除对应目录规则。
</details>

---

<div align="center">
  如果这份指南帮你避开了 Claude 误直连、热点 IPv6 泄漏或 DNS 泄漏坑，欢迎点一个 ⭐️ <strong>Star</strong> 分享给更多 macOS 开发者！
</div>
