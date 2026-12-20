# ours/ — 本项目自用的 tsubasa 服务端部署模板（2026-12-20 优化版）

配合 `yamabiko` fork 的 `ours/` 客户端模板使用。适用于 Debian/Ubuntu（root）。

## 部署步骤

### 1. DNS
在 Cloudflare 添加子域名 A 记录，指向服务器 IP，**关闭小黄云（仅 DNS / 灰云）**。
示例：`nj.example.com` → `YOUR_SERVER_IP`。确认 80/443 空闲（证书 HTTP-01 需要 80）。

### 2. 证书（Let's Encrypt，acme.sh）
```bash
apt-get update -qq && apt-get install -y -qq socat curl
curl -fsSL https://raw.githubusercontent.com/acmesh-official/acme.sh/master/acme.sh -o /tmp/acme.sh
cd /tmp && ./acme.sh --install -m you@example.com
/root/.acme.sh/acme.sh --set-default-ca --server letsencrypt
/root/.acme.sh/acme.sh --issue --standalone -d nj.example.com --keylength ec-384 --server letsencrypt
mkdir -p /etc/tsubasa/tls
/root/.acme.sh/acme.sh --install-cert -d nj.example.com --ecc \
  --fullchain-file /etc/tsubasa/tls/fullchain.pem \
  --key-file /etc/tsubasa/tls/key.pem \
  --reloadcmd "systemctl restart tsubasa-tun"
chmod 600 /etc/tsubasa/tls/key.pem; chmod 644 /etc/tsubasa/tls/fullchain.pem
```

### 3. 程序（tsubasa v300.04，校验 SHA256）
```bash
mkdir -p /opt/tsubasa/dl && cd /opt/tsubasa/dl
base=https://github.com/AFK-in-RL/tsubasa/releases/download/v300.04
curl -fsSL -o tsubasa-300.04-linux-amd64.tar.gz "$base/tsubasa-300.04-linux-amd64.tar.gz"
curl -fsSL -o SHA256SUMS-300.04 "$base/SHA256SUMS-300.04"
sha256sum -c <(grep linux-amd64 SHA256SUMS-300.04)   # 必须 OK
tar xzf tsubasa-300.04-linux-amd64.tar.gz -C /opt/tsubasa
install -m755 /opt/tsubasa/tsubasa-300.04-linux-amd64/tsubasa-tun /usr/local/bin/tsubasa-tun
```

### 4. 配置与启动
```bash
install -d -m755 /etc/tsubasa
cp ours/exit.toml.example /etc/tsubasa/exit.toml
# 写入密码（随机长密码）
printf 'TSUBASA_PASSWORD=%s\nTSUBASA_FLAGS=-config /etc/tsubasa/exit.toml\n' "$(openssl rand -base64 32 | tr -d '/+=' | head -c 43)" > /etc/tsubasa/tun.env
chmod 600 /etc/tsubasa/tun.env
cp ours/tsubasa-tun.service /etc/systemd/system/tsubasa-tun.service
systemctl daemon-reload && systemctl enable --now tsubasa-tun
```

> 关键点：systemd 单元必须包含 `CAP_NET_BIND_SERVICE`，否则绑定 443 会报 `bind: permission denied`。

### 5. 验证
```bash
systemctl is-active tsubasa-tun
ss -tulnp | grep tsubasa-tun    # 应看到 udp 443-450 与 tcp 443
journalctl -u tsubasa-tun -n 5   # 应看到 dual server: UDP :443-450 + TCP :443 (tls=true)
openssl x509 -in /etc/tsubasa/tls/fullchain.pem -noout -subject -dates
```

### 6. 客户端
见 yamabiko fork 的 `ours/README.md`：替换 `yamabiko.toml.example` 中的密码、IP、域名即可。

## 常见问题

- **443 绑定失败**：检查 systemd 单元是否有 `CAP_NET_BIND_SERVICE`。
- **UDP 被运营商限速/阻断**：客户端 `transport = "auto"` 会在 8 秒后自动切到 TCP/TLS 443；TCP 回退能通但慢，是保命线。
- **证书续期**：acme.sh 的 cron 每天检查，续期后通过 `--reloadcmd` 自动重启 tsubasa-tun（断 3-5 秒）。
- **多台设备同时在线**：服务端因 `tcp-listen` 已进入 multi 模式；不同设备使用不同 `tun-addr`（10.9.0.2/10.9.0.3…），并建议用 `peers = "/etc/tsubasa/peers.toml"` 给每台独立密码。
- **安全**：密码用 43 位随机；`control` 只绑 127.0.0.1；节点链接不要外传；SSH 建议改密钥登录。
