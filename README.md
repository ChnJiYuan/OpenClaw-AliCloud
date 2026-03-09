# OpenClaw-AliCloud

> 在阿里云上部署 OpenClaw，并让云端服务接入微信（企业微信 / 微信服务号 / 公众号中转）的实践仓库。

## 仓库 Description

这个仓库用于记录并自动化以下目标：

1. 在阿里云 ECS 上稳定运行 OpenClaw（建议 Docker Compose 方式）。
2. 通过 HTTPS 暴露 Webhook 接口，供微信侧消息回调。
3. 使用反向代理（Nginx）和环境变量管理，保证可维护性与基础安全。
4. 为后续 CI/CD、域名迁移、配置迭代保留清晰文档。

## 快速开始

请先阅读：

- [DEPLOYMENT.md](./DEPLOYMENT.md)（阿里云部署 + 微信接入全流程）

## 目录建议

```text
.
├── .gitignore
├── README.md
└── DEPLOYMENT.md
```

## 你需要准备的资源

- 阿里云 ECS（Ubuntu 22.04 / CentOS 7+）
- 已备案并解析到 ECS 公网 IP 的域名（例如 `claw.example.com`）
- 可申请 HTTPS 证书（Let's Encrypt 或阿里云证书）
- OpenClaw 运行所需模型服务/API Key
- 微信侧应用（企业微信应用或公众号开发者配置）

## 注意事项

- 微信回调必须是公网可访问 HTTPS 地址。
- 不要把 `.env`、密钥、证书私钥提交到 GitHub。
- 建议先在测试微信账号联调，再切生产。
