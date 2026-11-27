# Claude Safe Launch v2.2 — Single-File Deployment, Zero-Leak Hardening & Isolated Verification Guide

> **How to Use**: Share **this single `.md` file** with any teammate — no zip archive or prebuilt binary needed.  
> Whether installing **from scratch** or **hardening an existing `~/claude-guard` workspace**, hand this file (plus a screenshot of `https://ip.net.coffee/claude/` for first-time setup) to your AI coding assistant (Agy / Claude Code / Codex / Cursor) to detect your local proxy setup, compile & sign a native SwiftUI launcher, fix DNS/IPv6 leaks, audit LuLu firewall rules, and execute the full **T0–T7 non-destructive verification matrix**.

---

## 1. Honest Positioning & Known Boundaries (Read First)

- **Real Positioning**: This is a **macOS pre-launch check, per-epoch local proxy gate, and optional firewall companion** designed to reduce accidental direct connections, proxy exit mismatches, and DNS/IPv6 leaks when using Claude Desktop and Claude Code. It does **NOT** guarantee ban immunity and does **NOT** claim "0ms / zero-window / zero-byte leakage".
- **6 Objective Engineering Boundaries**:
  1. **Third-party IP scores ≠ Anthropic enforcement decisions**: `ip.net.coffee` is only a third-party IP reputation reference. Account restrictions also involve Terms of Service, usage policies, registration/payment region, and non-network signals.
  2. **Async events & shared-proxy snapshot gaps**: `SCDynamicStore`, `kqueue`, and off-queue 250ms/15s checks cannot recall packets already delivered upstream, and a snapshot gap remains between checks on a shared Clash proxy.
  3. **Check #7 skips direct public IPv6 probing by default**: To avoid unsolicited direct egress bypassing Clash, Check #7 defaults to verifying zero global IPv6 addresses on `ifconfig` plus confirmed `coreIPv6 == false` (`nil` fails closed), explicitly reporting that direct IPv6 probing was skipped.
  4. **LuLu `Allow Localhost` & Apple NE boundaries**: Enabling global `Allow Localhost` in LuLu allows `127.0.0.1` before per-app rules match (LuLu then enforces blocking external direct egress `*:*`, not distinguishing `17897` vs `7897`); some low-level OS traffic also bypasses Network Extensions.
  5. **Cowork VM & detached child processes**: Claude Desktop's **Cowork VM** does not traverse this host proxy gate; detached daemons outside the managed PID tree and subshells overriding proxy env vars in `~/.zshrc` may bypass it.
  6. **`chmod` lock is an anti-misclick guard**: Updating `/Applications/Claude.app` resets executable permissions; re-lock and re-verify LuLu rules after upgrades.

---

## 2. Four-Layer Architecture Overview

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 0 · Managed Clients (Claude Desktop + Multiple Claude Code Terminals)  │
│  · Claude.app: chmod 0644 at rest; transient unlock + --proxy-server=:17897  │
│  · Claude CLI: multi-terminal PID set sharing :17897; single/batch shutdown  │
│  · Optional ~/.zshrc wrapper blocks accidental bare `claude` execution       │
└───────────────────────────────────────┬──────────────────────────────────────┘
                                        │ Local Gate Only
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 1 · Claude Safe Launch.app (Native SwiftUI + Network.framework Gate)   │
│  · 9 Fail-Closed Pre-Launch Checks + Tri-State Per-Host Outbound Gate        │
│  · Per-Epoch Exclusive Gate 127.0.0.1:17897 + Atomic Permits + Joint Release │
│  · Non-Blocking State Queue + Off-Queue Teardown + Off-Queue Watchdog I/O    │
│  · Cutoff Chain: 1. TCP RST → 2. Revoke + SIGSTOP → 3. SIGKILL Reap → Alert  │
└───────────────────────────────────────┬──────────────────────────────────────┘
                                        │ Outbound Filter
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 2 · LuLu 4.5+ Open-Source Firewall (Optional, macOS Network Extension) │
│  · Directory rules for Claude.app / claude-code / CLI dirs; Block ShipIt     │
│  · Two-rule model: Allow 127.0.0.1:17897  +  Block *:* (all direct egress)   │
└───────────────────────────────────────┬──────────────────────────────────────┘
                                        │ Upstream Proxy
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ Layer 3 · Clash (Verge Rev / Mihomo Party) Routing & Clean Static Exit       │
│  · Global + fixed leaf recommended; conservative Rule + dialer-proxy support │
│  · Split DNS (overseas DoH via proxy, domestic/intranet direct, block CN/HK) │
│  · Wi-Fi / iPhone USB set to Link-Local Only (stops hotspot carrier IPv6)    │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Two-Step Preparation Before Running the Prompt (1 Minute)

1. **Put Clash into your normal Claude configuration**:
   - Select your target subscription profile and **fixed leaf node** (`Global` mode recommended; if using `Rule` mode or `dialer-proxy` chained exits, confirm `claude.ai`, `anthropic.com`, and `api.anthropic.com` hit the exact same fixed exit node — avoid URLTest / LoadBalance);
   - Enable **System Proxy** (or TUN; System Proxy alone is recommended for daily use).
2. **Open `https://ip.net.coffee/claude/` in your browser**:
   - Note the right-hand **CLAUDE AI Exit IP**, **country code**, and **reference score** (if using relay + static exit, do not confuse it with the left-hand domestic exit IP or middle Cloudflare exit IP);
   - Attach a screenshot (or copy the IP / country / score text) together with Section 4 below to your AI assistant.

> ⚠️ **Privacy Red Line**: **Never** screenshot or paste your Clash subscription edit page (it contains subscription URLs, tokens, or passwords).

---

## 4. Copy-Paste Deployment, Hardening & Verification Prompt for Your AI Assistant

```text
Please deploy/harden and verify "Claude Safe Launch v2.2" on this macOS machine end-to-end.

My baseline settings (cross-check with attached ip.net.coffee/claude/ screenshot if provided; leave blank to detect in Stage 0 or keep existing config):
- Mode: <Fresh install from scratch / Upgrade & harden existing ~/claude-guard (auto-detect by default)>
- Expected Claude Exit IP: <fill or leave blank for Stage 0 detection>
- Expected Country Code: <e.g., JP / US / SG, or leave blank for Stage 0 detection>
- Min Reference Score: <e.g., 85, or leave blank for Stage 0 suggestion>
- Enable LuLu Firewall: <yes / no, default recommended: yes>

⚠️ Non-Negotiable Zero-Leak & Zero-Disruption Rules:
1. **Never disrupt any running Claude, Clash, LuLu, or user account state**:
   - Never launch, scan-kill, or signal real `/Applications/Claude.app/` processes, and never `chmod` `/Applications/Claude.app/Contents/MacOS/Claude` during automated tests;
   - Never bind, listen on, or connect to live gate port `127.0.0.1:17897` in tests;
   - Whenever `~/Applications/Claude 安全启动.app` or `/Applications/Claude.app` is running, **NEVER overwrite `~/Applications/Claude 安全启动.app`** (build & verify strictly in `~/claude-guard/build/`);
   - Never write test state to user `~/Library/` files (redirect all test/audit writes to a per-run `0700` temp directory with write protection on `~/Library/`).
2. **Zero hardcoded personal data & zero credential leaks**:
   - Never read, print, log, or hardcode any Clash subscription URL, Token, Password, UUID, Secret, username, or personal IP; source and compiled binaries must contain ZERO personal hardcoding;
   - Store personal config and logs only in `~/Library/Application Support/claude-guard/config.json` and `~/Library/Logs/claude-guard.log` via atomic `0600` writes.
3. **Honest claims & Swift 6 CLI compatibility**:
   - Never claim "ban guarantee", "0ms", "<1ms", "zero-window", "zero-byte leak", or "kernel drops all traffic";
   - Support both Apple Silicon (`arm64`) and Intel (`x86_64`) via native `swiftc` and ad-hoc signing (`codesign --force --deep --sign -`);
   - **Swift 6 CLI constraint**: bare `swiftc` lacks `SwiftUIMacros`; **NEVER use `@State`** — use `@ObservedObject` + `ObservableObject` + `@Published` everywhere.
4. **Detect before mutating**: Stage 0 is strictly read-only; summarize findings and wait for my confirmation before Stages 1–5. Always back up Clash override files before editing and NEVER edit raw subscription YAML files.

======================================================================
Stage 0: Read-Only Environment Detection (Confirm Before Mutating)
======================================================================
Inspect read-only and report (do NOT send direct public IPv6 probes and do NOT send external HTTP probes before confirming Clash routing):
1. Toolchain & state: macOS version, `uname -m`, `swiftc --version`, whether `~/claude-guard` exists, and whether `Claude 安全启动.app` / `Claude.app` is currently running.
2. Legacy guard check: detect any older third-party guard (e.g. `ClaudeSafetyGuard`) or `/Applications/Claude.app/Contents/MacOS/Claude` permissions.
3. Clash environment (Clash Verge Rev / Mihomo Party):
   - Client type, config dir, core process name & PID (MUST use `ps -axww -o pid=,args=` to avoid 80-col truncation);
   - Local proxy port (`mixed-port`/`port`), external controller (Unix socket or loopback TCP only; never print `secret`), `dns.enable` and actual `dns.listen` (verify loopback and port `!= 17897`);
   - Active profile `uid` & `name` (**NEVER read `url:` lines**);
   - Current mode (`global`/`rule`) and effective route/leaf node + `dialer-proxy` for `claude.ai`, `anthropic.com`, and `api.anthropic.com`.
4. Only when Clash core is running with verified non-`direct` routing and fresh setup requires probing, probe via Clash local proxy port (retrying transient curl codes `6,7,16,18,22,28,35,52,55,56,92`):
   - `https://claude.ai/cdn-cgi/trace` and `https://anthropic.com/cdn-cgi/trace` exit IP & country;
   - `https://api.anthropic.com/v1/messages` reachability (2xx–4xx = network reachable);
   - `https://ip.net.coffee/api/iprisk/<detectedIP>` reference score;
   - `dig -p <port> @<loopbackHost> TXT whoami.ds.akahelp.net` and `o-o.myaddr.l.google.com` to detect restricted regional DNS/ECS leaks (CN/HK/MO);
   - Read-only `ifconfig` check for any global IPv6 addresses (no direct `curl -6`).
5. Claude installation paths & shell env: `/Applications/Claude.app`, `~/Library/Application Support/Claude/claude-code`, CLI binary paths (`~/.local/share/claude/versions`, Homebrew, npm/nvm), VS Code/Cursor Claude extensions, and any hardcoded proxy/`NO_PROXY` vars in `~/.zshrc` / `~/.zprofile`.

Wait for my confirmation on target IP, country, min score, profile UID/name, `requireGlobalMode` (default `true`), `requireLuLu`, DNS fix, and Wi-Fi/iPhone USB IPv6 Link-Local lock before proceeding.

======================================================================
Stage 1: Split DNS Leak Fix & Host IPv6 Hardening (As Confirmed)
======================================================================
1. If Clash DNS exits in CN/HK/MO and I approve fixing:
   - Back up original `dns_config.yaml` and `Script.js` (NEVER edit raw subscription files);
   - Configure `respect-rules: true`, `dns.ipv6: false`, domestic IP `default-nameserver` (`223.5.5.5`, `119.29.29.29`), domestic DoH for `proxy-server-nameserver` & `direct-nameserver`, overseas DoH (`https://1.1.1.1/dns-query`, `https://8.8.8.8/dns-query`) for `nameserver`, and `nameserver-policy` keeping `geosite:cn` on `#DIRECT` and LAN/intranet domains on `system` + `fake-ip-filter`;
   - Validate with `mihomo -t`, reload Clash, and re-test against actual `dns.listen` confirming no CN/HK/MO leak and normal domestic browsing.
2. **Host IPv6 Hardening (Strongly Recommended for Mobile Hotspots)**:
   - Explain that `dns.ipv6: false` does not disable macOS host IPv6; mobile hotspots automatically assign global carrier IPv6 prefixes that trigger Check #7;
   - With my approval, guide me to run `sudo networksetup -setv6LinkLocal "Wi-Fi"` (plus `sudo networksetup -setv6LinkLocal "iPhone USB"` if present), or set **System Settings → Wi-Fi → Details → TCP/IP → Configure IPv6 → Link-Local Only** (removes global IPv6 while preserving `fe80::`, AirDrop, Clash, and apps; restore via `sudo networksetup -setv6automatic "Wi-Fi"`).

======================================================================
Stage 2: Build or Upgrade Native SwiftUI `Claude 安全启动.app` (v2.2 Hardened Spec)
======================================================================
Build or upgrade the 9 Swift modules + `build.sh` in `~/claude-guard/` (`swiftc -O -parse-as-library` linking `AppKit`, `SwiftUI`, `Foundation`, `Network`, `SystemConfiguration`, `UserNotifications`, outputting `~/claude-guard/build/Claude 安全启动.app` with `codesign --force --deep --sign -`):

[7 Mandatory Implementation Guardrails]
1. Never use `@State` — use `@ObservedObject` / `ObservableObject` / `@Published`.
2. Always use `ps -axww -o pid=,args=` (never 80-col truncated `ps -axo`).
3. Native POSIX controller GETs must use `HTTP/1.0` + chunked fallback, `O_NONBLOCK` + monotonic `MonotonicDeadline` covering `connect`/`send`/`recv` + 4MB cap; never send controller `secret` to non-loopback hosts.
4. Proxy `curl` probes must retry transient codes `6,7,16,18,22,28,35,52,55,56,92` (`--connect-timeout 8 --max-time 12`, `maxLatencyMs = 6000`).
5. Launch `Claude.app` with `--proxy-server=http://127.0.0.1:17897` ONLY — **NEVER** pass `--proxy-bypass-list=<-loopback>` (breaks local OAuth & MCP).
6. Clear inherited `NO_PROXY`/`no_proxy` and set both uppercase and lowercase `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` + `NODE_USE_ENV_PROXY=1` before launching Desktop or CLI.
7. Native UI: unified transparent hidden titlebar (`.fullSizeContentView`, `titleVisibility = .hidden`, `titlebarAppearsTransparent = true`, `680 × 815` showing all 9 checks without clipping), official Claude icon fallback, clean top bar (icon + title + Lock/Logs/Settings buttons without clutter), public IPv4/IPv6 masking preserving `127.0.0.1` & timestamps.

[Module-by-Module v2.2 Hardened Design — 9 Files]

1. **`Sources/Models.swift`**:
   - `GuardPaths` (`.live` vs `makeIsolatedTempRun(runId:)` `0700` dir with `isWriteProtected`), `GuardConfig.load(from:)`, `enableDirectIPv6Probe: Bool = false`, and `SecureFileWriter.writeAtomic0600` (POSIX `O_WRONLY|O_CREAT|O_EXCL` `0o600` + `fsync` + `fstat` verify + atomic `rename`, throwing errors without `try?`).
   - Explicit Swift-valid enums (never `Result<..., String>`):
     * `RouteResolutionStatus`: `.verified(group:leafNode:leafType:dialerProxy:)` / `.unverified(reason:)` / `.denied(reason:)`
     * `OutboundGateDecision`: `.allowed(leafNode:)` / `.blocked(reason:)`
     * `DestinationGateDecision`: `.allowed(host:leafNode:)` / `.blocked(host:reason:)`
     * `ClashEnvironment`: includes `businessRouteStatus`, `destinationRoutes: [String: RouteResolutionStatus]`, `unsafeEndpointReason`, `controllerVerifiedLocal`.
   - Three-tier `GuardRuntime` / `NetworkAccessPolicy` (`.live`, `.localMetadataOnly`, `.strictLoopbackAllowlist`) with separate listen auth, connect auth, immutable `AuthorizedSubprocessRequest`, and ownership-matched `PortReleaseLease(ownerEpoch:gateInstanceId:listenerReleased:probesDrained:)`.
   - `EpochCancellationToken` using a single `NSCondition` lock for atomic spawn permits (`.reservedPendingSpawn` / `.cancelledBeforeSpawn` / `.running(owner)` / `.exitedAndReaped`): `executeSpawnIfPermitted` atomically re-checks `!isRevoked`, executes `proc.run()`, and registers `.running(owner)` under the same lock; `interruptibleWait` wakes immediately on `revoke()` `broadcast()`; off-queue `waitUntilAllPermitsDrained(timeoutMs:)`.
   - `IPMasker`: strips `/prefix` and `%zone`, validates real IPv6 via `inet_pton(AF_INET6, ...)`, masks first two segments of public IPv4/IPv6, preserves `127.0.0.1`/RFC1918/`::1`/`fe80::`/`fc00::/7` and timestamps (`12:18:24`).
   - Shared `LaunchGatePolicy` (`allPassed`, `canSafeLaunch`, `applyManualScoreOverride`), thread-safe `OutboundAttemptRecorder` (keyed by `(host, kind)`), and full `CheckDependencies`.

2. **`Sources/Logger.swift`**:
   - 3 redaction regexes covering URL query params, `Authorization: Bearer/Basic`, standalone `Bearer`/`Basic`, and key-value secrets (`token`/`secret`/`password`/`uuid`/`api_key`/`cookie`) with zero plaintext residue;
   - Reads `GuardPaths.current.logURL` dynamically (respecting write protection), opens with POSIX `O_WRONLY|O_CREAT|O_APPEND` `0o600`, exposes `flush()`.

3. **`Sources/ShellHelper.swift` & `Sources/ClashDetector.swift`**:
   - `ShellHelper`: injectable `processLauncher` spy; strict **Default-Deny** inside `run()` under `.strictLoopbackAllowlist` and `.localMetadataOnly` allowing ONLY 3 immutable `AuthorizedSubprocessRequest` factories (fixed read-only metadata commands `ps`/`ifconfig`/`scutil`/`systemextensionsctl`; narrow loopback sandbox client; authorized loopback `curl`/`dig` probes) with secondary verification that actual args match the authorized endpoint (blocks arbitrary binaries, `/bin/zsh`/`python3`/`env`/`osascript`, and tampered args with `0` spawns); unified `probeHTTPStatusViaProxy`, `curlViaProxy` (bound to `EpochCancellationToken`), `digQuery(host:port:proto:...)`, `probeDirectIPv6Literal`; `MonotonicDeadline` + `O_NONBLOCK` `connect`/`send`/`recv` + 4MB cap shared across `/configs`+`/proxies`+`/rules`.
   - `ClashDetector`: zero network I/O under `.localMetadataOnly`; conservative `matchClashRuleTarget` (`.matched`/`.indeterminate`/`.noMatch` — any indeterminate preceding rule like `RULE-SET`/`GEOSITE`/`GEOIP`/`DOMAIN-REGEX`/`IP-CIDR`/`PROCESS-NAME`/`AND`/`OR`/`NOT` immediately returns `.indeterminate` → `.unverified` without falling through to `MATCH`); `resolveEffectiveRoute` never falls back to `GLOBAL` in `Rule` mode, rejects partial domain matches, cycles, and missing `/proxies` nodes, and explicitly populates all 7 destinations (`claude.ai`, `anthropic.com`, `api.anthropic.com`, `ipinfo.io`, `ip.net.coffee`, `ip-api.com`, `ipwho.is`) in `env.destinationRoutes`.

4. **`Sources/LocalGateProxy.swift`**:
   - Fresh per-epoch instance (`ownerEpoch`, `gateInstanceId`, `isCommittedAndActive`); `armedButNotCommitted` rejects clients until `ProcessGuard` calls `commitAcceptance(expectedEpoch:)`; re-checks `!isCancelled` before bind and inside `.ready`;
   - Exclusive kernel bind (remove `allowLocalEndpointReuse = true`); dual upstream validation in `openGate`/`openEphemeralGate` and `handleIncoming` with injectable `upstreamConnectorFactory` and `handleIncomingDeniedCount`;
   - Two-phase non-blocking shutdown: `initiateImmediateCutoff(waitForProbes:) -> GateCutoffHandle` (microseconds, sets `PortReleaseLease`, issues all `forceCancel()` before `oldListener.cancel()`, retains per-instance `.cancelled` handler to call ownership-checked `completeListenerRelease`) + off-queue `waitForListenerCancelled(timeoutMs:)`.

5. **`Sources/CheckEngine.swift` & `Sources/ContentView.swift`**:
   - Unified `OutboundGateEvaluator` (`evaluateBusinessRoute` & `evaluateDestinationRoute` strictly requiring an explicit key in `env.destinationRoutes`);
   - 9 fail-closed checks: #4 gates `claude.ai`/`anthropic.com`/`api.anthropic.com` and auxiliary `ipinfo.io` individually; #5 gates `ip.net.coffee` strictly BEFORE `loadValidScoreCache` (hard-blocks low scores; 24h cache or single-session manual confirm only when exit IP & route pass); #6 uses `digQuery` and gates each geo fallback host (`ip-api.com` → `ipinfo.io` → `ipwho.is`) individually; #7 strictly requires `env.coreIPv6 == false` (`nil` fails closed) and skips direct public IPv6 probe by default (`enableDirectIPv6Probe == false`) with honest status wording; #8 & `runFastLocalWatchdog` share `OutboundGateEvaluator`; `runWatchdogProbe` binds to `EpochCancellationToken` & `LocalGateProxy`; dynamic `items.count` logging; `geoCache` scoped to `.live` only;
   - `ContentView.swift`: `GuardViewModel` delegates to `LaunchGatePolicy`.

6. **`Sources/ProcessGuard.swift`**:
   - Concurrent Desktop (`chmod 0644` lock + transient unlock + unguarded Electron cleanup) + multiple Claude Code terminals (`echo $$ > pid; exec claude`);
   - Strictly non-blocking `self.queue` + off-queue `teardownQueue` + `watchdogIOQueue`:
     * Four-phase state machine (`.idle`/`.openingGate`/`.active`/`.tearingDown`) with `lifecycleEpoch`, `pendingLaunches`, `gateOpenWaiters` (awaited off-queue), and per-epoch `activeEpochLastVerifiedAtNs` (reset on every `.active(newEpoch)`);
     * Open gate off-queue, commit & start watchers before Step B spawn (guard `!entries.isEmpty || !pendingLaunches.isEmpty`);
     * All 4 shutdown/exit paths (`handleWatchdogViolation`, `safeShutdown`/app quit, last `closeSession(id:sync:)`, last `handleSessionExitedNaturally`) call non-blocking `invalidateEpochLocked` and dispatch 3-part teardown off-queue to `teardownQueue` (`waitForListenerCancelled` → `completeListenerRelease`, `token.waitUntilAllPermitsDrained` → `completeProbesDrained`, client reap → `TeardownReport`);
     * 250ms timer checks `(nowNs - activeEpochLastVerifiedAtNs) > 1500ms` FIRST before `inFlightFastCheck`, runs fresh-env `runZeroSubprocessFastCheck` on `watchdogIOQueue` with shared 800ms monotonic budget; 15s probe runs on `watchdogIOQueue` with `EpochCancellationToken` + `activeGate` and discards stale-epoch completions;
   - Single-owner `SandboxChildOwner` (`ownerLock`, `hasTerminated`, `exitSem`, stops escalation on exit, fails explicitly on timeout, no raw-PID fallback). `sandboxMode == true` forbids `17897`, real Claude, `chmod`, and desktop alerts.

7. **`Sources/ClaudeGuardApp.swift`**:
   - Strict upfront CLI parser rejecting unknown/typo/conflicting/forbidden flags (`--allow-real-claude`, `--gate-port 17897`) with `exit(2)` BEFORE initializing GUI; zero real-Claude desktop test branches; all test runners return `Int32` so `defer` cleanup always completes before `main()` calls `exit(code)`;
   - Built-in loopback mocks (`LoopbackMockUpstreamServer`, `LoopbackMockHTTPServer` supporting proxy absolute-URI & origin paths, `LoopbackSlowMockControllerServer`);
   - 5 CLI modes: `--self-test` (25 scenarios), `--test-fast-watchdog`, `--test-gate-cutoff`, `--test-lifecycle`, and `--live-check` (`.localMetadataOnly` zero-network local metadata audit).

======================================================================
Stage 3: LuLu 4.5+ Directory Firewall Audit (If Enabled)
======================================================================
1. Check/install `/Applications/LuLu.app` (`brew install --cask lulu`) and guide activation of the System Extension.
2. Guide manual verification (non-root launcher cannot read LuLu's internal toggle or rules):
   - Confirm LuLu is NOT Disabled; explain `Allow Localhost` behavior (blocks external `*:*`, cannot separate `17897` vs `7897`);
   - Remove broad auto-generated Claude allow rules and configure directory-level rules:
     * Block silent auto-updater: `/Applications/Claude.app/Contents/Frameworks/Squirrel.framework/Versions/A/Resources/ShipIt` → **Block `*:*`**;
     * Desktop bundle: `/Applications/Claude.app` → **Allow `127.0.0.1:17897`** + **Block `*:*`**;
     * Embedded CLI (if present): `$HOME/Library/Application Support/Claude/claude-code` → **Allow `127.0.0.1:17897`** + **Block `*:*`**;
     * Standalone CLI & IDE extension paths (from Stage 0) → **Allow `127.0.0.1:17897`** + **Block `*:*`**;
   - Remind that Claude Desktop's **Cowork VM** bypasses this host proxy chain.

======================================================================
Stage 4: Optional Terminal `claude` Anti-Bare-Run Wrapper
======================================================================
With my approval, idempotently append a lightweight function to `~/.zshrc` that refuses bare `claude` when `HTTPS_PROXY != http://127.0.0.1:17897` and suggests launching via the app or explicitly bypassing via `command claude`.

======================================================================
Stage 5: T0–T7 Non-Destructive Isolated Verification Matrix
======================================================================
Run all checks against `~/claude-guard/build/Claude 安全启动.app` (never touching running Claude, port `17897`, or user `~/Library/`):

- **T0 (Pre-Test Live Baseline Snapshot)**: Record ONLY `pid`/`ppid`/`lstart`/`comm` (never `ps args=`), `lsof -nP -iTCP:17897 -sTCP:LISTEN` (PID only), and `stat` metadata on `/Applications/Claude.app/Contents/MacOS/Claude`, live `config.json`, `score-cache.json`, `claude-guard.log`, and `~/Applications/Claude 安全启动.app/Contents/MacOS/claude-guard`.
- **T1 (Isolated Build & Codesign)**: `cd ~/claude-guard && ./build.sh` + `codesign --verify --deep --strict "$HOME/claude-guard/build/Claude 安全启动.app"`.
- **T2 (`--self-test` — 25 Deterministic Scenarios S1–S22 under `.strictLoopbackAllowlist`, Zero External Network)**:
  Verify exact failed/passed check IDs, reason substrings, `allowsManualConfirm`, `LaunchGatePolicy`, and `OutboundAttemptRecorder` (both zero-attempt assertions on invalid/denied routes AND positive `>= 1` assertions on healthy/allowed hosts):
  * S1 healthy baseline (`9/9`, positive counts `>= 1`, `directIPv6 == 0`); S2 Clash stopped (`#1,#3..#8` fail, 0 outbound); S3 profile mismatch (`#2`); S4 proxy & TUN off (`#3`); S5 exit IP mismatch + score 503 (`#4,#5,#8`, `allowsManualConfirm == false`); S6 low score `50 < 85` (`#5`, `allowsManualConfirm == false`); S7 real 503 + empty cache (`#5`, `allowsManualConfirm == true` → override enables launch); S8 real 503 + valid 24h cache (`9/9`); S9 DNS geo `HK` (`#6`, `geoLookup >= 1`); S10a global IPv6 on `ifconfig` (`#7`, `directIPv6 == 0`); S10b `coreIPv6 == nil` (`#7` fail-closed); S11 `requireGlobalMode=true` + `mode=rule` (`#4,#5,#6,#8`, 0 outbound even with stale cache); S12a Rule split (`#4,#5,#6,#8`, 0 outbound); S12b Rule all 7 hosts verified w/ `dialer-proxy` (`9/9`); S13a/S13b LuLu toggle (`9` vs `8/8` items); S14 `mode == nil`, S15 `selectedNode == nil`, S16 Rule `/rules` timeout/malformed with valid `GLOBAL`, S17 partial Rule match (`claude.ai` only), S18 dangling `/proxies` node or cycle, S21 preceding indeterminate `RULE-SET`/`GEOSITE` before `MATCH` (all block `#4,#5,#6,#8` with `0` outbound); S19 business 3 verified while `ipinfo.io` & `ip.net.coffee` hit `DIRECT` (business `>= 1`, `ipinfo.io == 0`, `ip.net.coffee == 0`, `#5` fails); S20 business 3 + `ip.net.coffee` verified, `ip-api.com` verified-but-failing, `ipinfo.io`/`ipwho.is` unverified (`#4/#5` pass, `ip-api.com >= 1`, `ipinfo.io == 0`, `ipwho.is == 0`, `#6` fails); S22 missing key in `destinationRoutes` (`ip.net.coffee` + unit check `anthropic.com` → `.blocked`, `0` calls).
- **T3 (`--test-fast-watchdog`)**: Test BOTH `runFastLocalWatchdog` and 250ms `runZeroSubprocessFastCheck` (fresh env, shared monotonic budget timeout, `mode==nil`, `selectedNode==nil`, non-blocking `connect`/`send`/`recv` deadline); `IPMasker` (IPv4/IPv6 + `/48` CIDR, preserving `127.0.0.1`/RFC1918/`fe80::1%en0`/timestamps `12:18:24`); `Logger.sanitize` (all 7 secret classes incl. `Authorization: Basic` & standalone `Basic`, zero plaintext residue); isolated `SecureFileWriter` & log `0600` permissions.
- **T4 (`--test-gate-cutoff`)**: Loopback upstream relay, active stream cutoff (client EOF/reset, `0` post-cutoff `AFTER-SHUT-<uuid>` at upstream, `ECONNREFUSED` on new connect), self-held port conflict, 3-way cancel & fresh-instance reopen (`T4-cancel-timely`/`late`/`stuck` + stale-callback lease safety), 2-layer upstream denial (`T4-neg-1` `openGate` + `T4-neg-2` runtime `handleIncoming` after revocation, spy `== 0`), and `T4-subprocess-default-deny` (unknown binary, `/bin/zsh`/`python3`/`env`, unauthorized/`17897` `dig`/`curl`/direct IPv6, mismatched auth vs args → `spyProcessSpawnCount == 0`).
- **T5 (`--test-lifecycle`)**: `sandboxMode=true` + `SandboxChildOwner` + `RunLoop.main` pump covering `T5a` (dual-session single-close continuity), `T5b` (`gate_slammed < process_kill_started` + `TeardownReport`), `T5c` (concurrent `launch()`), `T5-race1/2/3` & `T5-fail`, `T5-open-prebind` & double-semaphore `T5-open-preready`, `T5-probe-pre-first` / `T5-probe-between-retry` / `T5-probe-spawned-unconnected` (atomic permit + joint port release barrier), `T5-slow-io` (`cutoffLatencyMs < 300ms` + off-queue reap), and `T5-stale-budget` (per-epoch anchor reset + `> 1500ms` stale cutoff).
- **T6a (Hygiene, CLI Validation & Run-Scoped Cleanup)**: `--allow-real-claude`, `--gate-port 17897`, `--self-tset`, `--self-test --live-check` all exit `2` without opening GUI; `strings`/`grep` confirm 0 hardcoded personal data; run-scoped temp dir & handles 0 residue.
- **T6b (`--live-check` Zero-Network Local Metadata Audit)**: `.localMetadataOnly` with isolated temp writes + read-only `GuardConfig.load(from: .live)`, active probes marked `SKIPPED`, exiting `0` (`OK`) or `10` (`AUDIT_COMPLETED_WITH_FINDINGS`).
- **T7 (Post-Test Baseline Diff & Safe Install)**: Compare T0/T7 metadata (mark any natural user activity as `needs manual review`). Install to `~/Applications/Claude 安全启动.app` ONLY if no live instance is running; otherwise leave the verified build in `~/claude-guard/build/` and give me the one-line swap command plus `sudo tcpdump -i en0 -n 'not host <PROXY_SERVER_IP> and (port 443 or port 53)'` for optional independent packet inspection.
```

---

## 5. Everyday Operations & Troubleshooting

| Scenario | Action |
| :--- | :--- |
| **Daily launch** | Open `~/Applications/Claude 安全启动.app` (pin to Dock), wait for 9/9 green, click Launch; open Desktop and additional Claude Code terminals concurrently |
| **Check #7 fails on a mobile hotspot** | Set Wi-Fi IPv6 to **Link-Local Only** in System Settings or run `sudo networksetup -setv6LinkLocal "Wi-Fi"` (and `"iPhone USB"` for USB tethering); AirDrop & normal browsing remain unaffected |
| **Switching exit IP / node / profile** | Switch in Clash first, then update expected IP / country / profile in launcher Settings and re-check |
| **After `Claude.app` auto-update** | Click the top-right Unlock/Lock button to re-apply `chmod 0644` and confirm LuLu directory & `ShipIt` rules remain active |
| **`ip.net.coffee` temporarily down** | Reuses 24h local cache for the same IP automatically; if uncached and exit IP + route pass, verify manually and use single-session manual override |
| **Swap in a newly verified build** | Click Safe Shutdown and quit the launcher, then run `rm -rf ~/Applications/"Claude 安全启动.app" && cp -R ~/claude-guard/build/"Claude 安全启动.app" ~/Applications/` |
| **Clean uninstall** | Unlock via launcher (or `chmod 0755 /Applications/Claude.app/Contents/MacOS/Claude`), delete `~/Applications/Claude 安全启动.app`, `~/claude-guard`, `~/Library/Application Support/claude-guard`, `~/Library/Logs/claude-guard.log`, remove optional `~/.zshrc` wrapper, and remove LuLu rules as needed |
