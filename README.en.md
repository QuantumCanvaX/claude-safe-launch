<div align="center">

# 🛡️ Claude Safe Launch (`Claude 安全启动`)

**Dual-Layer Proxy Gate, DNS/IPv6 Leak Guard & LuLu Firewall Deployment Guide for Claude Desktop & Claude Code on macOS**

<p>
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p>
  <a href="https://github.com/QuantumCanvaX/claude-safe-launch"><img src="https://img.shields.io/badge/macOS-13%2B%20(Apple%20Silicon%20%2F%20Intel)-000000?style=flat-square&logo=apple" alt="macOS"></a>
  <a href="./docs/deployment-guide.en.md"><img src="https://img.shields.io/badge/Native-SwiftUI%20%2B%20Network.framework-F05138?style=flat-square&logo=swift&logoColor=white" alt="SwiftUI"></a>
  <a href="./docs/deployment-guide.en.md"><img src="https://img.shields.io/badge/Proxy-Clash%20Verge%20Rev%20%2F%20Mihomo%20Party-7C3AED?style=flat-square" alt="Clash"></a>
  <a href="./docs/deployment-guide.en.md"><img src="https://img.shields.io/badge/Firewall-LuLu%204.5%2B-2563EB?style=flat-square" alt="LuLu"></a>
  <a href="./docs/deployment-guide.en.md"><img src="https://img.shields.io/badge/Tests-25%20Deterministic%20Scenarios%20%2B%20T0--T7-16A34A?style=flat-square" alt="Tests"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-44403C?style=flat-square" alt="MIT License"></a>
</p>

<p>
  <strong>No opaque prebuilt binaries required</strong> — hand one sanitized, auditable Markdown prompt to your AI coding assistant (Agy / Claude Code / Codex / Cursor)<br/>
  to inspect your local proxy setup, compile a native SwiftUI launcher with a per-epoch local proxy gate, harden DNS/IPv6 &amp; LuLu rules, and pass 25 isolated verification tests.
</p>

<p>
  <a href="./docs/deployment-guide.en.md"><strong>📖 Complete English Deployment Prompt</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="./docs/deployment-guide.zh-CN.md"><strong>🇨🇳 完整中文部署提示词</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#-3-minute-quick-start"><strong>⚡ 3-Minute Quick Start</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#-honest-positioning--known-boundaries"><strong>⚖️ Known Boundaries</strong></a>
</p>

</div>

---

## 🗺️ Architecture Blueprint (v2.2)

<p align="center">
  <img src="./assets/architecture-en.png" alt="Claude Safe Launch v2.2 Dual-Layer Proxy Gate Architecture" width="100%" />
</p>

---

## 🔥 Problems This Solves (6 Real-World macOS Pitfalls)

If you run **Claude Desktop** and **Claude Code CLI** behind **Clash Verge Rev / Mihomo Party** on macOS, accidental direct traffic usually comes from one of these 6 failure modes:

| Real-World Failure Mode | Risk | How This Blueprint Mitigates It |
| :--- | :--- | :--- |
| **1. Double-clicking `Claude.app` while proxy is off** | Electron starts immediately and hits external endpoints directly | Keeps `/Applications/Claude.app/Contents/MacOS/Claude` at `chmod 0644` at rest; launcher unlocks transiently only after 9/9 checks pass and forces `--proxy-server=http://127.0.0.1:17897` |
| **2. Switching to a mobile phone hotspot** | 4G/5G hotspots assign a global carrier IPv6 prefix on `en0`; Clash `dns.ipv6: false` does NOT disable host IPv6 | Check #7 fails closed on any global IPv6 address, paired with `networksetup -setv6LinkLocal` ("Link-Local Only") so AirDrop & domestic apps keep working |
| **3. Silent split routing in Clash `Rule` mode** | `claude.ai` goes through proxy while `api.anthropic.com` or auxiliary hosts hit `DIRECT` via complex `RULE-SET` rules | Explicit tri-state route resolution (`.verified` / `.unverified` / `.denied`) + conservative rule matcher across all 7 business & probe hosts; never falls back to `GLOBAL` |
| **4. Split-brain DNS leaks** | Proxy node is overseas, while DNS / ECS resolves through a restricted regional ISP | Configures `respect-rules: true` + overseas DoH over proxy + direct domestic/intranet split without breaking local sites, verified against Clash's actual `dns.listen` |
| **5. Habitually running bare `claude` in a terminal** | Bypasses launcher gate or inherits stale `NO_PROXY` / missing proxy vars | Manages **Claude Desktop + multiple Claude Code terminals concurrently** behind `:17897`, cleans & sets both upper/lowercase proxy vars, plus an optional `~/.zshrc` guard wrapper |
| **6. Mid-session proxy drop, node switch, or silent `ShipIt` update** | Active sessions drift onto another exit IP or silent updates overwrite the `chmod` lock | `SCDynamicStore` + `kqueue` async watchers + off-queue 250ms monotonic-budget checks + per-epoch gate cutoff (`TCP RST` → `SIGSTOP` → `SIGKILL`); directory-level LuLu rules block `ShipIt` |

---

## ⚡ 3-Minute Quick Start

### Step 1: Set Up Your Normal Claude Proxy State (30s)
1. In **Clash Verge Rev** or **Mihomo Party**, select your target profile and **fixed leaf node** (`Global` mode recommended; if using `Rule` mode or `dialer-proxy` chained exits, confirm `claude.ai`, `anthropic.com`, and `api.anthropic.com` resolve to the same fixed exit node) and enable **System Proxy** (or TUN).
2. Open [`https://ip.net.coffee/claude/`](https://ip.net.coffee/claude/) in your browser and note the right-hand **CLAUDE AI Exit IP**, **country**, and **reputation reference score**.

> ⚠️ **Privacy Rule**: **Never** screenshot or share your Clash subscription edit page (contains subscription URLs, tokens, or passwords).

### Step 2: Hand the Single-File Guide to Your AI Coding Assistant

- **Option A (Fastest — Pass the Raw URL)**: Paste this into Agy / Claude Code / Codex / Cursor:
  ```text
  Please read and follow this guide to deploy and verify "Claude Safe Launch v2.2" on my Mac:
  https://raw.githubusercontent.com/QuantumCanvaX/claude-safe-launch/main/docs/deployment-guide.en.md

  My expected Claude exit info: IP <fill or leave blank for auto-detection>, Country <JP/US>, Min reference score <85>, Enable LuLu firewall: <yes/no>.
  (Never read, print, or store any Clash subscription URL, token, password, or secret.)
  ```
- **Option B (Copy Offline)**: Open [**`docs/deployment-guide.en.md`**](./docs/deployment-guide.en.md) and paste Section 4 directly into your AI assistant.

### Step 3: Confirm Detected Settings & Verify
1. Your AI assistant runs **Stage 0 read-only detection** first and asks you to confirm your target IP, country, profile UID/name (never URLs), DNS, IPv6, and Claude paths before changing anything.
2. It compiles & ad-hoc signs a native SwiftUI app at `~/claude-guard/build/Claude 安全启动.app` (Apple Silicon & Intel compatible) and runs the full **T0–T7 non-destructive isolated verification matrix** (25 deterministic scenarios, gate cutoff, default-deny subprocess allowlist, and before/after baseline check).
3. Once verified, it installs to `~/Applications/` (without overwriting any currently running instance) so you can launch Desktop + multiple Claude Code terminals safely behind `127.0.0.1:17897`.

---

## ✨ Key Highlights in v2.2

- **100% Native SwiftUI + `Network.framework`**: Zero Electron bloat, zero closed-source prebuilt binaries, zero telemetry — compiled directly from transparent Swift source on your Mac.
- **9 Fail-Closed Pre-Launch Checks**: Clash core liveness, profile allowlist, System Proxy/TUN, per-host exit IP & API reachability across all 7 destinations, `ip.net.coffee` reference score (route-gated before 24h cache; hard-blocked on low score; 24h cache or single-session manual confirm on transient API outage), loopback DNS check, host IPv6 & confirmed `coreIPv6 == false` (skips unsolicited direct public IPv6 probe by default), conservative tri-state routing, and optional LuLu extension + app liveness.
- **Per-Epoch Gate + Atomic Spawn Permits + Joint Port Release**: Every epoch owns an isolated exclusive `LocalGateProxy` and `EpochCancellationToken`; port rebind waits off-queue until both listener `.cancelled` and all in-flight probe permits drain.
- **Privacy Redaction & Atomic `0600` Storage**: Masks public IPv4/IPv6 (preserving `127.0.0.1`, RFC1918, `fe80::`, and timestamps), redacts URL query tokens and both `Authorization: Bearer/Basic` and standalone `Bearer`/`Basic` secrets from logs, and writes configs/caches via POSIX `O_CREAT|O_EXCL` atomic `0600`.
- **Safe to Test While Claude Is Running**: Automated suites (`--self-test`, `--test-fast-watchdog`, `--test-gate-cutoff`, `--test-lifecycle`, `--live-check`) isolate all state to a `0700` temp directory, enforce a strict loopback allowlist + default-deny subprocess policy, never touch live port `17897`, and never launch or signal real `/Applications/Claude.app`.

---

## ⚖️ Honest Positioning & Known Boundaries

> [!IMPORTANT]
> This guide is designed as an **engineering safeguard to reduce accidental direct connections, exit mismatches, and DNS/IPv6 leaks** — it does **NOT** guarantee account ban immunity or absolute zero-byte leakage.
> - **Third-party IP scores ≠ Anthropic risk decisions**: Account enforcement also depends on Terms of Service, usage policies, registration/billing region, and non-network signals.
> - **Async events & shared-proxy snapshot gaps**: `SCDynamicStore`, `kqueue`, and periodic 250ms/15s checks cannot recall packets already delivered upstream, and a snapshot gap exists on shared proxies between checks.
> - **Explicit coverage boundaries**: With LuLu's global `Allow Localhost` enabled, LuLu blocks external direct egress (`*:*`) but cannot distinguish `17897` vs `7897`; Claude Desktop's **Cowork VM**, detached daemons outside the managed PID tree, and subshells overriding proxy variables in `~/.zshrc` are outside the host proxy gate; re-lock after `Claude.app` updates.
> - **Independent live verification**: Before team rollout, validate on a test machine with `sudo tcpdump -i en0 -n 'not host <PROXY_SERVER_IP> and (port 443 or port 53)'`.

---

## 📚 Repository Index

| File | Description |
| :--- | :--- |
| [README.md](./README.md) | Chinese Primary Overview (中文主文档) |
| [README.en.md](./README.en.md) | English Overview (this page) |
| [docs/deployment-guide.zh-CN.md](./docs/deployment-guide.zh-CN.md) | Complete Chinese Single-File Deployment, v2.2 Hardening & T0–T7 Verification Prompt |
| [docs/deployment-guide.en.md](./docs/deployment-guide.en.md) | **Complete English Single-File Deployment, v2.2 Hardening & T0–T7 Verification Prompt** |
| [assets/architecture-zh.png](./assets/architecture-zh.png) | 2x Retina Chinese 4-Layer Architecture Blueprint |
| [assets/architecture-en.png](./assets/architecture-en.png) | 2x Retina English 4-Layer Architecture Blueprint |

---

## 🛠️ Quick FAQ

<details>
<summary><strong>1. Check #7 fails with a public IPv6 address after switching to a mobile hotspot?</strong></summary>

Mobile hotspots frequently assign a global carrier IPv6 prefix on Wi-Fi. Go to **System Settings → Wi-Fi → Details… → TCP/IP → Configure IPv6 → Link-Local Only**, or run:
```bash
sudo networksetup -setv6LinkLocal "Wi-Fi"
# If you also use USB tethering:
sudo networksetup -setv6LinkLocal "iPhone USB"
```
This removes public carrier IPv6 while keeping `fe80::` local discovery intact (AirDrop, Clash, and regular browsing work normally). Restore later with `sudo networksetup -setv6automatic "Wi-Fi"`.
</details>

<details>
<summary><strong>2. What should I do after updating Claude Desktop?</strong></summary>

Updating `/Applications/Claude.app` resets executable permissions. Re-open the launcher, click the top-right lock button to re-apply `chmod 0644`, and double-check that your LuLu `/Applications/Claude.app` directory rule and `ShipIt` block rule remain active.
</details>

<details>
<summary><strong>3. What if ip.net.coffee is temporarily unreachable?</strong></summary>

When your exit IP and route checks pass, the launcher falls back to a valid 24-hour local cache for the same IP; if no cache exists, it offers a single-session manual confirmation after you verify the page yourself. Low scores or invalid routes remain strictly hard-blocked.
</details>

<details>
<summary><strong>4. How do I cleanly uninstall everything?</strong></summary>

1. Click Unlock in the launcher or run `chmod 0755 /Applications/Claude.app/Contents/MacOS/Claude`;
2. Remove `~/Applications/Claude 安全启动.app`, `~/claude-guard`, `~/Library/Application Support/claude-guard`, and `~/Library/Logs/claude-guard.log`;
3. Remove the optional `claude` wrapper function from `~/.zshrc` if installed;
4. Remove the Claude directory rules in LuLu if installed.
</details>

---

<div align="center">
  If this guide helped you prevent accidental direct traffic, hotspot IPv6 leaks, or DNS leaks with Claude on macOS, consider leaving a ⭐️ <strong>Star</strong>!
</div>
