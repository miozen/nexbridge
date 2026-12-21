<p align="left">
  <img src="./assets/nexbridge.svg" width="64" height="64" alt="NexBridge Logo" />
</p>

# NexBridge

**Telegram–Memos Sync** · Telegram 与 Memos 内容同步桥接服务。

可靠地把 Telegram 机器人收到的文字和图片同步到 Memos 与 Telegram 频道。

## 架构

- **Worker**（`nexbridge`）：接收 Telegram webhook 与按钮回调。
- **Queue**（`tg-memos-sync`）：异步执行同步并对临时故障重试。
- **D1**（`tg-memos-sync`）：保存会话、媒体引用、任务状态与幂等记录。
- **KV**（`MEMOS_KV`）：迁移期保留，当前 v2 流程不再依赖 KV。

Memos 与频道是两个独立目标：一个失败不会阻断另一个，已成功目标不会在重试时重复发布。

## 本地检查

```bash
npm ci
npm run check
npm test
```

## Cloudflare 资源与变量配置

### 1. 创建 D1（首次部署新环境时）

```bash
npx wrangler d1 create tg-memos-sync
```

把命令返回的 `database_id` 写入 `wrangler.toml`。

### 2. 创建 Queue（首次部署新环境时）

```bash
npx wrangler queues create tg-memos-sync
```

### 3. 应用数据库迁移（仅人工执行）

```bash
npx wrangler d1 migrations apply tg-memos-sync --remote
```

> 生产 D1 Migration 仅由人工审查 SQL 并确认备份后执行，不通过 GitHub Actions 或 Cloudflare Git 集成自动执行。

### 4. Cloudflare Worker Secrets

在 Worker 的 `Settings > Variables and Secrets` 中将以下值配置为 **Secret**（不可直接放在 GitHub Actions 或普通变量中）：

- `TELEGRAM_TOKEN`
- `MEMOS_TOKEN`
- `SECRET_PATH`
- `TELEGRAM_WEBHOOK_SECRET`
- `ADMIN_HEALTH_SECRET`

### 5. Cloudflare Worker 普通变量

在 Worker 的 `Settings > Variables and Secrets` 中把以下值设置为可查看的普通文本变量：

- `MEMOS_BASE_URL`
- `CHANNEL_ID_PUBLIC`
- `CHANNEL_ID_PRIVATE`
- `ALLOWED_USER_IDS`（多个 Telegram 用户 ID 用逗号分隔）

不要把 Telegram Token、Memos Token 或 webhook secret 改为普通变量。
`wrangler.toml` 已启用 `keep_vars = true`，后续部署会保留控制台中设置的普通变量与 Secrets。

### 6. 域名与 Telegram webhook

- Telegram Webhook 域名：`tgmm.591694.xyz`
- NexBridge 品牌域名：`nexbridge.miozen.uk`

部署成功后调用 Telegram `setWebhook`，URL 为正式域名加 `SECRET_PATH`，同时设置与 Worker Secret 相同的 `secret_token`。

```powershell
$token = Read-Host "Bot Token"
$path = Read-Host "SECRET_PATH"
$webhookSecret = Read-Host "TELEGRAM_WEBHOOK_SECRET"
Invoke-RestMethod -Method Post -Uri "https://api.telegram.org/bot$token/setWebhook" -Body @{
  url = "https://tgmm.591694.xyz/$path"
  secret_token = $webhookSecret
  allowed_updates = '["message","callback_query"]'
}
```

## 开发与部署流程

- **GitHub 仓库**：`miozen/nexbridge`
- **`dev` 分支**：推送后由 GitHub Actions 自动执行静态检查与测试，不部署生产。
- **Pull Request**：合入 `main` 前由 GitHub Actions 自动执行检查与测试。
- **`main` 分支**：人工验收并合入 `main` 后，由 Cloudflare Workers Builds（Git 集成，Build command 留空，Deploy command 为 `npx wrangler deploy`）自动构建并部署生产 Worker，不自动执行 D1 Migration。

## 健康检查

配置 `ADMIN_HEALTH_SECRET` 后访问：

```text
GET /health/{ADMIN_HEALTH_SECRET}
```

响应只显示版本、绑定状态和缺失配置，不返回任何 Secret。
