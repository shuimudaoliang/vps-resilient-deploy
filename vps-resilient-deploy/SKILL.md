---
name: vps-resilient-deploy
description: >-
  End-to-end resilient VPS proxy deployment, SSH key hardening, anti-throttling
  multi-protocol setup (Xray VLESS WS+TLS over Cloudflare CDN, VLESS TCP REALITY
  Vision, rate-limited Hysteria2), private Cloudflare Worker dynamic ISP-aware
  subscription router (v2rayN, Shadowrocket, Clash/Mihomo, sing-box 1.13+), and
  real egress verification. Use when setting up a new Debian/Ubuntu VPS, hardening
  SSH with key-only auth, rescuing a semi-blocked IP via Cloudflare CDN, or building
  a multi-VPS failover subscription without third-party converters.
---

# VPS Resilient Deploy

将任意 Debian 11+/12+ 或 Ubuntu 20.04+ VPS 自动配置为**安全加固、抗封锁、多协议互补、支持 Cloudflare CDN 救活与私有三网动态优选订阅**的生产级节点。严禁以“服务已启动”冒充“代理可用”，所有交付必须经过真实代理出口与内核语法实测。

## 1. 收集最小输入

开始前向用户确认（已有信息不重复询问）：
- **VPS 登录资料**：公网 IPv4、SSH 端口（默认 `22`）、用户名（默认 `root`）、初始密码或私钥（密码仅通过当前进程环境变量传递，不写入脚本/日志/公开文件）。
- **可选 Cloudflare 信息**：若需 Cloudflare CDN 兜底或私有动态优选订阅，需一个托管在 Cloudflare 的域名（如 `<ZONE_DOMAIN>`）及子域名（如 `<SUBDOMAIN>`）；若已安装 Cloudflare MCP 插件，可全自动完成 DNS、SSL 规则与 Worker 部署。

## 2. 标准 5 阶段工作流

### 阶段 1：只读体检与架构自适应
详细命令见 [主机加固与多协议部署手册](references/hardening-and-xray.md)。
1. 检查 OS 版本、内核、CPU/内存/Swap、磁盘、监听端口与 `api.ipify.org` 出口 IP。
2. **安全初检**：检查高 CPU 异常进程、`/root/.ssh/authorized_keys` 与 `crontab -l`。若已发现未知挖矿进程、未知公钥或被覆写 crontab，**停止部署并建议重装干净系统**，不要仅杀进程了事。
3. **SNI 实测**：从 VPS 直接用 `curl --tlsv1.3 --http2` 测试候选目标（`www.nvidia.com`、`dl.google.com`、`www.microsoft.com`、`www.apple.com`），只选用实测低延迟且握手成功的目标。
4. **内存自适应**：
   - **≤ 512MB 小内存**：默认采用**单进程纯净 `Xray-core`**（无 Web 面板，仅 ~30MB 内存）+ 可选限速 `Hysteria2`（~30MB）。
   - **≥ 1GB 内存**：同样优先推荐轻量无面板方案（零面板攻击面、免维护）；仅在用户明确需要 Web 面板时再装面板。

### 阶段 2：强制主机安全加固闭环
详细步骤见 [主机加固与多协议部署手册](references/hardening-and-xray.md)。
1. 若为 Debian 11 且 `apt-get` 报 404，先切换至 `archive.debian.org` 并关闭 `Check-Valid-Until`。
2. 补齐至少 **1GB Swap**、开启 **BBR**、安装并启用 **`fail2ban`**。
3. **SSH 公钥零锁死加固（严禁跳步）**：
   - 将本机公钥写入 `/root/.ssh/authorized_keys`（目录 `700`、文件 `600`）；
   - **先另起纯私钥会话验证登录成功**；
   - 再禁用密码登录（`PasswordAuthentication no`、`PermitRootLogin prohibit-password`、`MaxAuthTries 3`）并 `sshd -t && systemctl reload ssh`；
   - **双向复验**：确认纯私钥登录通过、纯密码登录被拒绝。
4. 将主机写入管理员本机 `~/.ssh/config`（Windows 必须用 `icacls` 收紧 NTFS 权限，并可附带本地 SOCKS5 `ProxyCommand` 别名防半墙断流），验证 `ssh <alias>` 免密连通。

### 阶段 3：抗封多协议部署
详细配置模板见 [主机加固与多协议部署手册](references/hardening-and-xray.md)。
- **Cloudflare CDN 线路（TCP `443`）**：`VLESS + WebSocket + TLS`（10 年期自签 ECDSA SAN 证书，免 90 天续期故障）。
- **直连高速线路（TCP `8443`）**：`VLESS + TCP + REALITY (Vision)`（使用阶段 1 实测最快的 SNI，无证书依赖）。
- **UDP 弱网提速线路（UDP `8443`，可选）**：限速版 `Hysteria2`（必须显式设置 `bandwidth.up / down` 防止 Brutal 暴力发包触发运营商 UDP 惩罚，并开启 `masquerade` 伪装）。

### 阶段 4：Cloudflare 精细化配置与私有动态优选订阅
完整 API 规则与 Worker 代码模板见 [Cloudflare 与私有动态订阅手册](references/cloudflare-worker-sub.md)。
1. **不降级全站 SSL**：通过 Cloudflare Configuration Rule 仅对代理子域名下发 `ssl: full`，保持主域名其他站点原有的 `Full (Strict)` 不变。
2. **筛选干净 CF 边缘 IP**：用 `curl --noproxy '*' --resolve <SUBDOMAIN>:443:<IP> https://<SUBDOMAIN><WS_PATH>` 检测响应头包含 `sec-websocket-version: 13`，筛选 5 个国内直连无 RST 且不返回 403 的干净边缘 IP。
3. **部署私有 Worker 订阅**：在用户自己的 Cloudflare 账号部署独立 Worker（随机 32 位路径 Token 鉴权，错误路径返回 `404`），利用 `request.cf.asn` 自动识别电信/联通/移动排序优选节点，支持同一 URL 自动适配或按 `?target=v2ray|clash|singbox`、`&isp=`、`&ips=` 动态输出。

### 阶段 5：端到端实测验收与交付
1. **内核校验**：Clash/Mihomo 配置必须通过 `mihomo -t`（避免离线配置依赖 MMDB 的 `GEOIP` 规则）；sing-box 配置必须兼容 **1.13+/1.14+**（使用 `{"action": "sniff"}`，移除已废弃的 inbound `sniff`）并通过 `sing-box check`。
2. **真实出口验收**：通过本地 Mihomo / sing-box 代理请求 `https://api.ipify.org?format=json`，确认每条线路实际出口 IP 等于目标 VPS IP。
3. **二维码校验**：生成客户端二维码后必须用 `zxing-cpp` 等解码核对与原 URI 完全一致。
4. **安全交付**：所有真实凭据、链接、二维码仅保存在用户私有本地目录，明确区分管理员凭据与客户端交付文件，严禁提交到公开仓库或上传第三方转换站。

## 3. 排障与进阶场景

遇到「多协议同时偶发断连（半墙定性）」、「v2rayN 中 Hysteria2 测速 `-1`」、「Windows `~/.ssh/config` 权限报错」或「MobaXterm 私钥登录配置」时，查阅 [常见问题与排障速查](references/troubleshooting.md)。
