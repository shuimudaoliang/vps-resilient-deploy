# 常见问题与排障速查

## 1. 多条协议同时偶发断连、2–5 分钟后自动恢复（半墙定性）

**排查顺序**：
1. 先登录 VPS 检查 `ps aux --sort=-%cpu`、`free -h`、`dmesg | grep -i oom`、`systemctl show` 重启次数，排除 OOM 或挖矿木马导致的高负载。
2. 若服务端健康，在断流瞬间于客户端本机同时执行：
   ```powershell
   ping -n 5 <VPS_IP>
   Test-NetConnection -ComputerName <VPS_IP> -Port 22
   ```
3. **判据与处置**：
   - **ICMP 0% 丢包，但 TCP `22`/`443` 报 `WinError 10053` 或直接超时** → **整机公网 IP 已被动态半墙（周期性全 TCP 黑洞）**。同机堆更多直连协议无效，必须**更换公网 IP（EIP）**或**切换 Cloudflare CDN 线路**。
   - **半墙期间维护 VPS 的技巧**：若直连 SSH `22` 端口恰逢临时阻断窗口，可通过已验通的 Cloudflare CDN 本地 SOCKS5 端口跳连 `<VPS_IP>:22` 完成维护。

---

## 2. v2rayN 中 Hysteria2 测速显示 `-1`，但 Mihomo 正常

**排查顺序**：
1. 在服务端执行 `journalctl -u hysteria-server -n 25 --no-pager`，确认是否收到客户端连接包。
2. 若服务端**完全无连接记录**：
   - 检查节点编辑页是否已勾选 **跳过证书验证（`allowInsecure`）**（自签证书必选）；
   - 填写 **`Hysteria 最大带宽 (上传/下载)`**（如 `Up: 50`、`Down: 150`），避免部分版本 `sing-box` 校验空带宽报错；
   - 确认节点核心类型为 **`sing_box`**（或 `hysteria`），不可用 `Xray`；
   - **选中该节点按 `Enter` 设为活动服务器**后查看 v2rayN 底部日志栏（混合多核心批量 `Ctrl+R` 测速经常跳过 Hysteria2）。

---

## 3. sing-box 1.13+ / 1.14+ 启动报 `legacy inbound fields removed`

**原因**：`sing-box 1.11` 废弃并在 `1.13` 移除了 `inbounds[].sniff` 字段。
**修复**：删除 inbound 中的 `sniff` 与 `sniff_override_destination`，改为在 `route.rules` 首位添加 `{"action": "sniff"}`。

---

## 4. Windows OpenSSH 与 MobaXterm 禁用密码后的登录问题

- **Windows OpenSSH 报 `Bad owner or permissions on ~/.ssh/config`**：
  ```powershell
  icacls "$env:USERPROFILE\.ssh\config" /inheritance:r /grant:r "${env:USERNAME}:(F)" "SYSTEM:(F)"
  ```
- **重装系统后报 `REMOTE HOST IDENTIFICATION HAS CHANGED`**：
  ```powershell
  ssh-keygen -R <VPS_IP>
  ```
- **MobaXterm 无法再用密码登录**：
  打开 Session settings → **Advanced SSH settings** → 勾选 **`Use private key`** → 选择本机私钥 `C:\Users\<USERNAME>\.ssh\id_rsa`（如需绕过半墙，在 **Network settings** 中选 `Socks5` → `127.0.0.1:7890`）。

---

## 5. 换网络出口后（电信 / 联通 / 移动）优选 IP 变慢怎么办

- **直连节点**（REALITY / Hysteria2）无需优选 IP；仅 Cloudflare CDN 节点受三网路由差异影响。
- 使用私有 Cloudflare Worker 订阅时，在客户端点击**「更新订阅」**即可按新网络的 ASN 自动下发对应运营商的专属优选池；
- **重要防坑**：若在电信宽带下**开着海外代理**更新订阅，Worker 看到的来源 IP 为海外（`GLOBAL`），不会命中电信 `AS4134` 规则——建议在电信设备订阅链接末尾固定追加 **`?isp=CT`**（移动 `?isp=CMCC`、联通 `?isp=CU`）；
- 若电信普通 163 宽带晚高峰（20:00–23:30）对 Cloudflare 免费 CDN 普遍限速，优先切换直连 REALITY / 限速 Hysteria2，或在当前电信网本地跑 `CloudflareST` 测出 2–3 个极速 IP 后通过 `&ips=<IP1>,<IP2>` 实时注入订阅。

---

## 6. Cloudflare CDN 长连接“用着用着突然断流”（服务端健康无重启）

**根因**：
1. Cloudflare 边缘对无心跳的 WebSocket 连接会在约 100 秒空闲后主动断开，叠加国内移动（AS9808）激进 NAT 会话回收。
2. 优选 IP 集中在单一网段或社区动态优选域名失效，晚高峰整段限流时同时超时。

**标准修复**：
1. 服务端 Xray `wsSettings` 启用 `"heartbeatPeriod": 25`，`sockopt` 启用 `"tcpKeepAliveInterval": 30`、`"tcpKeepAliveIdle": 60`、`"tcpNoDelay": true`、`"trustedXForwardedFor": ["X-Forwarded-For"]`。
2. 客户端与订阅 Worker 保持纯净 WS 路径（**勿盲开 `?ed=2048`**，避免握手延迟翻倍），启用 `tcp_keep_alive: "30s"`，优选池严格分散至 5–6 个不同网段，并将 `urltest` / `fallback` 探活周期缩短至 `25s–30s`。

---

## 7. 订阅中全部 Cloudflare 节点返回 `-1`，仅直连 REALITY 正常

**排查与处置**：
1. 在本机直连（`--noproxy '*'`）批量探测当前优选池边缘 IP 是否在 ~250ms 返回 `RC=35`（TLS RST），以快速区分「边缘 IP 批次被运营商 RST」与「VPS/Xray 故障」。
2. **不要尝试换 Cloudflare 非 443 端口**（`2053`/`2083`/`2087`/`2096`/`8443` 实测同样被 IP 级 RST）。
3. 立即跨网段重筛响应头含 `sec-websocket-version: 13` 的 6 个干净边缘 IP/域名；应急可直接在订阅链接末尾追加 `?ips=<IP1>,<IP2>,...` 零改动生效，随后更新 Worker 默认池并同步本地配置。

