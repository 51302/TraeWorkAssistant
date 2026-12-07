# 🐳 Docker 镜像使用指南（拉取 + 启动）

> 面向已有镜像的场景：不需要源码、不需要编译，一条命令启动服务。
> 源码构建方式见 [server-deploy.md](server-deploy.md)。

## 📦 镜像信息

| 项 | 值 |
|---|---|
| 镜像名 | `aiwork-server` |
| 架构 | `linux/amd64` |
| 大小 | 约 168MB |
| 基础镜像 | `debian:bookworm-slim` |
| 内置组件 | Rust 服务端二进制 + 前端静态资源（`/app/dist`） |
| 暴露端口 | `8080` |
| 数据卷 | `/app/data` |
| 入口 | `/app/aiwork-server` |

镜像**不含**任何运行时数据与密钥（`.env`、`data/`、`conf/` 均已排除），拉取即用。

---

## 🚀 一、快速启动（最简）

```bash
# 1. 准备数据目录（持久化账号/凭据/日志）
mkdir -p data

# 2. 启动容器
docker run -d --name aiwork-server \
  -p 8080:8080 \
  -v "$PWD/data:/app/data" \
  --restart unless-stopped \
  aiwork-server:latest

# 3. 等待健康检查变 healthy（启动期 15s，间隔 30s）
docker ps --filter name=aiwork-server

# 4. 获取自动生成的管理令牌
docker exec aiwork-server cat /app/data/conf/admin_token

# 5. 浏览器访问 http://<服务器IP>:8080 ，粘贴令牌登录
```

> Windows PowerShell 下 `-v` 源路径需用绝对路径：`${PWD}`。

---

## 🔐 二、完整启动（固定密钥，推荐生产使用）

### 1. 生成两个密钥

```bash
# Linux / macOS
openssl rand -hex 32
openssl rand -hex 32
```

```powershell
# Windows PowerShell
[System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32) | ForEach-Object { $_.ToString('x2') } -join ''
[System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32) | ForEach-Object { $_.ToString('x2') } -join ''
```

### 2. 启动并注入密钥

```bash
docker run -d --name aiwork-server \
  -p 8080:8080 \
  -v "$PWD/data:/app/data" \
  -e TZ=Asia/Shanghai \
  -e AIWORK_ADMIN_TOKEN=第1个生成的64位hex \
  -e AIWORK_VAULT_KEY=第2个生成的64位hex \
  --restart unless-stopped \
  aiwork-server:latest
```

**两个密钥的作用**：

| 变量 | 用途 | 不固定的后果 |
|---|---|---|
| `AIWORK_ADMIN_TOKEN` | 管理面登录令牌 | 首启自动生成落 `data/conf/admin_token`，需 `docker exec` 读取 |
| `AIWORK_VAULT_KEY` | 加密账号凭据与 API Key | 首启自动生成 `data/conf/vault_key.bin`；**该文件丢失 = 全部已存凭据永久不可解密** |

> ⚠️ **`AIWORK_VAULT_KEY` 必须固定或备份 `data/conf/vault_key.bin`**，否则容器重建后账号数据作废。

### 3. 登录

用注入的 `AIWORK_ADMIN_TOKEN` 值登录 `http://<服务器IP>:8080`。

---

## 🔧 三、环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `AIWORK_LISTEN_ADDR` | `0.0.0.0:8080` | 容器内监听地址（镜像 ENV 已固定） |
| `AIWORK_PORT` | `8080` | 仅供 HEALTHCHECK 探活取端口 |
| `AIWORK_ADMIN_TOKEN` | 空（自动生成） | 管理面登录令牌 |
| `AIWORK_VAULT_KEY` | 空（自动生成） | 敏感数据加密密钥（任意字符串 SHA-256 归一 32B） |
| `AIWORK_DATA_DIR` | `/app/data` | 数据目录 |
| `AIWORK_WEB_DIST` | `/app/dist` | 前端静态资源（镜像内置） |
| `AIWORK_MAX_BODY_BYTES` | `8388608`（8MiB） | 请求体上限，clamp [256KiB, 64MiB]；长上下文/图片 base64 遇 413 可上调至 `33554432` |
| `TZ` | `Asia/Shanghai` | 时区（影响定时任务触发时刻） |

---

## 🩺 四、验证服务

```bash
# 健康状态（应为 healthy）
docker inspect --format '{{.State.Health.Status}}' aiwork-server

# 探活端点（公开，输出聚合级汇总）
curl http://127.0.0.1:8080/health

# Web 管理面（HTTP 200）
curl -I http://127.0.0.1:8080/

# 网关鉴权（未配 API Key 时应 401）
curl -I http://127.0.0.1:8080/v1/models
```

> 监听 `0.0.0.0` 时「关闭鉴权」开关**不生效**，`/v1/*` 必须带 API Key。
> 首次部署请先在 Web 端「API 服务」页启用至少一个 Key，否则网关全拒。

---

## 🛠️ 五、日常运维

```bash
docker logs -f aiwork-server          # 实时日志
docker logs --tail 100 aiwork-server  # 最近 100 行
docker restart aiwork-server          # 重启
docker stop aiwork-server             # 停止
docker rm -f aiwork-server            # 删除容器（data/ 数据保留）
docker ps -a --filter name=aiwork-server
```

**升级镜像**（数据在 `data/` 卷，升级不丢）：

```bash
docker rm -f aiwork-server
docker pull aiwork-server:latest
# 重新执行启动命令
```

---

## 💾 六、备份

```bash
# 停机备份（一致性最好）
docker stop aiwork-server
tar czf aiwork-backup-$(date +%F).tgz data/
docker start aiwork-server
```

关键文件：
- `data/*.db` — 业务库（账号/分组/签到记录/积分快照）
- `data/conf/vault_key.bin` — 加密密钥，**必须备份**
- `data/conf/admin_token` — 管理令牌（若未用 env 注入）

恢复：解压回原路径后重启容器。

---

## 🌐 七、接入网关示例

在 Web 端「API 服务」页启用 API Key 后，客户端按 OpenAI 兼容协议接入：

```bash
curl http://<服务器IP>:8080/v1/chat/completions \
  -H "Authorization: Bearer sk-你的APIKey" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

Anthropic 兼容端点：`/v1/messages`（同样 Bearer 鉴权）。

---

## ❓ 八、常见问题

| 现象 | 原因与处置 |
|---|---|
| 容器 restart 循环 | `docker logs aiwork-server` 看报错；多为 `AIWORK_VAULT_KEY` 与已有 `vault_key.bin` 不一致 |
| 登录提示 token 无效 | 令牌为 env 注入值或 `conf/admin_token` 文件内容；env 变更后需重建容器 |
| `/v1/*` 全部 401 | 未启用 API Key——Web 端「API 服务」页添加；监听非环回时「关闭鉴权」不生效 |
| 大请求体报 413 | 上调 `AIWORK_MAX_BODY_BYTES`（如 `33554432`） |
| 签到时间不对 | 确认 `TZ=Asia/Shanghai` 未被覆盖 |
| 端口冲突 | 改宿主端口：`-p 9090:8080`（容器内监听恒为 8080） |
| ARM 服务器无法运行 | 镜像仅 `linux/amd64`；ARM 需另建 arm64 版本 |

---

## 🔒 九、公网部署安全建议

1. **固定密钥** — `AIWORK_ADMIN_TOKEN` / `AIWORK_VAULT_KEY` 显式注入强随机值
2. **限制暴露面** — 端口映射改为 `-p 127.0.0.1:8080:8080`，仅本机反代可达
3. **加 TLS** — Caddy/Nginx 反代（示例见 [server-deploy.md](server-deploy.md#-tls-反向代理示例)）
4. **IP 允许列表** — 应用层设置页或反代层配置
5. **定期备份** — `data/` 卷，含 `conf/vault_key.bin`
