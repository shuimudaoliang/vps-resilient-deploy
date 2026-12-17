# VPS Resilient Deploy Skill

面向 Antigravity / Codex / Claude Code 的高可用 VPS 代理自动部署与安全加固 Skill：

- **体检与架构自适应**：自动检测系统、内存、磁盘、SNI 真实延迟与潜在入侵痕迹；512MB 小内存机自动走单进程纯净 `Xray-core`（仅 ~30MB），无面板负担。
- **主机安全加固闭环**：Debian 11 归档源修复、1GB Swap、BBR、`fail2ban`、**SSH 公钥零锁死加固（写入 `authorized_keys` → 实测纯私钥登录 → 禁用密码认证 → 双向复验）**，自动配置本机 `~/.ssh/config`（含 Windows NTFS 权限修复）。
- **抗封多协议组合**：`VLESS + WS + TLS`（TCP `443` 走 Cloudflare CDN）+ `VLESS + TCP + REALITY Vision`（TCP `8443` 直连高速）+ 限速版 `Hysteria2`（UDP `8443` 防触发运营商 UDP 惩罚）。
- **私有 Cloudflare Worker 三网动态优选订阅**：托管在自己的 Cloudflare 账号下（免费、零第三方转换站、随机 Token 鉴权），按来访 ASN 自动识别电信/联通/移动排序优选边缘 IP，同一链接兼容 **v2rayN / Shadowrocket / Clash (Mihomo) / sing-box 1.13+**。
- **端到端实测门禁**：强制通过 `mihomo -t`、`sing-box check`、真实 `api.ipify.org` 出口 IP 与二维码解码核验。

## 安装

将本仓库中的 `vps-resilient-deploy` 目录复制到你的 Agent 技能目录：

| Agent | 用户级目录 | 项目级目录 |
|---|---|---|
| Antigravity / Codex | `~/.agents/skills/vps-resilient-deploy` | `<项目>/.agents/skills/vps-resilient-deploy` |
| Claude Code | `~/.claude/skills/vps-resilient-deploy` | `<项目>/.claude/skills/vps-resilient-deploy` |

## 调用示例

> 使用 `vps-resilient-deploy`，帮我部署并加固这台 VPS（IP、SSH 端口、用户名、密码，以及可选的 Cloudflare 域名），最后给我全端可用的配置与私有动态优选订阅。

## 目录结构

```text
vps-resilient-deploy/
├── SKILL.md                           # 5 阶段标准工作流与验收门禁
└── references/
    ├── hardening-and-xray.md          # 体检、源修复、SSH 公钥加固、纯净 Xray 与限速 Hysteria2 模板
    ├── cloudflare-worker-sub.md       # Cloudflare 单子域 ssl:full 规则、优选 IP 筛选与私有 Worker 订阅模板
    └── troubleshooting.md             # 半墙定性、v2rayN/sing-box 1.13+ 排障、Windows SSH 权限与 MobaXterm 私钥登录
```

## License

MIT
