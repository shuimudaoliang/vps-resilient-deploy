# Cloudflare 精细化配置与私有动态优选订阅手册

本手册覆盖阶段 4–5：在不降级主域名全站 `Full (Strict)` 的前提下打通 Cloudflare CDN 回源、实测筛选干净边缘 IP，并在用户自己的 Cloudflare 账号下部署免费私有动态优选订阅 Worker。

---

## 1. Cloudflare DNS 与单子域 `ssl: full` Configuration Rule

1. **DNS 记录**：添加 `A` 记录 `<SUBDOMAIN>` → `<VPS_IP>`，必须开启 **Proxied（橙色小黄云）**。
2. **确认 WebSockets 开启**：`GET /zones/{zone_id}/settings/websockets` 为 `on`。
3. **单子域 SSL 规则（不改全站 `Full Strict`）**：
   使用 `PUT /zones/{zone_id}/rulesets/phases/http_config_settings/entrypoint`（注意：**不要传 `kind` 和 `phase` 字段**，仅传 `name` 和 `rules`）：
   ```json
   {
     "name": "default",
     "rules": [
       {
         "action": "set_config",
         "action_parameters": { "ssl": "full" },
         "expression": "(http.host in {\"<SUBDOMAIN_1>\" \"<SUBDOMAIN_2>\"})",
         "description": "Allow Full TLS for VPS CDN nodes",
         "enabled": true
       }
     ]
   }
   ```

---

## 2. 筛选国内直连干净的 Cloudflare 边缘 IP

Cloudflare 免费版默认分配的边缘 IP 在国内经常被 TLS RST；部分付费段 IP 反代免费域名会返回 `403 Forbidden`。必须用本机直连（禁用代理）实测验证能穿透到源站 Xray WebSocket：

```bash
curl --noproxy '*' -sI --max-time 4 \
  --resolve "<SUBDOMAIN>:443:<CANDIDATE_IP>" \
  "https://<SUBDOMAIN><WS_PATH>"
```

**唯一合格判据**：
- HTTP 状态为 **`400 Bad Request`** 且响应头包含 **`sec-websocket-version: 13`**（代表已成功穿透 Cloudflare 边缘节点直达 VPS 上的 Xray WebSocket 处理器）。
- `curl` 返回 `35`（TLS RST）、`28`（超时）或 HTTP `403` 的候选 IP 一律剔除。
- **跨网段分散原则（防单段连坐失效）**：严禁把 5 个优选 IP 全选在同一 `/16` 网段（例如全选 `104.21.x.1`），否则运营商晚高峰对该段限流会导致所有 CDN 节点同时超时。必须分散至不同网段（如 `104.21.x.x`、`162.159.x.x`、`172.64.x.x`、`104.18.x.x` 与大站优选域名如 `icook.hk`）。
- **慎用 `?ed=2048`（默认保持纯净 WS 路径）**：在 `Xray-core` + Cloudflare CDN 实测中，盲目附加 `?ed=2048` / `max-early-data: 2048` 容易触发握手回退，使首包延迟翻倍；默认应保持纯净 `/ws-<hex>` 路径，仅在目标客户端 A/B 实测确认更快时才启用。客户端保留 `tcp_keep_alive: "30s"`（sing-box）或 `keep-alive-interval: 25`（Mihomo），探活间隔缩紧至 `25s–30s`（`tolerance: 30`）。
- **非 443 CF 端口不能绕过 IP 级 TLS RST**：若某 CF 边缘 IP 在 `443` 端口返回 `RC=35`，其 `2053`/`2083`/`2087`/`2096`/`8443` 端口通常同样被 RST，应直接轮换干净网段 IP，不要浪费时间切端口。

---

## 3. 私有 Cloudflare Worker 动态优选订阅模板

- 部署到用户自己的 Cloudflare Workers（免费额度 10 万次/天），绑定独立子域名（如 `sub.<ZONE_DOMAIN>`）。
- **鉴权与隐私**：通过 32 位高熵随机路径 `/<SUB_TOKEN>` 访问，错误路径一律返回 `404`；响应头附带 `Cache-Control: no-store` 与 `X-Robots-Tag: noindex`。
- **动态优选机制（必须真正分池，不能只调顺序）**：
  - 通过 `request.cf.asn` 与 `asOrganization` 自动识别来访运营商（电信 `CT` / 移动 `CMCC` / 联通 `CU` / 海外 `GLOBAL`），**为三网维护差异化专属优选池**（避免把移动网测出的单段 IP 直接塞给电信晚高峰）：
    - **电信 `CT` 专属池**：优先组合三网智能解析优选域名（如 `cf.090227.xyz`、`cloudflare.182682.xyz`、`www.visa.com.sg`、`time.is`）与高优商业 Anycast 段（`104.16.x.x`、`104.19.x.x`、`104.26.x.x`、`162.159.x.x`）；
    - **移动 `CMCC` / 联通 `CU` 专属池**：各自维护对应实测低延迟跨网段节点；
    - **防代理误判**：若用户在开着海外代理时点击更新订阅，Worker 识别到的来源 ASN 会是海外（`GLOBAL`）；因此必须支持 **`?isp=CT|CMCC|CU`** 参数强制锁定目标运营商池，并让 `DEFAULT` 池默认兼顾三网通用节点；
  - 支持 `?ips=1.2.3.4,5.6.7.8` 临时覆盖优选边缘 IP 列表；
  - 支持按 User-Agent 或 `?target=v2ray|clash|singbox` 自动输出四端订阅。

### Worker 核心路由逻辑骨架（ES Module）

```javascript
const SUB_TOKEN = "<RANDOM_32_HEX_TOKEN>";

const ISP_ASNS = {
  CMCC: new Set([9808, 56040, 56041, 56042, 56044, 56046, 56047, 56048, 24400, 134810]),
  CT: new Set([4134, 4809, 4812, 4816, 17638]),
  CU: new Set([4837, 9929, 17621, 17622, 17623]),
};

function detectIsp(request, url) {
  const manual = (url.searchParams.get("isp") || "").toUpperCase();
  if (["CMCC", "CT", "CU"].includes(manual)) return manual;
  const asn = Number(request.cf?.asn || 0);
  for (const [k, set] of Object.entries(ISP_ASNS)) {
    if (set.has(asn)) return k;
  }
  const org = String(request.cf?.asOrganization || "").toLowerCase();
  if (org.includes("mobile")) return "CMCC";
  if (org.includes("telecom") || org.includes("chinanet")) return "CT";
  if (org.includes("unicom")) return "CU";
  return "GLOBAL";
}
```

### 四端格式输出规范（必须遵守）

1. **v2rayN / Shadowrocket（默认或 `?target=v2ray`）**：
   - 将所有 `vless://` 与 `hysteria2://` 链接按换行拼接后 Base64 编码，`Content-Type: text/plain; charset=utf-8`。
2. **Clash / Mihomo（`?target=clash` 或 UA 匹配 `clash|mihomo|stash|meta`）**：
   - 输出原生 YAML，包含 `PROXY`（`select`）、`AUTO-FASTEST`（`url-test`, `interval: 60`, `lazy: false`）与 `AUTO-FALLBACK`（`fallback`, `interval: 30`, `lazy: false`）。
   - **防坑**：`rules` 使用纯 `IP-CIDR` 私有段直连 + `MATCH,PROXY`，不要硬写依赖首次联外网下载 MMDB 的 `GEOIP` 规则。
3. **sing-box 1.13+/1.14+（`?target=singbox` 或 UA 匹配 `sing-box|sfa|sfi|sfm`）**：
   - **防坑**：`sing-box 1.13+` 已彻底移除 inbound 上的 legacy `sniff: true` 字段；必须写成：
     ```json
     "inbounds": [
       { "type": "mixed", "tag": "mixed-in", "listen": "127.0.0.1", "listen_port": 10808 }
     ],
     "route": {
       "rules": [
         { "action": "sniff" },
         { "ip_is_private": true, "outbound": "direct" }
       ],
       "final": "proxy",
       "auto_detect_interface": true
     }
     ```

---

## 4. 订阅与端到端实测验收清单

交付前必须全部跑通以下 4 项验证：
1. **鉴权拦截**：请求 `https://sub.<ZONE_DOMAIN>/wrong-token` 必须返回 `404`。
2. **Clash 校验**：下载 `?target=clash` 后执行 `mihomo -t -f <file>` 返回 `0`。
3. **sing-box 校验**：下载 `?target=singbox` 后执行 `sing-box check -c <file>` 返回 `0`。
4. **真实出口验证**：分别启动临时本地 Mihomo / sing-box 代理，禁用环境代理后经 `socks5h://127.0.0.1:<port>` 请求 `https://api.ipify.org?format=json`，确认返回 IP 与对应 VPS 公网 IP 一致。
