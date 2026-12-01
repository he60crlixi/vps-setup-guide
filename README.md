# 海外 VPS 自建代理搭建与避坑终极攻略（双 ISP + Hysteria2 + Xray Reality + WARP IPv6 + 实时流量订阅）

> **说明**：本文档沉淀自实战配置与多轮排错经验，所有 IP、密码、UUID、密钥与订阅路径均已脱敏为占位符，可直接公开存档或在新购 VPS 时按步骤 100% 复现，避开 95% 以上的新手与进阶深坑。

---

## 目录

1. [阶段一：买前避坑与选机检查清单](#阶段一买前避坑与选机检查清单)
2. [阶段二：开机黄金 24 小时验收（留、换 IP 还是退）](#阶段二开机黄金-24-小时验收留换-ip-还是退)
3. [阶段三：系统初始化与底层性能调优](#阶段三系统初始化与底层性能调优)
4. [阶段四：核心服务部署（Xray 443 + 8443 + WARP IPv6 根治谷歌送中）](#阶段四核心服务部署xray-443--8443--warp-ipv6-根治谷歌送中)
5. [阶段五：Hysteria2（UDP 8443）晚高峰抗丢包加速](#阶段五hysteria2udp-8443晚高峰抗丢包加速)
6. [阶段六：正式 Let's Encrypt IP 证书 + Nginx HTTPS 订阅 + 实时双向流量进度条](#阶段六正式-lets-encrypt-ip-证书--nginx-https-订阅--实时双向流量进度条)
7. [阶段七：客户端防坑配置（Clash Verge / v2rayN / Proxifier / Firefox）](#阶段七客户端防坑配置clash-verge--v2rayn--proxifier--firefox)
8. [阶段八：15 个实战踩坑速查表](#阶段八15-个实战踩坑速查表)
9. [阶段九：日常运维常用命令速查](#阶段九日常运维常用命令速查)

---

## 阶段一：买前避坑与选机检查清单

### 1. 选商家必查项
* **剥离 AFF 软文**：搜索引擎和 GitHub 排在前面的 VPS 测评绝大多数带推广返佣（AFF），买前务必去 **NodeSeek / V2EX / HostLoc** 搜“商家名 + 避雷/退款/翻车”。
* **看清流量计费口径**：绝大多数商家为 **双向统计（上传 + 下载合并计算）**。代理看视频时流量按 2 倍消耗——标称 `600 GB 双向` ≈ 实际可用 **`300 GB/月`**（4K 视频约 7–11 GB/小时）。
* **看清退款细则**：特价年付产品下单前确认“48 小时退款”是**原路退回**还是**仅退站内余额**；尽量先月付试水，或卡在 48 小时内完成晚高峰实测。
* **系统镜像选择**：**首选 Debian 12（Bookworm）**，不要选已过 LTS 生命周期的 Debian 11。

### 2. 线路与 IP 档次对照
| 维度 | 适用场景 | 说明与注意 |
| :--- | :--- | :--- |
| **AS4837（联通骨干）** | 性价比主力 | 联通宽带友好；移动/电信晚高峰丢包可达 10%–20%，**TCP 易瘫痪，但配合 Hysteria2（UDP）可拉满 4K** |
| **AS9929 / CN2 GIA / CMIN2** | 全天候高稳定 | 电信认准 CN2 GIA、联通认准 9929、移动认准 CMIN2；晚高峰低丢包，价格翻倍 |
| **双 ISP 住宅原生 IP** | 境外交易、软件付费、TikTok、流媒体、AI | 机房挂靠的家宽属性 IP，过风控远强于普通机房；注意看标题区分，避免错买成普通机房原生 IP |
| **廉价机房 IP（如 RackNerd）** | 低预算普通代理/玩具机 | 年付 ¥75 左右便宜稳定，但多为 ColoCrossing 等高风控机房段，不适合严苛外卡支付与养号 |

---

## 阶段二：开机黄金 24 小时验收（留、换 IP 还是退）

大多数 VPS 仅支持**开机 24 小时内免费换黑名单 IP**，以及 **48 小时内无条件退款**。拿到机器后立刻按顺序测完以下 5 项：

### 1. 核对配置 & 立刻修改密码
```bash
cat /etc/os-release && uname -r && nproc && free -h && df -h /
passwd   # 立刻改掉初始 root 密码！
```

### 2. IP 纯净度、双 ISP 属性与流媒体解锁体检
```bash
bash <(curl -sL IP.Check.Place) -y -4
```
**验收标准**：
* **IP 属性**：确认 `IPinfo` / `ipregistry` 确实显示为家宽/ISP（若买的双 ISP 却全显示 Hosting，立刻找客服）。
* **风险分**：`Scamalytics < 20`、`IP2Location < 33`、黑名单库绝大多数正常、`代理/VPN/滥用` 为 `否` 即为优质干净 IP。
* **解锁状态**：核对 TikTok、Netflix、Disney+、ChatGPT、YouTube 地区。

### 3. 三网回程路由验证（防货不对板）
```bash
curl -sL https://raw.githubusercontent.com/zhanghanyun/backtrace/main/install.sh -o /tmp/bt.sh && sh /tmp/bt.sh && rm -f /tmp/bt.sh
```
确认北京/上海/广州/成都三网回程均走你购买的优化线路（如 `联通4837` / `联通9929` / `CN2 GIA` / `CMIN2`）。

### 4. 谷歌“送中”专项实测
很多双 ISP IP 欺诈分很低，但因前任租户或同 C 段邻居开了定位，导致被 Google 判为中国大陆（“送中”）：
```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/131.0.0.0 Safari/537.36"
# 1) 看是否 302 强制跳转 google.com.hk（跳转即送中）
curl -sS -o /dev/null -w "google HTTP=%{http_code} REDIR=%{redirect_url}\n" -A "$UA" "https://www.google.com/"
# 2) 看 YouTube Premium 是否被拦截（返回 not available 即送中）
curl -sSL -A "$UA" -H "Accept-Language: en-US,en;q=0.9" "https://www.youtube.com/premium" | grep -qi "not available in your country" && echo "YT_BLOCKED" || echo "YT_OK"
# 3) 看 Gemini 网页版地区可用标记（45631641:true 为可用）
curl -sSL -A "$UA" "https://gemini.google.com/app" | grep -oE '.{0,10}45631641.{0,10}' | head -n 1
```
> **权衡建议**：如果 IP 的 Scamalytics 分数很低（如 ≤15）且 TikTok/Netflix/ChatGPT 全绿，**仅谷歌送中时不要盲目换 IP**（容易换到欺诈分更高的脏 IP），直接用后文的 **WARP IPv6 分流** 即可零成本根治！

### 5. 晚高峰（20:00–23:00）本机直连验收
在本地电脑执行 `ping -n 20 <VPS_IP>`，观察晚高峰丢包与延迟；装好代理后务必在 **20:00–23:00** 实测 4K 视频播放。

---

## 阶段三：系统初始化与底层性能调优

### 1. 时区与 NTP 时间同步（极其重要！）
> **踩坑警示**：VPS 系统时间若偏差超过 30 秒，**XTLS-Reality 握手 100% 失败**；若时间快于真实时间，Let's Encrypt 证书 `notBefore` 在未来会导致客户端报 SSL 错误。
```bash
timedatectl set-timezone Asia/Shanghai
timedatectl set-ntp true
timedatectl status
```

### 2. 添加 1GB Swap 虚拟内存（防 512MB/1GB 小内存 OOM）
```bash
if [ ! -f /swapfile ] && [ "$(swapon --show | wc -l)" -eq 0 ]; then
  fallocate -l 1G /swapfile || dd if=/dev/zero of=/swapfile bs=1M count=1024 status=none
  chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi
```

### 3. 开启 BBR + fq + 64MB TCP 缓冲区
```bash
cat > /etc/sysctl.d/99-vps-tune.conf <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.core.rmem_max=67108864
net.core.wmem_max=67108864
net.ipv4.tcp_rmem=4096 87380 67108864
net.ipv4.tcp_wmem=4096 65536 67108864
net.ipv4.tcp_notsent_lowat=16384
net.ipv4.tcp_window_scaling=1
net.ipv4.tcp_fastopen=3
EOF
DEV=$(ip route | awk '/default/ {print $5; exit}')
[ -n "$DEV" ] && tc qdisc replace dev "$DEV" root fq || true
sysctl --system
```

### 4. 基础防火墙（UFW）与防爆破（Fail2ban）
```bash
apt update && apt install -y ufw fail2ban
ufw allow <SSH_PORT>/tcp   # 务必先放行你的 SSH 端口（如 22 或自定义端口）！
ufw allow 80/tcp           # Let's Encrypt IP 证书自动续期必开
ufw allow 443/tcp          # Xray VLESS + Reality
ufw allow 8443/tcp         # Xray VLESS + 标准 TLS 备用
ufw allow 8443/udp         # Hysteria2 高速 UDP
ufw allow 2096/tcp         # Nginx HTTPS 订阅端口
ufw --force enable
systemctl enable --now fail2ban
```

---

## 阶段四：核心服务部署（Xray 443 + 8443 + WARP IPv6 根治谷歌送中）

### 核心架构设计思路
```text
客户端 ──(Hysteria2 UDP 8443)──▶ 本地 SOCKS5 (127.0.0.1:10891，开启 SNI 嗅探) ──┐
客户端 ──(VLESS Reality 443)───▶ 3 个独立用户 (smart / direct / warp) ──────────┼──▶ Xray 路由引擎
客户端 ──(VLESS TLS 8443)──────▶ 通用兼容兜底 (复用 Let's Encrypt IP 证书) ────┘         │
                                                                                         ├─ googlevideo/gvt1/gvt2 ──▶ Direct (满速 4K！)
                                                                                         ├─ Google/YouTube/Gemini ──▶ WARP IPv6 (美区零验证码！)
                                                                                         └─ 支付/TikTok/Netflix/AI ─▶ Direct (保留双 ISP 原生 IP！)
```

### 1. 安装官方 Xray-core 与依赖
```bash
apt update && apt install -y curl unzip openssl python3 wireguard-tools
bash -c "$(curl -fsSL https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

### 2. 注册免费 Cloudflare WARP（获取 WireGuard 密钥与 reserved）
```bash
python3 - <<'PYEOF'
import base64, json, subprocess, urllib.request, os

priv = subprocess.check_output(["wg", "genkey"]).decode().strip()
pub = subprocess.check_output(["wg", "pubkey"], input=(priv + "\n").encode()).decode().strip()

payload = json.dumps({
    "key": pub, "install_id": "", "fcm_token": "",
    "tos": "2026-01-01T00:00:00.000Z", "model": "PC",
    "serial_number": "", "locale": "en_US"
}).encode()

req = urllib.request.Request(
    "https://api.cloudflareclient.com/v0a2158/reg",
    data=payload,
    headers={"Content-Type": "application/json; charset=UTF-8", "User-Agent": "okhttp/3.12.1", "CF-Client-Version": "a-6.11-2223"},
    method="POST"
)
with urllib.request.urlopen(req, timeout=20) as resp:
    cfg = json.loads(resp.read().decode())["config"]

os.makedirs("/usr/local/etc/xray", exist_ok=True)
with open("/usr/local/etc/xray/warp.json", "w") as f:
    json.dump({
        "private_key": priv,
        "peer_public_key": cfg["peers"][0]["public_key"],
        "v4": cfg["interface"]["addresses"]["v4"],
        "v6": cfg["interface"]["addresses"]["v6"],
        "reserved": list(base64.b64decode(cfg["client_id"]))
    }, f, indent=2)
print("WARP registered successfully.")
PYEOF
```

### 3. 生成 Reality 密钥与 UUID（注意新版 Xray 字段名！）
```bash
/usr/local/bin/xray uuid      # 重复运行生成 4 个 UUID（smart / direct / warp / tls）
/usr/local/bin/xray x25519    # 注意：Xray v26+ 中公钥字段名已变为 Password (PublicKey)
openssl rand -hex 8           # 生成 16 位 ShortId
```
> **SNI 伪装目标避坑**：不要用 `www.apple.com`（Xray 启动会警告高封锁风险）或不稳定 Anycast 站，优先选用实测支持 TLS 1.3 + H2 且零告警的目标（例如 `addons.mozilla.org`）。

### 4. `/usr/local/etc/xray/config.json` 关键配置要点
```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "tag": "vless-reality-443",
      "listen": "0.0.0.0",
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "<UUID_SMART>",  "email": "smart",  "flow": "xtls-rprx-vision" },
          { "id": "<UUID_DIRECT>", "email": "direct", "flow": "xtls-rprx-vision" },
          { "id": "<UUID_WARP>",   "email": "warp",   "flow": "xtls-rprx-vision" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "addons.mozilla.org:443",
          "xver": 0,
          "serverNames": ["addons.mozilla.org"],
          "privateKey": "<REALITY_PRIVATE_KEY>",
          "shortIds": ["<SHORT_ID>"]
        }
      },
      "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] }
    },
    {
      "tag": "vless-tls-8443",
      "listen": "0.0.0.0",
      "port": 8443,
      "protocol": "vless",
      "settings": {
        "clients": [{ "id": "<UUID_TLS>", "email": "smart" }],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "tls",
        "tlsSettings": {
          "serverName": "<VPS_IP>",
          "minVersion": "1.2",
          "certificates": [
            {
              "certificateFile": "/etc/ssl/ipcert/fullchain.pem",
              "keyFile": "/etc/ssl/ipcert/privkey.pem"
            }
          ]
        }
      },
      "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] }
    },
    {
      "tag": "hy2-smart-in",
      "listen": "127.0.0.1",
      "port": 10891,
      "protocol": "socks",
      "settings": { "udp": true },
      "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"], "routeOnly": false }
    }
  ],
  "outbounds": [
    {
      "tag": "direct",
      "protocol": "freedom",
      "streamSettings": { "sockopt": { "domainStrategy": "UseIPv4" } }
    },
    {
      "tag": "warp",
      "protocol": "wireguard",
      "settings": {
        "secretKey": "<WARP_PRIVATE_KEY>",
        "address": ["<WARP_V4>/32", "<WARP_V6>/128"],
        "peers": [
          {
            "publicKey": "<WARP_PEER_PUBLIC_KEY>",
            "allowedIPs": ["0.0.0.0/0", "::/0"],
            "endpoint": "162.159.192.1:2408",
            "keepAlive": 25
          }
        ],
        "reserved": [0, 0, 0],
        "mtu": 1280,
        "noKernelTun": true,
        "domainStrategy": "ForceIPv6"
      }
    },
    { "tag": "block", "protocol": "blackhole" }
  ],
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      { "type": "field", "user": ["direct"], "outboundTag": "direct" },
      { "type": "field", "user": ["warp"],   "outboundTag": "warp" },
      {
        "type": "field",
        "domain": ["domain:googlevideo.com", "domain:gvt1.com", "domain:gvt2.com"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "inboundTag": ["vless-reality-443", "vless-tls-8443", "hy2-smart-in"],
        "domain": [
          "geosite:google", "geosite:youtube",
          "domain:google.com", "domain:google.com.hk",
          "domain:googleapis.com", "domain:googleusercontent.com", "domain:gstatic.com",
          "domain:youtube.com", "domain:youtu.be", "domain:ytimg.com", "domain:ggpht.com",
          "domain:gemini.google.com", "domain:aistudio.google.com",
          "domain:generativelanguage.googleapis.com", "domain:notebooklm.google.com",
          "domain:deepmind.google", "domain:labs.google", "domain:play.google.com", "domain:g.co"
        ],
        "outboundTag": "warp"
      },
      {
        "type": "field",
        "inboundTag": ["vless-reality-443", "vless-tls-8443", "hy2-smart-in"],
        "outboundTag": "direct"
      }
    ]
  }
}
```
> **3 个价值千金的核心细节**：
> 1. `hy2-smart-in` **必须开启 `sniffing: true`**，否则 Hysteria2 转发过来的 Google 域名不会被识别，直接送中；
> 2. `warp` 必须配 **`noKernelTun: true` + `domainStrategy: "ForceIPv6"` + `keepAlive: 25`**：既兼容纯 IPv4 VPS，又能彻底消除 WARP 共享 IPv4 在 Google 搜索上的 `429 /sorry/index` 验证码；
> 3. `googlevideo.com` 规则必须放在 `geosite:youtube` **前面**，让 4K 视频流直出 100Mbps 机房口，不被 WARP 拖慢。

---

## 阶段五：Hysteria2（UDP 8443）晚高峰抗丢包加速

> **实战对比**：晚高峰 15% 丢包环境下，传统 TCP Reality 跌到 `0.20 Mbps`，而 Hysteria2 依然能拉出 **`40+ Mbps`**，流畅扛住 4K 60fps！

```bash
bash <(curl -fsSL https://get.hy2.sh/)
usermod -aG xray hysteria   # 允许 hysteria 进程读取 Let's Encrypt 私钥
```

`/etc/hysteria/config.yaml`：
```yaml
listen: :8443

tls:
  cert: /etc/ssl/ipcert/fullchain.pem
  key: /etc/ssl/ipcert/privkey.pem

auth:
  type: password
  password: <HY2_PASSWORD>

bandwidth:
  up: 100 mbps
  down: 100 mbps

quic:
  initStreamReceiveWindow: 8388608
  maxStreamReceiveWindow: 8388608
  initConnReceiveWindow: 20971520
  maxConnReceiveWindow: 20971520

outbounds:
  - name: smart
    type: socks5
    socks5:
      addr: 127.0.0.1:10891
```
启动：`systemctl enable --now hysteria-server`

---

## 阶段六：正式 Let's Encrypt IP 证书 + Nginx HTTPS 订阅 + 实时双向流量进度条

### 1. 为什么必须用正式 HTTPS 订阅（而不是明文 HTTP）？
* 新版 **v2rayN** 会把 `http://` 订阅标为“不安全”；
* Python 简易 `http.server` 默认 `HTTP/1.0`，会导致 Clash Verge 的 `reqwest` 报 `connection closed before message completed`；
* 使用 **Let's Encrypt 6 天短周期 IP 正式证书**（无需买域名！）+ **Nginx HTTP/2**，Windows/安卓/iOS 全平台系统 CA 原生信任，且自动续期！

### 2. Nginx + acme.sh 签发自动续期 IP 证书
```bash
apt install -y nginx socat cron
mkdir -p /var/www/acme /etc/ssl/ipcert

cat > /etc/nginx/sites-available/default <<'EOF'
server {
    listen 80 default_server;
    server_name _;
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/acme;
        default_type "text/plain";
    }
    location / { return 404; }
}
EOF
systemctl enable --now nginx

curl -fsSL https://get.acme.sh | sh
/root/.acme.sh/acme.sh --set-default-ca --server letsencrypt
/root/.acme.sh/acme.sh --issue -d <VPS_IP> --webroot /var/www/acme --server letsencrypt --certificate-profile shortlived --days 3 --force
/root/.acme.sh/acme.sh --install-cert -d <VPS_IP> \
  --fullchain-file /etc/ssl/ipcert/fullchain.pem \
  --key-file /etc/ssl/ipcert/privkey.pem \
  --reloadcmd "chgrp xray /etc/ssl/ipcert/privkey.pem && chmod 640 /etc/ssl/ipcert/privkey.pem && chmod 644 /etc/ssl/ipcert/fullchain.pem && systemctl reload nginx && systemctl restart xray && systemctl restart hysteria-server"
```

### 3. 给 Clash / V2Ray 订阅加上“实时双向流量进度条”
* Clash Verge 订阅卡片的已用/总量和到期时间，由 HTTP 响应头提供：
  ```http
  Subscription-Userinfo: upload=<TX_BYTES>; download=<RX_BYTES>; total=<TOTAL_BYTES>; expire=<UNIX_TS>
  Profile-Update-Interval: 6
  ```
* 在 VPS 上跑一个轻量本地后端 `sub-quota.service`（监听 `127.0.0.1:8091`），读取 `/sys/class/net/<DEV>/statistics/{rx_bytes,tx_bytes}` 并每分钟持久化到 `/var/lib/sub-quota/state.json`（按账单日每月自动清零，重启不丢数据），由 Nginx `2096` 端口通过随机私密路径反代：
  * Clash 订阅：`https://<VPS_IP>:2096/<SECRET_PATH>/clash.yaml`
  * V2Ray 订阅：`https://<VPS_IP>:2096/<SECRET_PATH>/v2ray.txt`（Base64 编码的节点链接列表）

---

## 阶段七：客户端防坑配置（Clash Verge / v2rayN / Proxifier / Firefox）

### 1. Clash（Mihomo / Clash Verge Rev）终极防坑 YAML 模板
> **三大必配项**：
> 1. **防 DNS / ECS 子网泄露**：`nameserver-policy` 仅让 `geosite:cn,private` 走国内 DoH，默认 `nameserver` 强制走 `1.1.1.1#PROXY`（Cloudflare 无 ECS，彻底杜绝暴露国内移动/电信/阿里 DNS 和本地子网）！
> 2. **Mihomo v1.19+ 连 Xray v26+ 必加**：`reality-opts` 里必须写 **`support-x25519mlkem768: true`**，否则必报 `REALITY authentication failed`！
> 3. **拦截 QUIC 套娃**：规则第一行加 `AND,((NETWORK,UDP),(DST-PORT,443)),REJECT`。

```yaml
mixed-port: 7897
allow-lan: false
mode: rule
log-level: info
ipv6: false
external-controller: 127.0.0.1:9097

dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "localhost.ptlogin2.qq.com"
    - "+.msftconnecttest.com"
    - "+.msftncsi.com"
    - "time.*.com"
    - "ntp.*.com"
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  proxy-server-nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query
  direct-nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query
  nameserver-policy:
    "geosite:cn,private":
      - https://dns.alidns.com/dns-query
      - https://doh.pub/dns-query
  nameserver:
    - https://1.1.1.1/dns-query#PROXY
    - https://1.0.0.1/dns-query#PROXY

proxies:
  - name: "US-双ISP-Hysteria2高速(4K首选)"
    type: hysteria2
    server: <VPS_IP>
    port: 8443
    password: "<HY2_PASSWORD>"
    sni: <VPS_IP>
    up: "50 Mbps"
    down: "100 Mbps"

  - name: "US-双ISP-谷歌解锁(Reality)"
    type: vless
    server: <VPS_IP>
    port: 443
    uuid: <UUID_SMART>
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: addons.mozilla.org
    client-fingerprint: chrome
    reality-opts:
      public-key: <REALITY_PUBLIC_KEY>
      short-id: <SHORT_ID>
      support-x25519mlkem768: true

  - name: "US-双ISP-谷歌解锁(TLS通用)"
    type: vless
    server: <VPS_IP>
    port: 8443
    uuid: <UUID_TLS>
    network: tcp
    tls: true
    udp: true
    servername: <VPS_IP>
    client-fingerprint: chrome

proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "US-双ISP-Hysteria2高速(4K首选)"
      - "US-双ISP-谷歌解锁(Reality)"
      - "US-双ISP-谷歌解锁(TLS通用)"
      - DIRECT

rules:
  - AND,((NETWORK,UDP),(DST-PORT,443)),REJECT
  - GEOSITE,google,PROXY
  - GEOIP,google,PROXY
  - GEOSITE,youtube,PROXY
  - GEOIP,LAN,DIRECT,no-resolve
  - DOMAIN-SUFFIX,cn,DIRECT
  - GEOSITE,cn,DIRECT
  - GEOIP,cn,DIRECT
  - MATCH,PROXY
```

### 2. Proxifier + Clash（纯后端）+ Firefox（ZeroOmega）分工法则
如果你希望系统默认不走代理，仅指定软件和指定网站走代理：
1. **Clash Verge**：关闭 TUN、关闭系统代理，仅保持运行监听 `127.0.0.1:7897`；
2. **Proxifier**：`Default = Direct`，只给需要代理的桌面应用加规则指向 `SOCKS5 127.0.0.1:7897`（**不要**加 `firefox.exe`）；
3. **Firefox + ZeroOmega**：代理情景模式协议选 **`SOCKS5`**（`127.0.0.1:7897`），确认 `about:config` 中 `network.proxy.socks_remote_dns = true`；
4. **⚠️ Firefox DoH 避大坑**：火狐“基于 HTTPS 的 DNS”**千万不要全局选 Cloudflare 最大保护**，否则直连 B 站、淘宝等国内网站时会被解析到美国海外 CDN！应改为**国内加密 DoH（`https://dns.alidns.com/dns-query`）或关闭**（走 ZeroOmega SOCKS5 的境外网站仍会自动由远程代理加密解析，零泄露）。

### 3. 火狐隐私与境外交易防风控清单
* 务必使用**国际正式版 Firefox**（不要用中国版 `firefox.com.cn`）；
* 关闭 WebRTC 防止穿透代理泄漏真实公网/内网 IP（`about:config` → `media.peerconnection.enabled = false`，或 `media.peerconnection.ice.proxy_only_if_behind_proxy = true`）；
* **不要开 `Chrome Mask` 这类伪装 UA 插件**（UA 说自己是 Chrome、底层 TLS/JS 指纹却是 Firefox，支付风控直接判异常）；
* **境外交易/绑外卡专用**：用 `about:profiles` 建一个**零油猴、零脚本猫、零下载器**的干净 Profile，需要极致对齐美西时区时可用 Windows 原生命令临时切换（零插件篡改痕迹）：
  ```cmd
  tzutil /s "Pacific Standard Time"   :: 切美国太平洋时区
  tzutil /s "China Standard Time"     :: 办完一秒切回北京时间
  ```
* 日常若只想在隐私窗口隐藏时区：`about:config` → `privacy.resistFingerprinting.pbmode = true`。

---

## 阶段八：15 个实战踩坑速查表

| # | 症状 / 报错 | 真正根因 | 一秒解法 |
| :--- | :--- | :--- | :--- |
| 1 | Clash 节点全 Timeout，日志报 `REALITY authentication failed` | Mihomo v1.19+ 连 Xray v26+ 缺抗量子参数 | `reality-opts` 增加 `support-x25519mlkem768: true` |
| 2 | v2rayN 导入订阅提示“不安全” | 用了明文 `http://` 订阅 | 用 `acme.sh` 签 Let's Encrypt IP 证书 + Nginx 配 `https://` |
| 3 | Clash 拉取远程订阅报 `connection closed before message completed` | Python 简易服务器默认 `HTTP/1.0` | 改用 Nginx `HTTP/1.1 + HTTP/2` 托管 |
| 4 | Hysteria2 很快，但 Google/YouTube 完全“送中” | Xray 接 Hysteria2 的本地 SOCKS5 入口没开 `sniffing` | 给 `hy2-smart-in` 加上 `"sniffing": {"enabled": true, "destOverride": ["http","tls","quic"]}` |
| 5 | 走 WARP 后 Google 搜索老弹 `429 /sorry/index` 人机验证 | WARP 共享 IPv4 被滥用严重 | WARP 出站改 `noKernelTun: true` + `domainStrategy: "ForceIPv6"` |
| 6 | 走 WARP 后 YouTube 4K 卡死（仅 1–2 Mbps） | `googlevideo.com` 媒体流被错送进 WARP | 在 Xray 路由最前面把 `googlevideo.com` 设为 `direct` |
| 7 | 晚高峰 TCP Reality 跌到 0.2 Mbps | 移动跨网联通 4837 晚高峰丢包 15%+ | 切 Hysteria2（UDP 8443）暴力抗丢包 |
| 8 | DNS 泄露测试出现国内子网（DNSECS）与移动/阿里 DNS | `clash.yaml` 默认 `nameserver` 全写了国内 DNS | 改为 `nameserver-policy` 分流，默认 `nameserver` 走 `1.1.1.1#PROXY` |
| 9 | 哔哩哔哩等国内站明明直连，却连到美国 IP | 火狐全局开了 Cloudflare DoH，B 站分了海外美国 CDN | 火狐 DoH 改国内 `https://dns.alidns.com/dns-query` 或关闭 |
| 10 | Proxifier 设了直连，火狐还是走美国 | 火狐 `ZeroOmega` 直连本机 `127.0.0.1:7897` 绕开了 Proxifier | 明确分工：Proxifier 管桌面软件，`ZeroOmega` 管火狐内部分流 |
| 11 | Xray 启动报 `www.apple.com` 容易被封 | 伪装目标选了敏感大站 | 换用 `addons.mozilla.org` 等稳定 TLS 1.3 + H2 目标 |
| 12 | `xray x25519` 脚本抓不到公钥 | Xray v26+ 把 `Public key:` 改名成了 `Password (PublicKey):` | 解析时同时匹配 `Public|Password` |
| 13 | 证书报 `notBefore` 在未来 / Reality 连不上 | VPS 系统时钟偏差大 | `timedatectl set-ntp true` |
| 14 | 境外站测 IP 城市有时洛杉矶、有时山景城、分数不一 | 各商业 IP 库独立维护；山景城常为 Google/WARP 出口 | 只要实战交易/解锁顺畅即可，不迷信单一打分站 |
| 15 | Windows PowerShell 管道传含中文的脚本到 Linux 报语法错 | PS5.1 默认 GBK 编码 | `Get-Content -Encoding UTF8` 或脚本内用纯 ASCII / `\u` 转义 |

---

## 阶段九：日常运维常用命令速查

```bash
# 查看核心服务运行状态
systemctl status xray hysteria-server nginx sub-quota --no-pager

# 查看实时日志（排错用）
journalctl -u xray -n 30 --no-pager
journalctl -u hysteria-server -n 30 --no-pager

# 校验配置语法
/usr/local/bin/xray run -test -config /usr/local/etc/xray/config.json
nginx -t

# 查看 Let's Encrypt IP 证书到期时间与手动测试续签
openssl x509 -in /etc/ssl/ipcert/fullchain.pem -noout -dates
/root/.acme.sh/acme.sh --list

# 查看当前已统计的双向流量 / 手动校准流量进度条（例如校准为 15.5 GB）
cat /var/lib/sub-quota/state.json
sub-quota-set 15.5
```
