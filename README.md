# 🚀 VPS 独立版 WARP Google / Gemini / Antigravity 智能解锁脚本

[![Platform](https://img.shields.io/badge/platform-Debian%20%7C%20Ubuntu%20%7C%20CentOS-orange.svg)]()
[![Cloudflare WARP](https://img.shields.io/badge/Cloudflare-WARP-f38020.svg)]()

> 来源：[vps8899/warp-google-unlock](https://github.com/vps8899/warp-google-unlock)（Agent 复刻，仅自用）。

基于 **Sing-box 用户态 WireGuard + Split DNS + 本地 `.srs` 规则集** 打造的独立版 Google / AI 解锁工具，彻底替代旧版 `dnsmasq + ipset + iptables` 方案，解决重启断网、DNS 锁死、双栈串台以及 `policies.google.com` 隐性送中问题。

仅对 **Google 全家桶、Play 商店、YouTube、Gemini、Antigravity（可选 ChatGPT / Claude）** 定向走 WARP 出口，其余流量 100% 走 VPS 原生直连。

---

## 🌟 核心优势（新版架构）

- **绝不破坏原生网络与 DNS**：不修改 `/etc/resolv.conf`，不强占 53 端口，不写 `iptables/ipset` 死规则；与 `3x-ui`、`x-ui`、`Xray`、`Sing-box`、`Hysteria2` 及其他面板**完全隔离共存**。
- **双模式自由切换**：
  1. **TUN 透明分流模式（默认）**：创建独立 `warp-tun` 网卡，本机现有代理面板无需任何路由改动即可自动解锁；
  2. **SOCKS5 / HTTP 本地代理模式**：仅监听 `127.0.0.1:40000` (SOCKS5) 与 `127.0.0.1:40001` (HTTP)，适合 OpenVZ 无 TUN 环境或面板指定出站对接。
- **高精度防送中检测（对齐 Gemini `1060` 判定）**：
  - 同时校验 `policies.google.com/terms`（`Vcenbf` 与 `Country version`）、YouTube `countryCode`、`gemini.google.com/app` 与 `antigravity.google`，彻底拦截“YouTube 报正常但 Google 政策引擎已送中”的假正常 IP。
- **双栈探测选路（兼容 `antigravity.google`）**：
  - 有 IPv6 时先探测并锁定严格单栈 `ipv6_only`（纯 IPv4 域名单独经 `dns_warp_v4` 解析），未通过再探测 `ipv4_only`，避免双栈混流导致 Gemini 间歇性报错。
- **自动拦截 QUIC (UDP 443)**：强制浏览器访问 Google / Gemini 时毫秒级回退到稳定 TCP HTTP/2，避免 WireGuard 环境下浏览器转圈卡死。
- **每小时无人值守巡检自愈**：内置 `warp-unlock-checker.timer`，检测到送中或隧道异常后二次防抖复测，自动切栈、轮换 Endpoint 或重注册新凭证。
- **自动清理旧版残留**：首次运行会自动清理早期旧脚本遗留的 `warp0`、`dnsmasq`、`ipset`、`iptables 51820` 及 `/etc/resolv.conf` 写保护锁。

---

## 🔧 相对上游的修复

- **修复受限区短路时 `Gemini可用: 1` 假阳性显示**：`probe_google_exit()` 在 `policies.google.com` / YouTube / `google.cn` 命中受限区提前返回时将 `PROBE_GEMINI_OK` 置为 `skipped`，且 `check_warp_health()` 仅在地区检测通过后才继续探测 `antigravity.google`，避免日志出现 `Google 识别地区: CN | Gemini可用: 1` 的误导；同时收窄 `country-version` 正则匹配范围，避免整页单行 HTML 触发误判。
- **修复 `exec 8>&- 2>/dev/null` 吞掉终端提示的 Bug**：移除 `acquire_op_lock()` / `release_op_lock()` 中对 `exec` 的 `2>/dev/null` 重定向，避免安装/刷新后整个交互菜单进程的 `stderr` 被永久重定向到 `/dev/null` 导致 `read -p` 提示文字隐身。
- **优先严格单栈 `ipv6_only` + 二次稳定性复核**：依托 `dns_warp_v4` 已完整兼容纯 IPv4 域名，选路优先直接锁定 `ipv6_only`（避免 `prefer_ipv6` 在 DNS 竞速或缓存切换时回退到 LAX 送中 IPv4 NAT 池），且每个候选通过后隔 1 秒自动做二次稳定性复核，过滤秒级 US/CN 横跳池。
- **影子探测 + 线上复核 + 失败回滚**：轮换时先用独立临时 `sing-box` 实例与临时端口探测候选，探测阶段不重启线上服务、不写线上日志。候选连续两次通过后才重启 `warp-unlock.service` 切换，并对线上服务再实测一次；未通过则重启回原配置。每次重启会让经过 `warp-unlock.service` 的连接短暂中断。移除易不通的冷门端口（`1701`/`894`/`854`/`908`），仅保留 `2408`/`500`/`4500`；隧道不可达的入口直接跳过；`INT/TERM/HUP` 中断和全部候选失败时恢复原配置备份，重装/切换模式时本次的模式与 AI 分流设置仍会应用到运行中的服务。
- **修复安全与健壮性细节**：`sing-box` 二进制强制以 `root:root 755` 安装（消除 `tar` 保留 UID 1000 属主的提权风险）；脚本自同步/自更新改用同目录 `mktemp -p "$INSTALL_DIR"` 保证原子替换；宿主机网络栈探测增加重试防误判；`sing-box check` 失败时先验证降级配置再决定是否清理 `.srs`。
- **修复定时巡检重装后停摆（`NEXT: -`）**：将 `warp-unlock-checker.timer` 从 `OnBootSec + OnUnitActiveSec` 改为 `OnCalendar=hourly`（带随机抖动与 `Persistent=true`）并立即重启定时器，彻底避免重装后不重启机器导致每小时自检永不触发。
- **修复纯 IPv4 宿主机直连 IPv6 字面量刷屏报错**：当检测到宿主机无 IPv6 出口（`VPS_HAS_V6 != "true"`）时，在 Sing-box 路由规则末尾（Google/AI 规则之后、`final: "direct"` 之前）自动追加 `{ "ip_cidr": ["::/0"], "outbound": "block" }`，避免非 Google/AI 的 IPv6 字面量连接（如 Apple CDN `2620:149::/32`）持续向 `sing-box.log` 写入 `connect: network is unreachable`。
- **修复 `ipv6_only` 模式下纯 IPv4 Google 域名不可用与 `empty result` 报错**：当锁定 `ipv6_only` 时，自动新增 `dns_warp_v4`（`strategy: ipv4_only`，经 WARP 出站）专供无 AAAA 记录的内置域名（`antigravity.google`、`www.antigravity.google`、`android.clients.google.com`、`www.googleadservices.com`、`cm.g.doubleclick.net`、`beacons4.gvt2.com`，启用 AI 分流时另加 `openai.com`），按域名精确匹配，其余分流域名仍锁定 IPv6。
- **新增脚本原地更新与防缓存落盘**：新增交互菜单选项 `7` 与 `warp-google update` 子命令（带防缓存时间戳、首行与 `bash -n` 校验、原子覆盖并自动重启菜单）；同步加固首次安装 `persist_self_script()` 的防缓存与校验逻辑。
- **规则集更新按需重载**：每小时巡检更新 `.srs` 规则集后自动比对哈希，仅在规则文件真有变化时重载 `warp-unlock.service` 使新规则即时生效，无变化时不中断连接。

---

## 📥 一键安装与使用

在 Linux VPS（Debian / Ubuntu / CentOS / AlmaLinux / Rocky）中以 `root` 运行：

```bash
bash <(curl -sL https://raw.githubusercontent.com/xiyingruyi/vps-warp-unlock/main/warp-google.sh)
```

安装后可在任意终端直接输入快捷命令重新打开管理面板：

```bash
warp-google
```

### 常用子命令
```bash
warp-google status    # 查看当前分流模式、出口 IP 与地区状态
warp-google check     # 立即检测 Google 识别地区与 Gemini 可用性
warp-google refresh   # 手动刷新 WARP 出口 IP
warp-google logs      # 查看运行日志与每小时巡检定时器状态
warp-google update    # 更新脚本为最新版本（不中断服务）
warp-google uninstall # 彻底卸载并恢复纯净网络
```

---

## 🔌 面板对接说明（仅模式 2 需要，模式 1 免配置）

如果您选择 **模式 2（本地代理模式）**，脚本会在本地开启：
- **SOCKS5**：`127.0.0.1:40000`
- **HTTP**：`127.0.0.1:40001`

在 `3x-ui` / `Xray` / `Sing-box` 面板中添加一个 `socks` 出站指向 `127.0.0.1:40000`，并将 Google / AI 域名路由到该出站即可（甚至直接作为默认出站也行——Sing-box 内部已做好分流，非 Google/AI 流量依然自动走 VPS 原生直连）。

---

## 📋 默认分流范围

脚本使用 **[SagerNet/sing-geosite](https://github.com/SagerNet/sing-geosite/tree/rule-set)** 的 `.srs` 规则集进行分流（每小时巡检时自动更新）：

| 规则集 | 启用条件 | GitHub 页面 | 原始 `.srs` 下载链接 |
| --- | --- | --- | --- |
| `geosite-google.srs` | 默认启用 | [geosite-google.srs](https://github.com/SagerNet/sing-geosite/blob/rule-set/geosite-google.srs) | [Raw](https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-google.srs) |
| `geosite-google-gemini.srs` | 默认启用 | [geosite-google-gemini.srs](https://github.com/SagerNet/sing-geosite/blob/rule-set/geosite-google-gemini.srs) | [Raw](https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-google-gemini.srs) |
| `geosite-openai.srs` | 可选（安装时接管 AI 选 `y`） | [geosite-openai.srs](https://github.com/SagerNet/sing-geosite/blob/rule-set/geosite-openai.srs) | [Raw](https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-openai.srs) |
| `geosite-anthropic.srs` | 可选（安装时接管 AI 选 `y`） | [geosite-anthropic.srs](https://github.com/SagerNet/sing-geosite/blob/rule-set/geosite-anthropic.srs) | [Raw](https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-anthropic.srs) |
