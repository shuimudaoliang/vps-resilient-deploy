# 主机加固与多协议部署手册

本手册覆盖阶段 1–3 的完整可执行命令与配置模板。所有尖括号占位符（如 `<VPS_IP>`、`<SUBDOMAIN>`、`<UUID>`）在实际执行时均须替换为动态生成或用户提供的真实值。

---

## 1. 阶段 1：只读体检与 SNI 实测

```bash
cat /etc/os-release | grep -E '^(PRETTY_NAME|ID|VERSION_ID)='
uname -m; nproc; free -h; df -h /
ss -tulnp
ps aux --sort=-%cpu | head -n 8
cat /root/.ssh/authorized_keys 2>/dev/null || echo "NO_AUTH_KEYS"
crontab -l 2>/dev/null || echo "NO_CRONTAB"
curl -4 -s --max-time 8 https://api.ipify.org; echo ""

for h in www.nvidia.com dl.google.com www.microsoft.com www.apple.com; do
  t=$(curl -sI --tlsv1.3 --http2 --max-time 5 -o /dev/null \
    -w "%{http_code} %{time_connect}s %{time_appconnect}s" "https://$h/" 2>/dev/null || echo "FAIL")
  echo "$h -> $t"
done
```

> **安全红线**：若 `ps` 发现未知高 CPU 进程、`authorized_keys` 存在未知公钥或 `crontab` 含陌生守护任务，说明机器已被 root 入侵，必须先在云控制台重装干净系统。

---

## 2. Debian 11 归档软件源修复（按需）

若 Debian 11（bullseye）执行 `apt-get update/install` 报 404（exit 100），切换至官方归档源：

```bash
cat <<'EOF' > /etc/apt/sources.list
deb http://archive.debian.org/debian bullseye main contrib non-free
deb http://archive.debian.org/debian bullseye-updates main contrib non-free
deb http://archive.debian.org/debian-security bullseye-security main contrib non-free
EOF
echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/99no-check-valid-until
apt-get update -qq
```

---

## 3. 阶段 2：基础加固（Swap / BBR / fail2ban / SSH 公钥闭环）

### 3.1 Swap + BBR + fail2ban

```bash
DEBIAN_FRONTEND=noninteractive apt-get install -y -qq curl unzip openssl fail2ban ca-certificates

# 1GB Swap（已有则跳过）
if ! swapon --show | grep -q .; then
  fallocate -l 1G /swapfile || dd if=/dev/zero of=/swapfile bs=1M count=1024
  chmod 600 /swapfile && mkswap /swapfile >/dev/null && swapon /swapfile
  grep -q '/swapfile' /etc/fstab || echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi

# BBR
cat <<'EOF' > /etc/sysctl.d/90-bbr.conf
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
EOF
sysctl -p /etc/sysctl.d/90-bbr.conf >/dev/null

# fail2ban
cat <<'EOF' > /etc/fail2ban/jail.local
[DEFAULT]
bantime = 1h
findtime = 10m
maxretry = 4

[sshd]
enabled = true
EOF
systemctl enable --now fail2ban
```

### 3.2 SSH 公钥零锁死加固流程

1. **写入本机公钥**：
   ```bash
   mkdir -p /root/.ssh && chmod 700 /root/.ssh
   touch /root/.ssh/authorized_keys
   grep -Fqx '<LOCAL_PUB_KEY>' /root/.ssh/authorized_keys || echo '<LOCAL_PUB_KEY>' >> /root/.ssh/authorized_keys
   chmod 600 /root/.ssh/authorized_keys
   ```
2. **先测试纯私钥免密登录**（不传密码、禁用 agent）：确认返回 `whoami = root` 后才继续第 3 步。
3. **禁用密码认证**：
   ```bash
   mkdir -p /etc/ssh/sshd_config.d
   cat <<'EOF' > /etc/ssh/sshd_config.d/99-hardening.conf
   PubkeyAuthentication yes
   PasswordAuthentication no
   ChallengeResponseAuthentication no
   PermitRootLogin prohibit-password
   MaxAuthTries 3
   LoginGraceTime 30
   ClientAliveInterval 60
   ClientAliveCountMax 3
   EOF
   grep -q '^Include /etc/ssh/sshd_config.d/' /etc/ssh/sshd_config || echo 'Include /etc/ssh/sshd_config.d/*.conf' >> /etc/ssh/sshd_config
   sed -i 's/^PasswordAuthentication yes/# PasswordAuthentication yes/' /etc/ssh/sshd_config
   sshd -t && systemctl reload ssh
   sshd -T | grep -E '^(passwordauthentication|pubkeyauthentication|permitrootlogin|maxauthtries) '
   ```
4. **双向复验**：
   - 纯私钥新会话 → 必须登录成功；
   - 纯密码新会话 → 必须触发 `AuthenticationException` 被拒绝。

### 3.3 配置本机 `~/.ssh/config`（适配 Antigravity SSH Host）

```sshconfig
Host <HOST_ALIAS>
  HostName <VPS_IP>
  Port 22
  User root
  IdentityFile ~/.ssh/id_rsa
  IdentitiesOnly yes
  ServerAliveInterval 30
  ServerAliveCountMax 3

Host <HOST_ALIAS>-proxy
  HostName <VPS_IP>
  Port 22
  User root
  IdentityFile ~/.ssh/id_rsa
  IdentitiesOnly yes
  ServerAliveInterval 30
  ServerAliveCountMax 3
  ProxyCommand "<GIT_DIR>\mingw64\bin\connect.exe" -S 127.0.0.1:7890 %h %p
```

Windows 下必须修复权限（否则 OpenSSH 报 `Bad owner or permissions`）：
```powershell
icacls "$env:USERPROFILE\.ssh\config" /inheritance:r /grant:r "${env:USERNAME}:(F)" "SYSTEM:(F)"
```

---

## 4. 阶段 3：单进程纯净 Xray-core（TCP 443 CF CDN + TCP 8443 REALITY）

### 4.1 安装官方固定版本 Xray 并签发 10 年 ECDSA SAN 证书

```bash
mkdir -p /usr/local/bin /usr/local/share/xray /etc/xray
curl -fL --retry 2 --connect-timeout 15 -o /tmp/xray.zip \
  https://github.com/XTLS/Xray-core/releases/download/v26.7.28/Xray-linux-64.zip
echo "8195d909f1109b8f3d99eefe401a3c451d7bf4af71f24d3815420f77e5dd2a40  /tmp/xray.zip" | sha256sum -c -
unzip -o -q /tmp/xray.zip -d /tmp/xray-unpack
install -m 755 /tmp/xray-unpack/xray /usr/local/bin/xray
install -m 644 /tmp/xray-unpack/geoip.dat /usr/local/share/xray/geoip.dat
install -m 644 /tmp/xray-unpack/geosite.dat /usr/local/share/xray/geosite.dat
rm -rf /tmp/xray.zip /tmp/xray-unpack

openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
  -keyout /etc/xray/key.pem -out /etc/xray/cert.pem -days 3650 \
  -subj "/CN=<SUBDOMAIN>" -addext "subjectAltName=DNS:<SUBDOMAIN>" 2>/dev/null
chmod 600 /etc/xray/key.pem && chmod 644 /etc/xray/cert.pem

# 生成 REALITY X25519 密钥对
/usr/local/bin/xray x25519
```

### 4.2 `/etc/xray/config.json` 模板

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "tag": "vless-ws-tls",
      "listen": "0.0.0.0",
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [{ "id": "<WS_UUID>", "email": "cf-ws" }],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "ws",
        "security": "tls",
        "tlsSettings": {
          "serverName": "<SUBDOMAIN>",
          "minVersion": "1.2",
          "alpn": ["h2", "http/1.1"],
          "certificates": [
            { "certificateFile": "/etc/xray/cert.pem", "keyFile": "/etc/xray/key.pem" }
          ]
        },
        "wsSettings": {
          "path": "/ws-<RANDOM_HEX_16>",
          "headers": { "Host": "<SUBDOMAIN>" },
          "heartbeatPeriod": 25
        },
        "sockopt": {
          "tcpKeepAliveInterval": 30,
          "tcpKeepAliveIdle": 60,
          "tcpNoDelay": true,
          "trustedXForwardedFor": ["X-Forwarded-For"]
        }
      },
      "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] }
    },
    {
      "tag": "vless-reality-direct",
      "listen": "0.0.0.0",
      "port": 8443,
      "protocol": "vless",
      "settings": {
        "clients": [{ "id": "<REALITY_UUID>", "flow": "xtls-rprx-vision", "email": "reality" }],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "sockopt": {
          "tcpKeepAliveInterval": 30,
          "tcpKeepAliveIdle": 60,
          "tcpNoDelay": true
        },
        "realitySettings": {
          "show": false,
          "dest": "<BEST_SNI>:443",
          "xver": 0,
          "serverNames": ["<BEST_SNI>"],
          "privateKey": "<X25519_PRIVATE_KEY>",
          "minClientVer": "1.0.0",
          "shortIds": ["<SHORT_ID_16>"]
        }
      },
      "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] }
    }
  ],
  "outbounds": [
    { "protocol": "freedom", "tag": "direct" },
    { "protocol": "blackhole", "tag": "block" }
  ]
}
```

配置校验并启动 `systemd` 服务（`/etc/systemd/system/xray.service`）：
```bash
/usr/local/bin/xray run -test -config /etc/xray/config.json
systemctl enable --now xray.service
ss -tlnp | grep -E ':(443|8443) '
```

---

## 5. 可选：限速版 Hysteria2（UDP 8443，与 TCP 8443 零冲突）

```bash
curl -fL --retry 2 --connect-timeout 15 -o /usr/local/bin/hysteria \
  https://github.com/apernet/hysteria/releases/latest/download/hysteria-linux-amd64
chmod 755 /usr/local/bin/hysteria

cat <<'EOF' > /etc/sysctl.d/91-hysteria2-udp.conf
net.core.rmem_max=16777216
net.core.wmem_max=16777216
EOF
sysctl -p /etc/sysctl.d/91-hysteria2-udp.conf >/dev/null

install -d -m 700 /etc/hysteria
cat <<'EOF' > /etc/hysteria/config.yaml
listen: :8443
tls:
  cert: /etc/xray/cert.pem
  key: /etc/xray/key.pem
auth:
  type: password
  password: <HY2_PASSWORD>
bandwidth:
  up: 100 mbps
  down: 200 mbps
masquerade:
  type: proxy
  proxy:
    url: https://www.bing.com/
    rewriteHost: true
EOF
chmod 600 /etc/hysteria/config.yaml
```

> **为什么必须限速**：未限速的 Hysteria2 Brutal 拥塞控制会暴力发包，极易触发运营商 UDP QoS 断流或连带把同一公网 IP 拖入 2–5 分钟临时黑洞。
