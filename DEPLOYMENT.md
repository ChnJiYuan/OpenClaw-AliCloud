# 阿里云部署 OpenClaw + 微信接入指南

本文给出可直接执行的部署流程，目标是让 OpenClaw 在云端稳定运行，并被微信平台回调访问。

---

## 1. ECS 初始化

以 Ubuntu 为例：

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl git nginx
```

安装 Docker 与 Compose 插件：

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
sudo apt install -y docker-compose-plugin
```

> 执行完后重新登录，让 docker 组权限生效。

---

## 2. 安全组与端口

在阿里云控制台放行：

- `22/tcp`（仅运维 IP）
- `80/tcp`（HTTP，证书签发与跳转）
- `443/tcp`（HTTPS，对外服务）
- 你内部服务端口（例如 `3000`）可只开放给本机，不对公网放行

---

## 3. 拉取仓库并准备环境变量

```bash
git clone <你的仓库地址> OpenClaw-AliCloud
cd OpenClaw-AliCloud
cp .env.example .env
```

创建 `.env.example`（你可按 OpenClaw 实际配置补充）：

```dotenv
# OpenClaw service
OPENCLAW_PORT=3000
OPENCLAW_ENV=production

# Model/API
MODEL_API_KEY=replace_me
MODEL_BASE_URL=https://api.example.com

# WeChat webhook
WECHAT_TOKEN=replace_me
WECHAT_AES_KEY=replace_me
WECHAT_APP_ID=replace_me
WECHAT_APP_SECRET=replace_me

# Public domain
PUBLIC_BASE_URL=https://claw.example.com
```

> `.env` 已被 `.gitignore` 忽略，避免泄漏。

---

## 4. Docker Compose 运行 OpenClaw

示例 `docker-compose.yml`（按你的 OpenClaw 镜像/启动命令调整）：

```yaml
services:
  openclaw:
    image: ghcr.io/your-org/openclaw:latest
    container_name: openclaw
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "127.0.0.1:${OPENCLAW_PORT:-3000}:3000"
```

启动：

```bash
docker compose up -d
```

检查：

```bash
docker compose ps
docker compose logs -f --tail=100 openclaw
```

---

## 5. Nginx 反向代理 + HTTPS

新建 `/etc/nginx/sites-available/openclaw.conf`：

```nginx
server {
    listen 80;
    server_name claw.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

启用并检查：

```bash
sudo ln -s /etc/nginx/sites-available/openclaw.conf /etc/nginx/sites-enabled/openclaw.conf
sudo nginx -t
sudo systemctl reload nginx
```

申请证书（Certbot 示例）：

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d claw.example.com
```

---

## 6. 微信平台回调配置

根据你使用的平台（企业微信/公众号）在后台填写：

- URL：`https://claw.example.com/wechat/callback`
- Token：与 `.env` 中 `WECHAT_TOKEN` 一致
- EncodingAESKey：与 `.env` 中 `WECHAT_AES_KEY` 一致

你需要在 OpenClaw（或你的消息桥接服务）实现：

1. **GET 验证接口**：按微信规则校验签名并回显 `echostr`。
2. **POST 消息接口**：解密 XML/JSON（平台相关）并返回规定格式。
3. **超时控制**：微信回调一般要求 5 秒内响应，复杂任务请异步处理。

---

## 7. 可选：桥接层（推荐）

如果 OpenClaw 本体不直接支持微信协议，可增加一个轻量桥接服务：

- 入站：接收微信回调（验签、解密、重试防抖）
- 转发：调用 OpenClaw HTTP API
- 出站：将 OpenClaw 回复转换为微信可识别消息

这能把“微信协议细节”与“OpenClaw 业务逻辑”解耦，后期维护更轻松。

---

## 8. 联调清单

1. `curl https://claw.example.com/health` 返回 200。
2. 微信后台“URL 校验”通过。
3. 发送测试消息可收到 OpenClaw 回复。
4. 检查容器日志和 Nginx access/error 日志无异常。

---

## 9. 生产建议

- 打开 ECS 自动快照。
- 使用阿里云 WAF 或至少配置 fail2ban。
- 定期轮换 `WECHAT_APP_SECRET`、`MODEL_API_KEY`。
- 配置监控告警（CPU、内存、5xx、回调失败率）。

