# Claude 安全启动 v2.2 — 单文件一键部署、零偷跑加固与全量隔离验收指南

> **极简用法**：你只需把**这一份 `.md` 文件**转发给同事，**不需要附带任何压缩包或源码目录**。  
> 无论同事是**首次从零安装**，还是**已有旧版 `~/claude-guard` 工程需要加固升级**，只需把本文件（首次部署附带一张 `https://ip.net.coffee/claude/` 截图）直接交给自己的 AI 编程助手（如 Agy / Claude Code / Codex），即可在本机自动探测环境、构建或升级原生 `Claude 安全启动.app`、按需修复 DNS/IPv6、核对 LuLu 防火墙并跑完 **T0–T7 零侵扰全量隔离验收**。

---

## 一、定位与客观边界（部署前请先阅读）

- **真实定位**：本方案是一套 **macOS 端降低 Claude 误直连、代理出口错配与 DNS 泄漏风险的辅助启动检查 + 本地代理门禁 + 系统防火墙联动工具**。它**不构成“防封保证”**，也**不承诺“0ms / 零空窗 / 绝对零字节泄漏”**。
- **需要明确知晓的 6 条客观边界**：
  1. **第三方参考分 ≠ 官方风控结论**：`ip.net.coffee` 仅为第三方 IP 声誉参考；Anthropic 账号受限还涉及使用政策、服务条款、账号注册与支付地区等因素，网络出口检查无法覆盖这些维度。
  2. **异步事件与共享代理快照间隙**：`SCDynamicStore` / `kqueue` / GCD 均为异步调度，配合脱离状态队列的 250ms 控制器复查与 15s 远程出口复查，可在异常后快速切断本地门禁并终止受管进程，但**无法追回已送入代理或外网的数据包**，且共享 Clash 代理在两次快照检查之间仍存在异步窗口。
  3. **第 7 项默认跳过直连公网 IPv6 探针**：为避免任何未经代理的直连公网发包，默认仅核验本机 `ifconfig` 无公网 IPv6 且 Clash 核心 `ipv6 == false`（`nil` 严格按失败拦截），并明示「直连探针默认跳过/未验证」。
  4. **LuLu `Allow Localhost` 与系统扩展边界**：LuLu 开启全局「允许本地回环（Allow Localhost）」会在应用规则匹配前放行 `127.0.0.1`（此时 LuLu 的核心职责是**拦死一切外部直连 `*:*`**，不能用于区分 `17897` 与 `7897`）；另外 Apple Network Extension 本身不覆盖全部底层系统流量。
  5. **Cowork VM 与脱管子进程边界**：如果你使用 Claude Desktop 的 **Cowork 虚拟机（VM）**，虚拟机内部流量**不走**本套宿主代理门禁链路；脱离受管 PID 树的独立后台进程（如独立 daemon/MCP），以及被 `~/.zshrc` 覆写代理环境变量的子 Shell，也不在本层强约束范围内。
  6. **`chmod` 锁仅为防误点措施**：升级覆盖 `/Applications/Claude.app` 后执行权限会被重置，需要重新上锁并复验 LuLu 规则。

---

## 二、四层技术架构一览

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 0 · 客户端受管层（支持桌面端 + 多个 Claude Code 终端并发守护）              │
│  · Claude.app：平时 chmod 0644 防误点，启动瞬间解锁并强制注入 :17897 代理        │
│  · Claude CLI：多项目终端共用 :17897，受管 PID 集合追踪，支持单会话/批量关闭      │
│  · 可选 ~/.zshrc 防误敲 wrapper：拦截习惯性直接敲 `claude` 裸跑                 │
└───────────────────────────────────────┬──────────────────────────────────────┘
                                        │ 强制经本地门禁
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 1 · Claude 安全启动.app（原生 SwiftUI + Network.framework 门禁）         │
│  · 启动前 9 项 Fail-Closed 校验 + 显式三态路由与全 7 目的地逐主机出站门控        │
│  · 每代次独立门禁 127.0.0.1:17897（独占绑定 + 原子派生许可 + 联合端口释放屏障）  │
│  · 非阻塞状态队列 + 离队回收队列 + 独立守护 I/O 队列（单调时钟共享预算防阻塞）    │
│  · 异常切断链：① 立刻拒流(TCP RST) → ② SIGSTOP 冻结 → ③ SIGKILL → ④ 标红通知    │
└───────────────────────────────────────┬──────────────────────────────────────┘
                                        │ 出站规则过滤
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 2 · LuLu 4.5+ 开源防火墙（可选叠加，macOS Network Extension）             │
│  · 目录级规则覆盖 Claude.app / claude-code / CLI 版本目录，强制阻止 ShipIt      │
│  · 双条规则：Allow 127.0.0.1:17897  +  Block *:*（封死一切外部直连）            │
└───────────────────────────────────────┬──────────────────────────────────────┘
                                        │ 代理上游出口
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 3 · Clash（Verge Rev / Mihomo Party）路由约束与固定干净出口              │
│  · 推荐 Global + 固定节点；兼容 Rule 保守前序规则判定与合法 dialer-proxy 落地   │
│  · DNS 防泄漏分流（海外 DoH 经代理，geosite:cn 与内网直连，拦截 CN/HK/MO 出口） │
│  · 主机 Wi-Fi / iPhone USB 设「仅本地链接」，防止切手机热点分配国内公网 IPv6     │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 三、同事操作前的 2 步准备（1 分钟）

在把下面的提示词交给 AI 助手之前，先做好这两步（如果只是加固已有 `~/claude-guard` 工程，可直接跳到第四节）：

1. **把 Clash 切到你平时使用 Claude 的状态**：
   - 选中你的**目标订阅**和**固定叶子节点**（推荐 `Global` 全局模式；若用 `Rule` 模式或 `dialer-proxy` 链式落地，请确认 `claude.ai`、`anthropic.com`、`api.anthropic.com` 命中同一个固定落地节点，不要使用自动测速 / 负载均衡分组）；
   - 开启 **「系统代理」**（或 **「虚拟网卡 / TUN」** 二选一，日常建议仅开启「系统代理」）。
2. **用浏览器打开 `https://ip.net.coffee/claude/`**：
   - 认准右侧卡片显示的 **「CLAUDE AI 出口 IP」**、**国家/地区** 与 **参考评分**（中转 + 静态落地架构不要看错成左边的中国出口 IP 或中间的 Cloudflare 出口 IP）；
   - 把该页面截图（或直接复制 IP / 国家 / 分数文字）连同下面整段提示词一起发给 AI 助手。

> ⚠️ **隐私红线**：**绝对不要**把 Clash 订阅编辑页（包含订阅链接、Token、密码）截图或发给任何人；AI 在探测阶段也严格禁止读取订阅 URL 字段。

---

## 四、发给 AI 助手的一键部署、加固与验收提示词（直接全文复制）

> 将下面整个代码块发给你的 AI 助手（首次安装请附带 `https://ip.net.coffee/claude/` 截图或填写占位信息；若已有 `~/claude-guard` 只需加固升级，将「部署模式」改为「已有工程加固升级」即可）：

```text
请帮我在当前这台 macOS 电脑上，端到端完成「Claude 安全启动 v2.2」双层网络防护与多会话代理门禁方案的部署/加固与全量隔离验收。

我的基本信息如下（如已附 ip.net.coffee/claude/ 截图，请结合截图核对；已有配置时留空则沿用现网只读配置）：
- 部署模式：<首次从零安装 / 已有 ~/claude-guard 工程加固升级，默认由你自动判断>
- 预期 Claude 出口 IP：<填写或留空由阶段 0 自动探测后让我确认>
- 预期出口国家代码：<如 JP / US / SG，留空由阶段 0 探测>
- 最低声誉参考分阈值：<如 85，留空按实测分数向下取整建议>
- 是否需要叠加 LuLu 防火墙：<是 / 否，默认推荐 是>

⚠️ 全局零偷跑与零破坏红线（全程绝对遵守）：
1. **绝不干扰正在运行的 Claude、Clash、LuLu 与账号环境**：
   - 严禁拉起、扫描清理或发信号给真实 `/Applications/Claude.app/` 进程，严禁在测试中修改 `/Applications/Claude.app/Contents/MacOS/Claude` 的权限；
   - 严禁在测试中绑定、监听或连接线上门禁端口 `127.0.0.1:17897`；
   - 只要检测到 `~/Applications/Claude 安全启动.app` 或 `/Applications/Claude.app` 正在运行，**严禁热覆盖 `~/Applications/Claude 安全启动.app`**（只在 `~/claude-guard/build/` 编译与验收，待我主动关闭旧实例后再择机替换）；
   - 严禁写入用户 `~/Library/` 任何线上状态文件进行测试（所有测试与只读审计均切换到当次独立 `0700` 临时目录）。
2. **零个人硬编码与零凭据泄漏**：
   - 严禁读取、打印、记录或硬编码任何 Clash 订阅 URL、Token、Password、UUID、Secret 或个人用户名/IP；源码与二进制必须 0 个人硬编码；
   - 个人配置与日志仅落盘于本机 `~/Library/Application Support/claude-guard/config.json` 与 `~/Library/Logs/claude-guard.log`（均通过原子 `0600` 写盘）。
3. **诚实技术边界与跨芯片兼容**：
   - 严禁夸大为“防封保证”“0ms”“<1ms”“零空窗”“0字节偷跑”“内核物理丢弃一切流量”；
   - 兼容 Apple Silicon（arm64）与 Intel（x86_64）Mac，直接用 Xcode Command Line Tools 的 `swiftc` 编译与 ad-hoc 签名；
   - **Swift 6 CLI 硬约束**：命令行 `swiftc` 无 `SwiftUIMacros` 插件，全工程**严禁使用 `@State`**，全部改用 `@ObservedObject` + `ObservableObject` + `@Published`。
4. **先探后改**：阶段 0 只做只读探测，汇总向我确认参数后再进入阶段 1～5；修改任何 Clash 配置前必须先备份，严禁修改原始订阅 YAML 文件。

======================================================================
阶段 0：只读环境探测（首次安装必做；已有工程升级仅做轻量核对）
======================================================================
请只读检测并向我汇报以下信息（不要发任何直连公网 IPv6 探针，不要在未确认 Clash 路由前发外网请求）：
1. 系统与工具链：macOS 版本、CPU 架构（`uname -m`）、`swiftc --version`；检查 `~/claude-guard` 是否已存在及当前是否已有运行中的 `Claude 安全启动.app` / `Claude.app`。
2. 旧守护排查：检查是否装有旧版第三方守护（如 `ClaudeSafetyGuard`）或 `/Applications/Claude.app/Contents/MacOS/Claude` 权限状态。
3. Clash 环境探测（兼容 Clash Verge Rev 与 Mihomo Party）：
   - 客户端类型、配置目录、核心进程名与 PID（必须用 `ps -axww -o pid=,args=` 防 80 列截断）；
   - 本地代理端口（`mixed-port` / `port`）、外部控制接口（Unix Socket 或仅限回环的 TCP 地址，禁止输出 `secret` 原文）、`dns.enable` 及实际 `dns.listen`（验证为回环地址且端口 `!= 17897`）；
   - 当前激活订阅的 `uid` 与 `name`（**严禁读取 `url:` 行**）；
   - 当前代理模式（`global` / `rule`），以及 `claude.ai`、`anthropic.com`、`api.anthropic.com` 实际命中的策略组、固定叶子节点与 `dialer-proxy` 链路。
4. 仅在确认 Clash 核心运行且路由未处于 `direct` / 未知状态、且为首次部署需要探测时，经 Clash 本地代理端口核验：
   - `https://claude.ai/cdn-cgi/trace` 与 `https://anthropic.com/cdn-cgi/trace` 的出口 IP 与国家（对 Hysteria2/TLS 瞬时错误码 `6,7,16,18,22,28,35,52,55,56,92` 自动重试）；
   - `https://api.anthropic.com/v1/messages` 经代理连通性（2xx–4xx 均视为网络层可达）；
   - `https://ip.net.coffee/api/iprisk/<实测IP>` 参考分；
   - 使用 Clash 实际回环 `dns.listen` 端口执行 `dig -p <port> @<host> TXT whoami.ds.akahelp.net` 与 `o-o.myaddr.l.google.com`，检查 DNS/ECS 是否落在中国大陆（CN）、香港（HK）或澳门（MO）；
   - 只读检查 `ifconfig` 是否存在公网 IPv6 地址（不发起直连 `curl -6`）。
5. 本机全部 Claude 安装路径与 Shell 排查：
   - `/Applications/Claude.app`、`~/Library/Application Support/Claude/claude-code`、终端 `claude` 路径（`~/.local/share/claude/versions` / Homebrew / npm / nvm）及 VS Code / Cursor 的 Claude 插件路径；
   - 检查 `~/.zshrc` / `~/.zprofile` 是否硬编码了代理或 `NO_PROXY` 变量。

汇总结果后向我确认：目标出口 IP、国家、最低参考分、订阅名称/UID、`requireGlobalMode`（默认 true）、`requireLuLu`、是否修复 DNS 以及是否把 Wi-Fi / iPhone USB 的 IPv6 设为「仅本地链接」。确认后继续阶段 1～5。

======================================================================
阶段 1：DNS 防泄漏分流与主机 IPv6 收敛（按需执行）
======================================================================
1. 若阶段 0 发现 Clash DNS 出口落在 CN / HK / MO 且我同意修复：
   - 先备份原 `dns_config.yaml` 与 `Script.js`（或对应覆写文件），**严禁修改原始订阅文件**；
   - 配置 Clash DNS：`respect-rules: true`、`dns.ipv6: false`；`default-nameserver` 用国内纯 IP（如 `223.5.5.5`、`119.29.29.29`）；`proxy-server-nameserver` 与 `direct-nameserver` 用国内 DoH；`nameserver` 用海外 DoH（`https://1.1.1.1/dns-query`、`https://8.8.8.8/dns-query`）；`nameserver-policy` 让 `geosite:cn` 走 `#DIRECT`，局域网与公司内网域名走 `system` 并加入 `fake-ip-filter`（不影响国内站与内网）；
   - 用 Mihomo `-t` 校验并重载后，用实际 `dns.listen` 端口复测确认无 CN/HK/MO 泄漏且国内站正常。
2. **主机 IPv6 收敛（强烈推荐，防止切手机热点后分配国内公网 IPv6）**：
   - 说明 `dns.ipv6: false` 不会关闭主机 IPv6；国内 4G/5G 手机热点会自动给 Mac 分配运营商公网 IPv6（如 `2408:`/`2409:`/`240e:`），导致第 7 项拦截；
   - 征得我同意后，指导我执行 `sudo networksetup -setv6LinkLocal "Wi-Fi"`（若 `networksetup -listallnetworkservices` 含 `iPhone USB` 则同步执行 `sudo networksetup -setv6LinkLocal "iPhone USB"`），或在「系统设置 → Wi-Fi → 详细信息 → TCP/IP → 配置 IPv6」改为 **「仅本地链接」**（彻底去掉公网 IPv6，同时保留 `fe80::` 局域网发现，不影响 AirDrop / Clash / 国内 App；恢复自动命令为 `sudo networksetup -setv6automatic "Wi-Fi"`）。

======================================================================
阶段 2：构建或升级原生 SwiftUI `Claude 安全启动.app`（v2.2 零偷跑加固全规范）
======================================================================
在 `~/claude-guard/` 下构建或升级以下 9 个 Swift 源码文件与 `build.sh`（使用 `swiftc -O -parse-as-library` 链接 `AppKit`、`SwiftUI`、`Foundation`、`Network`、`SystemConfiguration`、`UserNotifications`，生成 `~/claude-guard/build/Claude 安全启动.app` 并执行 `codesign --force --deep --sign -`）：

【7 条底层实现硬约束】
1. 严禁使用 `@State` 宏，统一 `@ObservedObject` / `ObservableObject` / `@Published`。
2. 进程检查一律 `ps -axww -o pid=,args=`（绝不用会 80 列截断的 `ps -axo`）。
3. Clash 控制口原生 POSIX 请求发 `HTTP/1.0` + chunked 兼容，且走非阻塞 `O_NONBLOCK` + 单调时钟 `MonotonicDeadline`（覆盖 `connect`/`send`/`recv` 与 4MB 上限）；拒绝向非回环主机发送控制器 `secret`。
4. 经代理 `curl` 对瞬时错误码 `6,7,16,18,22,28,35,52,55,56,92` 自动重试，`connect-timeout 8`、`max-time 12`、`maxLatencyMs = 6000`。
5. 启动 `Claude.app` 仅注入 `--proxy-server=http://127.0.0.1:17897`，**严禁**使用 `--proxy-bypass-list=<-loopback>`（会破坏本地 OAuth 回调与本地 MCP 服务）。
6. 拉起桌面端或终端前先清除继承的 `NO_PROXY`/`no_proxy`，同时齐设大小写 `HTTP_PROXY`/`http_proxy`/`HTTPS_PROXY`/`https_proxy`/`ALL_PROXY`/`all_proxy` + `NODE_USE_ENV_PROXY=1`。
7. 原生 UI 规范：透明一体化无重复标题栏（`.fullSizeContentView` + `titleVisibility = .hidden` + `titlebarAppearsTransparent = true`，尺寸约 `680 × 815` 完整展示 9 项不截断）；图标优先复用 `/Applications/Claude.app/Contents/Resources/` 官方图标（无桌面端时生成暖陶土色星芒 `AppIcon.icns`）；顶部栏仅留图标 + 「Claude 安全启动」+ 适当加大的「🔒 原版已锁定 / 📄 日志 / ⚙️ 设置」按钮（不堆砌多余 Clash/端口/IP 文本）；所有界面与通知对公网 IPv4/IPv6 前两段打码，保留 `127.0.0.1` 与时间戳不打码。

【逐文件核心架构与加固设计（9 个文件）】

1. **`Sources/Models.swift`**：
   - **`GuardPaths` + 写保护 + `SecureFileWriter.writeAtomic0600`**：支持 `.live` 与 `makeIsolatedTempRun(runId:)`（`0700` 临时目录并登记当次 `runTempDirURL`）；测试/只读模式下对 `GuardPaths.live` 启用写保护；`GuardConfig.load(from:)` 支持只读加载；`GuardConfig` 新增 `enableDirectIPv6Probe: Bool = false`；`SecureFileWriter.writeAtomic0600` 用同目录 POSIX `open(..., O_WRONLY|O_CREAT|O_EXCL, 0o600)` + 写完 + `fsync` + `fstat` 校验 `0600` + 原子 `rename`（失败 `unlink` 并 `throw`，绝不 `try?` 吞错）。
   - **显式三态路由与合法 Swift 决策枚举**（禁止 `Result<..., String>`）：
     * `RouteResolutionStatus`：`.verified(group:leafNode:leafType:dialerProxy:)` / `.unverified(reason:)` / `.denied(reason:)`
     * `OutboundGateDecision`：`.allowed(leafNode:)` / `.blocked(reason:)`
     * `DestinationGateDecision`：`.allowed(host:leafNode:)` / `.blocked(host:reason:)`
     * `ClashEnvironment` 含 `businessRouteStatus`、`destinationRoutes: [String: RouteResolutionStatus]`、`unsafeEndpointReason`、`controllerVerifiedLocal`。
   - **三层策略与租约 `GuardRuntime` / `NetworkAccessPolicy` / `PortReleaseLease`**：
     * 策略模式：`.live`、`.localMetadataOnly`、`.strictLoopbackAllowlist`（线程安全 `NSLock`）；
     * 拆分监听授权（仅 `.mockTestServer` 可绑 `127.0.0.1:0` 取得端口后校验 `!= 17897` 再 `publishConnectTarget(port:proto:)` 并持续持有；门禁走 `acquireOneTimeGateBind` 禁 `17897` 且校验无未释放租约）、连接授权（`validateConnect(host:port:proto:kind:)` / `validateUnixSocket`）与子进程授权（不可变 `AuthorizedSubprocessRequest`，仅由 3 类受控工厂签发）；
     * `PortReleaseLease(ownerEpoch:gateInstanceId:listenerReleased:probesDrained:)` 按 `(ownerEpoch, gateInstanceId)` 精确匹配释放，防止旧回调误清后继租约。
   - **`EpochCancellationToken`（`NSCondition` 原子派生许可状态机）**：
     * 状态 `.reservedPendingSpawn` / `.cancelledBeforeSpawn` / `.running(owner)` / `.exitedAndReaped`；
     * `executeSpawnIfPermitted` 在持有同一 `NSCondition` 锁期间原子完成「终检 `!isRevoked && .reservedPendingSpawn` → `proc.run()` → 登记 `.running(owner)`」，消除校验与启动登记交错；
     * `interruptibleWait(milliseconds:)` 可被 `revoke()` `broadcast()` 立即唤醒；非阻塞 `revoke() -> [SandboxChildOwner]`；离队 `waitUntilAllPermitsDrained(timeoutMs:) -> Bool`。
   - **`IPMasker`**：剥离 `/prefix`（如 `/48`）与 `%zone`（如 `%en0`）后经 `inet_pton(AF_INET6)` 校验真实 IPv6 打码拼回后缀，保留 `127.0.0.1`/RFC1918/`::1`/`fe80::`/`fc00::/7` 与时间戳（如 `12:18:24`）。
   - **`LaunchGatePolicy`**（GUI 与测试共享：`allPassed`、`canSafeLaunch`、`applyManualScoreOverride`）、线程安全 **`OutboundAttemptRecorder`**（按 `(host, kind)` 记录）与全量可注入 **`CheckDependencies`**。

2. **`Sources/Logger.swift`**：
   - 3 条脱敏正则（确保 `Authorization: Bearer/Basic`、独立 `Bearer`/`Basic`、URL query `?token=`、`password=`、`api_key=`、`secret=`、`cookie=`、`uuid=` 均零明文残留）：
     1. `(#"(https?://[^\s"'<>?]+)\?[^\s"'<>]+"#, "$1?***REDACTED***")`
     2. `(#"(?i)(authorization\s*[:=]\s*(?:bearer|basic)\s+|\b(?:bearer|basic)\s+)[^\s,;\"'\}]{3,}"#, "$1***REDACTED***")`
     3. `(#"(?i)(token|secret|password|uuid|authorization|api[_-]?key|cookie)\s*[:=]\s*[^\s,;\"'\}]{3,}"#, "$1=***REDACTED***")`
   - 动态读取 `GuardPaths.current.logURL`（遵守写保护），POSIX `open(..., O_WRONLY|O_CREAT|O_APPEND, 0o600)` 写盘，提供 `flush()`。

3. **`Sources/ShellHelper.swift` & `Sources/ClashDetector.swift`**：
   - **`ShellHelper.swift`**：
     * 抽离可注入 `processLauncher` 桩；
     * 在 `.strictLoopbackAllowlist` 与 `.localMetadataOnly` 下，`run()` 实施 **严格默认拒绝（Default-Deny）**：仅放行 3 类不可变 `AuthorizedSubprocessRequest`——(A) 固定只读本机元数据精确白名单（`/bin/ps` 固定只读参数、`/sbin/ifconfig` 无参、`/usr/sbin/scutil --proxy`、`/usr/bin/systemextensionsctl list`，禁止一切解释器与脚本）；(B) 仅 `.strictLoopbackAllowlist` 下的窄范围回环沙箱测试客户端；(C) 仅 `.strictLoopbackAllowlist` 下的受权回环网络探针（`AuthorizedCurlProxyRequest`/`AuthorizedDigRequest`）——并在派生前**二次核对 `executable`、`arguments` 与 `expectedEndpoint` 一致**，任何未知程序、解释器（`/bin/zsh`/`python3`/`env`/`osascript`）或参数篡改均直接拒接（`exitCode = -3`，**0 子进程创建**）；
     * 提供受控网络入口：`probeHTTPStatusViaProxy`、`curlViaProxy`（接入 `EpochCancellationToken` 原子许可与可唤醒重试）、`digQuery(host:port:proto:recordType:domain:timeoutSeconds:)`、`probeDirectIPv6Literal`；
     * `MonotonicDeadline`（`uptimeNanoseconds`）+ `O_NONBLOCK` 覆盖 `connect`/`send`/`recv` + 4MB 上限，支持跨 `/configs`+`/proxies`+`/rules` 共享单次预算。
   - **`ClashDetector.swift`**：
     * `.localMetadataOnly` 零网络建连并核验代理/DNS/控制器回环与非 `17897` 合规性；
     * 保守规则匹配 `matchClashRuleTarget`（`.matched` / `.indeterminate` / `.noMatch`）：遇 `RULE-SET`/`GEOSITE`/`GEOIP`/`DOMAIN-REGEX`/`IP-CIDR`/`PROCESS-NAME`/`AND`/`OR`/`NOT` 等无法静态判定的前序规则立即返回 `.indeterminate` → `.unverified`（绝不跳过直达 `MATCH`）；
     * `resolveEffectiveRoute` 杜绝 Rule 回退 `GLOBAL`、单域名放行、代理组循环与 `/proxies` 缺失映射，**显式填充全部 7 个目的地**（`claude.ai`、`anthropic.com`、`api.anthropic.com`、`ipinfo.io`、`ip.net.coffee`、`ip-api.com`、`ipwho.is`）到 `env.destinationRoutes`。

4. **`Sources/LocalGateProxy.swift`**：
   - 每代次独立实例：`ownerEpoch`、`gateInstanceId`、`isCommittedAndActive(expectedEpoch:expectedInstanceId:)`；
   - 监听提交门控：`armedButNotCommitted` → `ProcessGuard` 验代次后调用 `commitAcceptance(expectedEpoch:)` 才允许接流并 `publishGateListener`；绑前与 `.ready` 回调内复查 `guard !isCancelled`（取消后迟到回调仅销毁自身监听器，不置 `isOpen`、不发授权）；
   - 移除 `allowLocalEndpointReuse = true` 改为内核独占绑定；`openGate`/`openEphemeralGate` 与 `handleIncoming` 双重校验 `validateConnect(..., kind: .gateUpstream)`，使用可注入 `upstreamConnectorFactory` 并记录 `handleIncomingDeniedCount`；
   - 非阻塞两段式关闭：
     * `initiateImmediateCutoff(waitForProbes:) -> GateCutoffHandle`（微秒级非阻塞：置取消、登记 `PortReleaseLease`、先对全部 `pairs` 发 `forceCancel()` 再 `oldListener.cancel()`、保留旧实例独占 `.cancelled` 回调按 `(ownerEpoch, gateInstanceId)` 调用 `completeListenerRelease` 并触发 `cancelSem`、调用 `onSlamShutHook?()`）；
     * `GateCutoffHandle.waitForListenerCancelled(timeoutMs:)`（仅在状态队列外等待）。

5. **`Sources/CheckEngine.swift` & `Sources/ContentView.swift`**：
   - **`OutboundGateEvaluator`**（合法 Swift 枚举）：`evaluateBusinessRoute` 与 `evaluateDestinationRoute`（严格查 `env.destinationRoutes[host]`，缺失即 `.blocked`）；
   - **启动前 9 项 Fail-Closed 检查（全绿才可点「安全打开」）**：
     1. Clash 代理核心进程存活（`verge-mihomo` / `mihomo` / `clash-meta`）；
     2. 当前订阅 UID/名称匹配 `config.json`；
     3. 系统代理或 TUN 已开启（二选一）；
     4. 出口 IP 与国家严格匹配（`claude.ai`、`anthropic.com`、`api.anthropic.com` 与辅助 `ipinfo.io` 均在每次请求前按各自 `host` 过门控；`api.anthropic.com` 走 `probeHTTPStatusViaProxy`）；
     5. `ip.net.coffee` 声誉参考分达标（**先过 `evaluateDestinationRoute("ip.net.coffee")` 再查 `loadValidScoreCache`**；评分低硬拦不可放行；接口故障优先 24h 同 IP 缓存，无缓存且 `#4` 通过时才允许界面单次人工确认放行）；
     6. Clash 实际回环 `dns.listen` 抽检（走 `digQuery`，拦截 CN/HK/MO；外部归属回退链 `ip-api.com` → `ipinfo.io` → `ipwho.is` 每次尝试前逐主机过门控）；
     7. 本机 `ifconfig` 无公网 IPv6 且严格确认 `env.coreIPv6 == false`（`nil` 必拒）；默认 `enableDirectIPv6Probe == false` 跳过直连公网探针并诚实标注 `"无公网 IPv6 · 核心 IPv6=false · 直连探针跳过"`；
     8. 路由与固定节点核验（兼容 Global / Rule 与合法 `dialer-proxy` 链式落地，拦截 `.unverified`/`.denied`）；
     9. LuLu 扩展（`systemextensionsctl list`）与主程序在线（设置页 `requireLuLu` 可按需开关，诚实标注非 root 无法读取内部禁用开关与规则表）。
   - `runFastLocalWatchdog` 共用 `OutboundGateEvaluator`；`runWatchdogProbe` 持 `EpochCancellationToken` 与 `LocalGateProxy` 实例每次请求/备用/重试走原子派生许可；日志动态输出 `items.count`；`scoreCacheURL` 走 `GuardPaths.current` + `SecureFileWriter`；`geoCache` 仅限 `.live`。
   - `ContentView.swift`：`GuardViewModel` 复用 `LaunchGatePolicy`，支持桌面端与多终端会话并发展示与单独/全部关闭。

6. **`Sources/ProcessGuard.swift`**：
   - 支持 **Claude 桌面端 + 多个 Claude Code 终端并发守护**（桌面端平时 `chmod 0644` 防误点锁，启动瞬间 `0755` 后立即重锁 `0644`；启动前清理未受管旧实例防 Electron 单实例脱管；终端支持自动选 Ghostty/iTerm2/Terminal 并以 `echo $$ > pidfile; exec claude` 追踪）；
   - **绝对非阻塞 `self.queue` + 离队 `teardownQueue` + `watchdogIOQueue`**：
     * `self.queue` 仅维护四态 `GateLifecyclePhase`（`.idle`/`.openingGate`/`.active`/`.tearingDown`）、`lifecycleEpoch`、`activeGate`、`openingGate`、`activeToken`、`entries`、`pendingLaunches`、`gateOpenWaiters`、`activeEpochLastVerifiedAtNs`（每次切入 `.active(newEpoch)` 重置）；
     * 首次开门禁在 `queue` 外执行，提交时调 `commitAcceptance` 并早启 watchers（守卫 `!entries.isEmpty || !pendingLaunches.isEmpty`）；并发 `launch()` 遇 `.openingGate` 在 `queue` 外等待 `gateOpenWaiters`；
     * 全部 4 条关闭/退出路径（`handleWatchdogViolation`、`safeShutdown`/应用退出、末会话 `closeSession(id:sync:)`、末会话 `handleSessionExitedNaturally`）统一走非阻塞 `invalidateEpochLocked`（递代次、`token.revoke()`、`initiateImmediateCutoff(waitForProbes: true)`、清表、唤醒等待者），并在 `teardownQueue` 离队完成三项回收（① `waitForListenerCancelled` → `completeListenerRelease`；② 终止并等待 `token.waitUntilAllPermitsDrained` → `completeProbesDrained`；③ 终止并回收全部客户端），产出 `TeardownReport(listenerCancelled, probesDrained, clientsReaped)`；
     * 250ms 定时器进入 `self.queue` 时**先**检查 `(nowNs - activeEpochLastVerifiedAtNs) > 1500ms`，**再**判 `inFlightFastCheck`；在 `watchdogIOQueue` 用全新 `freshEnv`（零旧节点复用）+ 单 tick 共享 `MonotonicDeadline(800ms)` 跑 `runZeroSubprocessFastCheck`；15s 探针持 `EpochCancellationToken` + `activeGate` 在 `watchdogIOQueue` 执行，回填时再验 `lifecycleEpoch == probeEpoch`；
   - **`SandboxChildOwner`**：`ownerLock` + `hasTerminated` + `exitSem` 单一负责终止与超时停止升级（重检 `hasTerminated`，超时返 `.timedOutUnreaped`，无裸 PID fallback）；`sandboxMode == true` 硬禁 `17897`、实机 Claude、`chmod` 与桌面通知。

7. **`Sources/ClaudeGuardApp.swift`**：
   - 前置严格 CLI 解析：进入 `NSApplication` / GUI 前拦截全部未知参数、拼写错误、多模式冲突及禁用参数（`--allow-real-claude`、`--gate-port 17897`）直接 `exit(2)`；源码中彻底删除实机桌面端测试分支；全部测试函数返回 `Int32`，在 `defer` 清理完成后由 `main()` `exit(code)`。
   - 内置本地回环 Mock：`LoopbackMockUpstreamServer`、`LoopbackMockHTTPServer`（同时兼容代理绝对 URI `GET http://127.0.0.1:<port>/...` 与相对路径）、`LoopbackSlowMockControllerServer`。
   - 内置 5 个 CLI 验收命令：`--self-test`（25 场景）、`--test-fast-watchdog`、`--test-gate-cutoff`、`--test-lifecycle`、`--live-check`（默认 `.localMetadataOnly` 零发包只读本机元数据审计）。

======================================================================
阶段 3：LuLu 4.5+ 目录级出站防火墙规则核对（若我启用 LuLu）
======================================================================
1. 检查是否已安装 `/Applications/LuLu.app`，未安装则协助执行 `brew install --cask lulu` 并引导我授权激活系统扩展。
2. 指导我完成以下人工核对（并说明非 root 启动器无法代查内部开关与规则表）：
   - 确认 LuLu 未勾选「禁用（Disabled）」；
   - 明确 `Allow Localhost` 行为：若为兼容本地开发服务保留全局 `Allow Localhost`，此时 LuLu 负责封死外部直连（`Block *:*`），强制走 `17897` 由启动器门禁 + 终端 wrapper + Clash 路由兜底；
   - 删除自动生成的宽泛 Claude 允许规则，按**完整目录**配置规则：
     * 阻止静默更新解锁：`/Applications/Claude.app/Contents/Frameworks/Squirrel.framework/Versions/A/Resources/ShipIt` → **Block `*:*`**；
     * 桌面端完整目录：`/Applications/Claude.app` → **Allow `127.0.0.1:17897`** + **Block `*:*`**；
     * 桌面端内嵌 CLI 目录（若存在）：`$HOME/Library/Application Support/Claude/claude-code` → **Allow `127.0.0.1:17897`** + **Block `*:*`**；
     * 终端版 CLI 与 IDE 插件目录（按阶段 0 实测路径）→ **Allow `127.0.0.1:17897`** + **Block `*:*`**；
   - 提醒：若使用 Claude Desktop 的 **Cowork 虚拟机（VM）**，其流量不走这套宿主代理链路。

======================================================================
阶段 4：可选安装终端 `claude` 防误敲保护（zsh wrapper）
======================================================================
征得我同意后，在 `~/.zshrc` 末尾幂等追加一段轻量函数：当直接敲 `claude` 且 `HTTPS_PROXY` 不等于 `http://127.0.0.1:17897` 时，拒绝直接启动并提示「请通过 Claude 安全启动.app 启动 Claude Code 终端，或显式使用 `command claude` 绕过」。

======================================================================
阶段 5：T0–T7 零侵扰全量隔离验收（每项必须真实执行并如实汇报）
======================================================================
请按顺序执行以下全部验收（所有测试均针对 `~/claude-guard/build/Claude 安全启动.app` 隔离产物，严禁触碰运行中的 Claude、`17897` 与线上 `~/Library/`）：

- **T0（测试前实时基线快照）**：仅采集进程 `pid`/`ppid`/`lstart`/`comm`（禁止输出 `ps args=`）、`lsof -nP -iTCP:17897 -sTCP:LISTEN`（仅 PID）及 `/Applications/Claude.app/Contents/MacOS/Claude`、线上 `config.json`、`score-cache.json`、`claude-guard.log`、`~/Applications/Claude 安全启动.app/Contents/MacOS/claude-guard` 的 `stat` 元数据。
- **T1（隔离编译与签名）**：`cd ~/claude-guard && ./build.sh` + `codesign --verify --deep --strict "$HOME/claude-guard/build/Claude 安全启动.app"`，0 错误通过。
- **T2（`--self-test` 确定性 25 场景全量测试，`.strictLoopbackAllowlist`，零外网）**：
  固定合成配置（`expectedIP="203.0.113.209"`, `expectedCountry="JP"`, `minScore=85`, `requireGlobalMode=true`, `requireLuLu=true`, `enableDirectIPv6Probe=false`），逐场景核验精确失败/通过项集合、原因关键字、`allowsManualConfirm`、`LaunchGatePolicy` 与 `OutboundAttemptRecorder`：
  * S1 全健康（9/9 通过，正向断言业务与辅助计数 `>= 1`，`directIPv6 == 0`）；
  * S2 Clash 核心停止（`#1,#3..#8` 失败，`#2,#9` 通过，6 类外联全 `0`）；
  * S3 订阅不匹配（`#2` 失败）；S4 系统代理与 TUN 均关闭（`#3` 失败）；
  * S5 出口 IP 不符 + 评分 `503`（`#4,#5,#8` 失败，`#5.allowsManualConfirm == false`）；
  * S6 评分过低 `50 < 85`（`#5` 硬拦，`allowsManualConfirm == false`）；
  * S7 评分真实 `503` + 空缓存（`#5.allowsManualConfirm == true`，`applyManualScoreOverride` 后 `canSafeLaunch == true`）；
  * S8 评分真实 `503` + 有效 24h 缓存（9/9 通过，`24h缓存`）；
  * S9 DNS 归属返回 `HK`（`#6` 失败，`geoLookup("ip-api.com") >= 1`）；
  * S10a `ifconfig` 含公网 IPv6（`#7` 失败，`directIPv6 == 0`）；S10b `coreIPv6 == nil`（`#7` 失败，绝不把 `nil` 当 `false`）；
  * S11 `requireGlobalMode=true` + `mode=rule`（`#4,#5,#6,#8` 失败，全 0 外联，旧缓存不可放行 `#5`）；
  * S12a `requireGlobalMode=false` + Rule 路由分裂（`#4,#5,#6,#8` 失败，全 0 外联）；S12b Rule 全 7 目的地命中合法 `dialer-proxy` 固定叶子（9/9 通过）；
  * S13a `requireLuLu=true` + LuLu 停止（9 项，`#9` 失败）；S13b `requireLuLu=false` + LuLu 停止（8/8 通过）；
  * S14 `mode == nil` / S15 `selectedNode == nil` / S16 Rule 模式 `/rules` 超时畸形（即使 `GLOBAL` 有效）/ S17 仅 `claude.ai` 命中而 `api.anthropic.com` 未匹配 / S18 `/proxies` 缺失节点映射或代理组循环 / S21 `MATCH` 前含无法静态判定的 `RULE-SET`/`GEOSITE`（均拦截 `#4,#5,#6,#8` 且全部外联计数 `== 0`）；
  * S19 Rule 业务三域名已验证但 `ipinfo.io` 与 `ip.net.coffee` 走 `DIRECT`（业务计数 `>= 1`，`ipinfo.io == 0` 且 `ip.net.coffee == 0`，`#5` 失败）；
  * S20 Rule 业务三域名与 `ip.net.coffee` 已验证、`ip-api.com` 已验证但失败、`ipinfo.io`/`ipwho.is` 未验证（`#4/#5` 通过，`ip-api.com >= 1`，`ipinfo.io == 0` 且 `ipwho.is == 0`，`#6` 失败）；
  * S22 `destinationRoutes` 缺失目标键（缺 `ip.net.coffee` 且单元断言缺 `anthropic.com` → 返回 `.blocked`，对应主机计数 `== 0`）。
- **T3（`--test-fast-watchdog`）**：同时验证 `runFastLocalWatchdog` 与 250ms 热路径 `runZeroSubprocessFastCheck`（含 `/configs`/`/proxies`/`/rules` 共享单调预算失败不沿用旧节点、`mode==nil`、`selectedNode==nil`、非阻塞 `connect`/`send`/`recv` 超时）；`IPMasker` 打码公网 IPv4/IPv6（含 `/48`）并保留 `127.0.0.1`/RFC1918/`fe80::1%en0`/时间戳 `12:18:24`；`Logger.sanitize` 对 7 类合成凭据（含 `Authorization: Basic` 与独立 `Basic`）断言替换标记存在且原文零残留；隔离目录 `SecureFileWriter` 与日志实测 `0600`。
- **T4（`--test-gate-cutoff`）**：本地回环上游双向转发、活跃连接收到 `ACK:BEFORE-SHUT` 后断流（实测客户端 EOF/重置、上游 0 条 `AFTER-SHUT-<uuid>`、新连 `ECONNREFUSED`）、自持端口独占冲突、三态取消与新实例重开（`T4-cancel-timely`/`late`/`stuck` 且旧回调不误清后继租约）、两层独立上游负向桩（`T4-neg-1` `openGate` 入口拒 + `T4-neg-2` 已开门禁撤销授权命中 `handleIncoming`，连接桩均 `== 0`）及 **`T4-subprocess-default-deny`**（未知程序、解释器包装、未授权/`17897` 端口、授权与参数不一致全部断言 `spyProcessSpawnCount == 0`）。
- **T5（`--test-lifecycle`）**：`sandboxMode=true` + `SandboxChildOwner` + `RunLoop.main` 泵送，完整通过 `T5a`（双会话单关保活）、`T5b`（`gate_slammed < process_kill_started` + `TeardownReport` 全真）、`T5c`（并发 `launch()` 队列外等待门禁仅开 1 次）、`T5-race1/2/3` & `T5-fail`（已有/首启/末会话自然退出交错与首启失败）、`T5-open-prebind` & 双信号量 `T5-open-preready`、`T5-probe-pre-first` / `T5-probe-between-retry` / `T5-probe-spawned-unconnected`（原子许可 + 联合端口释放屏障）、`T5-slow-io`（接流 `< 300ms` + 离队回收）与 `T5-stale-budget`（新代次重置锚点 + 连续失联超 `1500ms` 必触发违规）。
- **T6a（静态卫生、CLI 误输入与当次零残留）**：`--allow-real-claude`、`--gate-port 17897`、`--self-tset`、`--self-test --live-check` 均 `exit 2` 且不拉起 GUI；`strings` 扫 `build/` 二进制 + `grep` 扫 `Sources/`/`build.sh` 确认 0 个人硬编码；按当次登记临时目录与句柄确认 0 残留。
- **T6b（`--live-check` 本机只读元数据审计）**：`.localMetadataOnly` 零网络发包、线上目录零写入，主动探针显式标 `SKIPPED`；`exit 0`（`OK`）或 `exit 10`（`AUDIT_COMPLETED_WITH_FINDINGS` 如实列出本机发现项）均视为审计完成，`exit 1`/`2` 为失败。
- **T7（测试后基线复核与安装决策）**：比对 T0/T7 元数据快照确认无损（若因我本人操作自然变动则标为 `待人工复核`）。最后：
  * 若当前**没有**运行中的 `Claude 安全启动.app` / `Claude.app`：将 `~/claude-guard/build/Claude 安全启动.app` 安装到 `~/Applications/Claude 安全启动.app`，写入我确认好的 `config.json`（`0600`）并打开体验；
  * 若当前**正在运行**：**严禁覆盖** `~/Applications/Claude 安全启动.app`，保留已验证产物在 `~/claude-guard/build/Claude 安全启动.app`，给我一行关闭 Claude 后的平滑替换命令。
  * 并附给我一条可供我空闲时自行演练的独立抓包命令：`sudo tcpdump -i en0 -n 'not host <代理服务器IP> and (port 443 or port 53)'`。
```

---

## 五、日常使用与运维速查

| 场景 | 操作方式 |
| :--- | :--- |
| **日常打开 Claude** | 打开 `~/Applications/Claude 安全启动.app`（可拖进 Dock），等待 9/9 全绿后点「安全打开」；可先开桌面端，再切到「Claude Code 终端」并发拉起多个项目目录终端 |
| **切手机热点后第 7 项 IPv6 报错** | 国内手机热点会自动下发运营商公网 IPv6。在「系统设置 → Wi-Fi → 当前热点详细信息 → TCP/IP → 配置 IPv6」选 **「仅本地链接」**，或终端执行 `sudo networksetup -setv6LinkLocal "Wi-Fi"`（USB 共享加跑 `sudo networksetup -setv6LinkLocal "iPhone USB"`），不影响 AirDrop 与正常上网；点「重新检测」即刻变绿 |
| **更换节点 / 更换出口 IP / 换订阅** | 先在 Clash 切好目标订阅与固定节点，再点启动器右上角「⚙️ 设置」更新预期 IP / 国家 / 订阅后重新检测即可 |
| **升级 `Claude.app` 后原版锁失效** | 升级覆盖后点击启动器右上角「🔓 原版未锁」一键重新上锁，并在 LuLu 中复核目录规则是否仍生效 |
| **第三方评分站 `ip.net.coffee` 临时挂了** | 24 小时内自动复用同 IP 缓存；超过 24 小时且无缓存且出口 IP 已通过校验时，可人工确认无误后点击「人工核验并单次放行」（路由异常或评分过低时严禁放行） |
| **平滑替换已验证的新构建产物** | 先在启动器内点「安全关闭」并退出 `Claude 安全启动.app`，再执行 `rm -rf ~/Applications/"Claude 安全启动.app" && cp -R ~/claude-guard/build/"Claude 安全启动.app" ~/Applications/` |
| **彻底卸载并恢复原状** | 1. 启动器内点「解锁原版」或执行 `chmod 0755 /Applications/Claude.app/Contents/MacOS/Claude`；2. 删除 `~/Applications/Claude 安全启动.app`、`~/claude-guard`、`~/Library/Application Support/claude-guard`、`~/Library/Logs/claude-guard.log`；3. 如装了 zsh wrapper，从 `~/.zshrc` 删除对应片段；4. 如装了 LuLu，按需在 LuLu 中移除对应规则 |
