# NexBridge 更名及 Cloudflare Git 集成迁移专项审查报告

> **审查范围与约束声明**
> 本报告为只读专项审查交付物，未对项目源码、`wrangler.toml`、GitHub Actions、Package 配置、Cloudflare 资源、GitHub 仓库或生产数据库执行任何修改、提交、推送或部署操作。
>
> **事实来源标注约定**：
> - **[源码核实]**：直接从当前仓库文件、Git 状态及本地只读命令输出中核实的事实。
> - **[文档/机制判断]**：基于 Cloudflare 官方文档及 Wrangler/GitHub Actions 技术机制得出的判断。
> - **[待人工核实]**：因本地环境无 Cloudflare 生产凭据（无 `CLOUDFLARE_API_TOKEN` 或本地 Wrangler 登录态），无法直接读取 Cloudflare 控制台实际状态，需由用户在控制台确认的事项。

---

## 1. 当前仓库及工程基线

### 1.1 Git 仓库与分支状态 [源码核实]

- **远端仓库**：`https://github.com/miozen/tg-memos-sync.git`
- **当前分支与提交**：
  - `main`（追踪 `origin/main`）：`e3c4230a5d2225976b347a3bd30378c605efa9ad`（`feat: add 12 built-in tags, unified sync content, and album settling`）
  - `dev`（追踪 `origin/dev`）：`e3c4230a5d2225976b347a3bd30378c605efa9ad`（与 `main` 完全同步）
  - `origin/HEAD` 指向 `origin/main`，工作区干净。

### 1.2 目录结构与 Package 配置 [源码核实]

项目为原生 ESM JavaScript Cloudflare Worker（无 TypeScript 编译，无前端打包器）：

- `package.json`：
  - `"name": "tg-memos-sync"`
  - `"version": "2.0.0"`
  - `"private": true`
  - `"type": "module"`
  - `"scripts"`：
    - `"check": "node --check src/index.js"`
    - `"test": "node --test"`
  - `"devDependencies"`：`wrangler: "^4.0.0"`
- `package-lock.json`：存在且锁定 `"name": "tg-memos-sync"`（第 2 行与第 7 行）。
- 本地运行环境与基线验证（Node `v22.23.4`）：
  - `npm run check`：通过（注：当前仅语法检查 `src/index.js` 单文件，未覆盖 `src/` 下其他模块）。
  - `npm test`：19/19 用例全部通过（`test/errors.test.js`、`test/memos.test.js`、`test/sync-flow.test.js`、`test/tags.test.js` 及 `test/helpers/d1-mock.js`）。

### 1.3 `wrangler.toml` 完整配置 [源码核实]

```toml
name = "tg-memos-worker"
main = "src/index.js"
compatibility_date = "2026-07-01"
keep_vars = true

[[d1_databases]]
binding = "DB"
database_name = "tg-memos-sync"
database_id = "8704340c-ec92-413d-bd26-8ae5be55476d"
migrations_dir = "migrations"

[[queues.producers]]
binding = "SYNC_QUEUE"
queue = "tg-memos-sync"

[[queues.consumers]]
queue = "tg-memos-sync"
max_batch_size = 5
max_batch_timeout = 5
max_retries = 3

[[kv_namespaces]]
binding = "MEMOS_KV"
id = "58dc34b2c70c46779cf7dff1cb370ad3"
```

### 1.4 GitHub Actions 工作流现状与分支漂移影响 [源码核实]

当前仅存在一个工作流文件 [`.github/workflows/deploy.yml`](file:///home/mio/projects/tg-memos-sync/.github/workflows/deploy.yml)：

- 触发条件：`push` 到 `[dev, master]`，`pull_request` 到 `[master]`。
- `test` 任务：在 Node 22 上执行 `npm ci`、`npm run check`、`npm test`。
- `deploy` 任务：仅当 `github.ref == 'refs/heads/master' && github.event_name == 'push'` 时执行：
  1. `npx wrangler d1 migrations apply tg-memos-sync --remote`
  2. `cloudflare/wrangler-action@v3` 部署 Worker，并同步 5 个 Secrets（`TELEGRAM_TOKEN`、`MEMOS_TOKEN`、`SECRET_PATH`、`TELEGRAM_WEBHOOK_SECRET`、`ADMIN_HEALTH_SECRET`）。
- **实际影响**：由于远端已将 `master` 更名为 `main`，而 `deploy.yml` 仍写死 `master`，**当前向 `main` 推送代码或提 PR 均不会触发 `test` 也不会触发 `deploy`**；仅 `dev` 分支的 `push` 会触发 `test`。

### 1.5 Worker 模块架构、Queue、KV 与外部 API [源码核实]

- **入口与依赖**（[`src/index.js`](file:///home/mio/projects/tg-memos-sync/src/index.js)）：
  - `fetch(request, env, ctx)`：
    - `GET /health/${env.ADMIN_HEALTH_SECRET}`：返回 `{ ok, version: env.DEPLOY_VERSION || "development", database, queue, missing }`（不泄露 Secret）。
    - `POST /${env.SECRET_PATH}`：校验请求头 `X-Telegram-Bot-Api-Secret-Token === env.TELEGRAM_WEBHOOK_SECRET`，通过 `ctx.waitUntil()` 异步分发 `handleCallback` 或 `handleMessage`。
  - `queue(batch, env)`：调用 [`src/handlers/queue.js`](file:///home/mio/projects/tg-memos-sync/src/handlers/queue.js) 的 `processQueueBatch(batch, env)`。
- **Queue 生产、消费与重试**：
  - Producer：[`src/handlers/webhook.js`](file:///home/mio/projects/tg-memos-sync/src/handlers/webhook.js) 在 D1 创建 `sync_jobs` 后调用 `env.SYNC_QUEUE.send({ jobId: job.job_id })`。
  - Consumer：`processQueueBatch` 逐条处理任务；若任一目标存在可重试错误且 `message.attempts < 3`，调用 `message.retry({ delaySeconds: message.attempts === 1 ? 30 : 120 })`（未捕获异常则 `delaySeconds: 60`）；否则 `message.ack()`。
- **D1 数据库与 Migration**：
  - [`migrations/0001_initial.sql`](file:///home/mio/projects/tg-memos-sync/migrations/0001_initial.sql)：创建 `sync_sessions`、`sync_media`、`sync_jobs` 及索引 `idx_jobs_status`。
  - [`migrations/0002_tags_and_album_state.sql`](file:///home/mio/projects/tg-memos-sync/migrations/0002_tags_and_album_state.sql)：扩展 `selected_tags`、`control_message_id`、`media_token`、`media_updated_at`、`channel_media_message_id` 及表 `processed_callbacks`。
- **KV 实际使用情况**：
  - 全仓 `src/` 与 `test/` 中**没有任何代码读写 `env.MEMOS_KV`**。[`README.md`](file:///home/mio/projects/tg-memos-sync/README.md) 第 10 行亦说明“KV：迁移期保留，当前 v2 流程不再依赖 KV”。按决策 2.2 继续保留绑定与资源 ID。
- **Memos API 调用**（[`src/adapters/memos.js`](file:///home/mio/projects/tg-memos-sync/src/adapters/memos.js)）：
  - 使用 `env.MEMOS_BASE_URL` 拼接 `/api/v1/attachments`（上传 Telegram 图片）与 `/api/v1/memos`（创建 Memo），请求头携带 `Authorization: Bearer ${env.MEMOS_TOKEN}`。

---

## 2. 当前 Cloudflare 生产部署基线

> **[待人工核实]** 本地环境未配置 Cloudflare API Token 或 Wrangler OAuth 登录态，以下生产环境状态**严禁假定与 `wrangler.toml` 完全一致**，必须在实施 R0 阶段于 Cloudflare Dashboard 逐项核对：

| 核查项目 | 当前期望/参考值 | 需在 Cloudflare 控制台核实的内容 |
|---|---|---|
| 当前 Worker 名称 | `tg-memos-worker` | 确认 `Workers & Pages` 中存在且唯一对应当前生产服务 |
| 当前部署版本与时间 | 未知 | 查看 `Deployments` 最近一次成功部署的 Version ID、时间及来源（Wrangler / Actions） |
| 生产健康状态 | `GET /health/{ADMIN_HEALTH_SECRET}` | 访问生产域名健康检查接口确认 `ok: true`、`database: "ok"`、`queue: "ok"`、`missing: []` |
| GitHub 集成状态 | 推测未连接 | 确认 `Settings > Builds` 是否已启用 Workers Builds 或仍为空白 |
| Preview 环境 | `wrangler.toml` 未定义 `[env.*]` | 确认控制台是否存在额外环境或 Preview URL 配置 |
| 非 Secret 环境变量 | `MEMOS_BASE_URL`、`CHANNEL_ID_PUBLIC`、`CHANNEL_ID_PRIVATE`、`ALLOWED_USER_IDS`（可选 `MEDIA_GROUP_SETTLE_MS`、`DEPLOY_VERSION`） | 在 `Settings > Variables and Secrets` 核对实际变量名及类型（Plaintext vs Secret） |
| Secrets 列表 | `TELEGRAM_TOKEN`、`MEMOS_TOKEN`、`SECRET_PATH`、`TELEGRAM_WEBHOOK_SECRET`、`ADMIN_HEALTH_SECRET` | 仅核对变量名是否存在，**严禁导出或记录明文值** |

---

## 3. 当前 Worker、D1、Queue、KV 关系

| 资源类型 | Binding 名称 | 资源名称 / ID（来自 `wrangler.toml`） | 生产实际绑定状态 | 更名迁移约束 |
|---|---|---|---|---|
| **Worker** | — | `tg-memos-worker` | **[待人工核实]** | **不可原地更名**（详见第 5 节） |
| **D1 Database** | `DB` | `tg-memos-sync` / `8704340c-ec92-413d-bd26-8ae5be55476d` | **[待人工核实]** | 必须原样保留 ID 与 Binding |
| **Queue (Producer)** | `SYNC_QUEUE` | `tg-memos-sync` | **[待人工核实]** | 必须原样保留 Queue 名称与 Binding |
| **Queue (Consumer)** | — | `tg-memos-sync`（`batch=5`, `timeout=5s`, `retries=3`） | **[待人工核实]** | **同一 Queue 仅允许 1 个 Consumer** |
| **KV Namespace** | `MEMOS_KV` | `58dc34b2c70c46779cf7dff1cb370ad3` | **[待人工核实]** | 源码未使用，按原则原样保留 |

### Queue Consumer 与在途消息关键分析 [文档/机制判断]

1. **单消费者限制**：Cloudflare Queues 严格规定**每个 Queue 同一时刻只能绑定一个活跃的 Consumer Worker**。若直接把 `wrangler.toml` 的 `name` 改为 `nexbridge` 并保留 `[[queues.consumers]]` 进行部署，Cloudflare 会因 `tg-memos-worker` 仍占用 `tg-memos-sync` 队列消费者而报错拒绝绑定。
2. **正确切换顺序**：必须先解除旧 Worker 的 Consumer 绑定（`npx wrangler queues consumer worker remove tg-memos-sync tg-memos-worker` 或在控制台移除），再部署 `nexbridge` 重新绑定 Consumer。
3. **在途/积压消息安全性**：解除 Consumer 到 `nexbridge` 重新绑定期间，已入队消息会安全暂存在 `tg-memos-sync` 队列中等待新 Consumer 消费，不会丢失；但应在切换前确认旧 Worker 不再接收新 Webhook 请求（或队列已清空），避免半途状态混乱。

---

## 4. 域名及 Telegram Webhook 关系

- **当前已知域名**：[`README.md`](file:///home/mio/projects/tg-memos-sync/README.md) 第 77 行记录 Webhook 地址为 `https://tgmm.591694.xyz/$path`。
- **实际路由类型 [待人工核实]**：需在 Cloudflare Dashboard（`tg-memos-worker > Settings > Domains & Routes` 及所在 Zone 的 DNS / Workers Routes）确认 `tgmm.591694.xyz` 究竟属于 **Custom Domain** 还是 **Worker Route**，或存在其他转发规则。
- **Worker 更名后的影响评估 [文档/机制判断]**：
  1. **域名必须重新绑定**：由于 `name = "nexbridge"` 会创建新 Worker，原绑定在 `tg-memos-worker` 上的 `tgmm.591694.xyz` **不会自动迁移**，且在旧 Worker 未解绑前，新 Worker 绑定同一域名会触发冲突错误。必须从 `tg-memos-worker` 移除后绑定至 `nexbridge`。
  2. **DNS 影响**：若为 Custom Domain，解绑并重新绑定到 `nexbridge` 时由 Cloudflare 自动维护对应 DNS 记录（切换瞬间存在极短窗口期）；若为 Worker Route，Zone 内 DNS 记录（Proxied）无需变动，仅需将 Route 指向的 Worker 从 `tg-memos-worker` 改为 `nexbridge`。
  3. **Telegram Webhook 是否需要重新注册**：只要正式域名仍为 `tgmm.591694.xyz`，且新 Worker 配置了**完全相同**的 `SECRET_PATH` 与 `TELEGRAM_WEBHOOK_SECRET`，Telegram 侧的 Webhook URL 与 `secret_token` **无需重新注册**。切换完成后应调用 Telegram `getWebhookInfo` 验证 `pending_update_count` 与 `last_error_message` 为正常。
  4. **外部 Memos 调用**：Worker 是主动请求方（调用 `MEMOS_BASE_URL`），Memos 侧不回调 Worker，因此外部 Memos 服务配置不受影响。

---

## 5. Cloudflare Git 集成可行性

### 5.1 核心机制核实：Cloudflare Worker 无法原地更名 [文档/机制判断]

根据 Cloudflare 官方文档与 Wrangler 机制，**Cloudflare Worker 不支持在控制台或通过 `wrangler.toml` 原地重命名服务名称**：
- 修改 `wrangler.toml` 中的 `name = "nexbridge"` 并执行 `npx wrangler deploy`，**会创建一个全新的 Worker `nexbridge`**，而不是将 `tg-memos-worker` 改名。
- `keep_vars = true` 仅对**同一个 Worker** 的后续部署生效。新建 `nexbridge` 时，原 `tg-memos-worker` 上的 **Secrets、控制台明文变量、Custom Domain/Route、Workers Builds 关联**均**不会**自动继承。

### 5.2 Workers Builds（Git 集成）12 项可行性核查结论

| 核查项 | 结论与配置建议 | 依据 |
|---|---|---|
| 1. 现有 Worker 直接启用 Git 集成 | **可行**。`tg-memos-worker` 可在 `Settings > Builds` 直接连接 GitHub 仓库 | [文档/机制判断] |
| 2. 关联仓库 | 先在 `tg-memos-worker` 关联 `miozen/tg-memos-sync` 验证；更名阶段在 `nexbridge` 关联 `miozen/nexbridge` | [文档/机制判断] |
| 3. 与 `wrangler.toml` 协同 | Workers Builds 读取仓库内 `wrangler.toml` 作为运行时配置唯一事实来源 | [文档/机制判断] |
| 4. Root directory | 留空或设为 `/`（仓库根目录） | [源码核实] |
| 5. Build command | **留空**。本项目为原生 JS Worker（`main = "src/index.js"`），由 Wrangler 内置 esbuild 打包 | [源码核实]+[文档/机制判断] |
| 6. Deploy command | **`npx wrangler deploy`** | [文档/机制判断] |
| 7. Node.js 版本支持 | Workers Builds 默认使用较新 Node（如 Node 24）；建议在仓库根目录增加 `.node-version`（内容 `22`）或在控制台设置构建环境变量 `NODE_VERSION=22`，与当前本地及 CI（Node 22）保持一致 | [源码核实]+[文档/机制判断] |
| 8. npm 与 lockfile | 仓库使用 `npm` 且含 `package-lock.json`；Workers Builds 会自动执行 `npm ci`。修改 `package.json` 的 `name` 后**必须同步更新 `package-lock.json`**，否则 `npm ci` 可能报错或元数据不一致 | [源码核实]+[文档/机制判断] |
| 9. 构建环境变量 | 仅需可选 `NODE_VERSION=22`；运行时 Secrets/Vars 不应放进构建环境变量，而应配置在 Worker 运行时 `Variables and Secrets` | [文档/机制判断] |
| 10. 首次 Git 部署是否覆盖配置 | 对**现有** `tg-memos-worker`，因 `wrangler.toml` 含 `keep_vars = true`，不会丢失控制台变量与 Secrets；对**新建** `nexbridge`，必须预先或部署后立即补齐全部 Secrets 与变量 | [文档/机制判断] |
| 11. 防止触发 D1 Migration | `npx wrangler deploy` **绝不会**执行 `wrangler d1 migrations apply`，不会意外跑 Migration | [文档/机制判断] |
| 12. 防止 GitHub Actions 重复部署 | 必须在正式切换前移除 `.github/workflows/deploy.yml` 中的 `deploy` 任务 | [源码核实] |

**结论**：Cloudflare Git 集成**完全可行**，无需替代方案；但实施顺序必须考虑“Worker 更名 = 新建 Worker”这一机制。

---

## 6. NexBridge 更名文件清单与标识审查

### 6.1 必须修改的文件

| 文件 | 修改内容 | 说明 |
|---|---|---|
| [`package.json`](file:///home/mio/projects/tg-memos-sync/package.json) | `"name": "nexbridge"`；可选扩展 `"check"` 覆盖所有 `src/**/*.js` | 工程包名统一 |
| [`package-lock.json`](file:///home/mio/projects/tg-memos-sync/package-lock.json) | 通过 `npm install --package-lock-only` 同步 `"name": "nexbridge"` | 保证 `npm ci` 一致 |
| [`wrangler.toml`](file:///home/mio/projects/tg-memos-sync/wrangler.toml) | `name = "nexbridge"`（**仅在 R4 切换 Worker 时修改**） | 其余 D1/Queue/KV 绑定原样保留 |
| [`.github/workflows/deploy.yml`](file:///home/mio/projects/tg-memos-sync/.github/workflows/deploy.yml) | 分支改为 `[main, dev]` 与 `[main]`；移除 `deploy` job；更新 workflow 名称 | 收口为纯 CI 检查 |
| [`README.md`](file:///home/mio/projects/tg-memos-sync/README.md) | 品牌更名为 NexBridge、仓库 `miozen/nexbridge`、部署规则改为 Cloudflare Git 集成 + 手动 D1 Migration | 保留真实资源名 `tg-memos-sync` 与技术术语 |

### 6.2 可选/次要清理文件

- [`test/sync-flow.test.js`](file:///home/mio/projects/tg-memos-sync/test/sync-flow.test.js) 第 251 行：临时目录前缀 `"tg-memos-sync-"` 可改为 `"nexbridge-"`（不影响功能）。
- 建议新增 `.node-version`（`22`）以固定 Cloudflare Workers Builds 的 Node 版本。

### 6.3 严禁修改（兼容性保留）的标识

- `wrangler.toml` 中所有底层资源标识：`database_name = "tg-memos-sync"`、`database_id = "8704340c-ec92-413d-bd26-8ae5be55476d"`、`binding = "DB"`、`queue = "tg-memos-sync"`、`binding = "SYNC_QUEUE"`、`binding = "MEMOS_KV"`、`id = "58dc34b2c70c46779cf7dff1cb370ad3"`。
- `migrations/0001_initial.sql`、`migrations/0002_tags_and_album_state.sql`（历史迁移脚本不可篡改）。
- `src/` 下全部业务源码：经核查，**`src/` 目录中没有任何 `tg-memos-sync` 或 `tg-memos-worker` 字符串**，无需修改业务逻辑代码。
- 域名 `tgmm.591694.xyz` 与所有 Secret/变量键名（`TELEGRAM_TOKEN`、`MEMOS_TOKEN` 等）。

### 6.4 SVG 标识资源改造位置审查

- **现状 [源码核实]**：仓库当前**不存在任何 `.svg` 图标或图片资源**。
- **建议改造位置**：后续实施时可在 `assets/nexbridge-logo.svg`（或 `docs/nexbridge-logo.svg`）新增品牌 Logo，并在 `README.md` 顶部引用；采用 Nex 家族化「极客切角光轨」设计 + C 方案（多目标分发：Telegram 源 -> Memos & Telegram 频道双目标），配色 `#60A5FA`（主色）、`#BFDBFE`（辅助色）、`#0F172A`（底板）、`#1E293B`（边框）。本轮仅作审查定位，不生成文件。

---

## 7. GitHub Actions 调整方案与目标部署架构

### 7.1 GitHub Actions 调整方案

- **保留**：`test` job（在 `push` 到 `main`、`dev` 及 `pull_request` 到 `main` 时运行 `npm ci`、`npm run check`、`npm test`）。
- **取消**：`deploy` job（删除 `wrangler d1 migrations apply` 及 `cloudflare/wrangler-action@v3`）。
- **凭据收口建议**：在 Cloudflare Git 集成接管生产部署并稳定运行后，从 GitHub Repository Settings > Secrets and variables > Actions 中删除以下不再使用的生产凭据，缩小凭据暴露面：
  - `CF_API_TOKEN`、`CF_ACCOUNT_ID`
  - `TELEGRAM_TOKEN`、`MEMOS_TOKEN`、`SECRET_PATH`、`TELEGRAM_WEBHOOK_SECRET`、`ADMIN_HEALTH_SECRET`

### 7.2 目标部署架构

```mermaid
flowchart LR
  Dev["开发提交 (dev / PR)"] --> GHA["GitHub Actions (仅 npm run check & npm test)"]
  Main["合入生产分支 (main)"] --> GHA
  Main --> CFBuild["Cloudflare Workers Builds (npm ci + npx wrangler deploy)"]
  CFBuild --> Worker["Cloudflare Worker: nexbridge"]
  Manual["人工审查 SQL & 备份确认"] --> D1Mig["手动执行 npx wrangler d1 migrations apply tg-memos-sync --remote"]
  D1Mig --> D1["D1: tg-memos-sync"]
  Worker --> D1
  Worker --> Queue["Queue: tg-memos-sync"]
  Worker --> KV["KV: MEMOS_KV (保留)"]
```

---

## 8. 风险矩阵与回退方案

### 8.1 风险矩阵

| 风险项 | 发生条件 | 影响范围 | 风险等级 | 预防措施 | 恢复方案 |
|---|---|---|---|---|---|
| **Worker 更名（新建服务）** | 修改 `wrangler.toml` `name` 为 `nexbridge` 并部署 | 全量请求中断（若未提前配好变量/域名/Queue） | **高** | 先确认新 Worker 所有变量/Secrets 与绑定就绪，再切流量 | 见 8.2 Worker 名称回退 |
| **Git 集成首次部署** | 首次连接 Workers Builds 触发部署 | 若 `package-lock.json` 不同步或 `keep_vars` 误配，导致构建失败或变量丢失 | **中** | R2 先在旧 Worker `tg-memos-worker` 演练验证；核实 `keep_vars = true` | 在控制台重新部署上一已知正常版本 |
| **D1 绑定与数据** | `database_id` 误改或未绑定 `DB` | 数据库读写失败，同步任务报错 | **低** | 严格保留 `database_id` 与 `binding = "DB"` | 修复 `wrangler.toml` 并重新部署 |
| **Queue Consumer 中断/积压** | `tg-memos-worker` 与 `nexbridge` 争夺同一 Queue Consumer | 部署报错，或切换窗口期消息短暂积压 | **高** | 先清空/暂停新请求，移除旧 Consumer 后立即部署 `nexbridge` | 重新绑定 Consumer（`nexbridge` 或回退给 `tg-memos-worker`），积压消息会自动恢复消费 |
| **KV 绑定** | 误删 `[[kv_namespaces]]` | 当前 v2 源码无影响，但违反资源保留原则 | **低** | 保留 `MEMOS_KV` 绑定与原始 ID | 补回 `wrangler.toml` 绑定 |
| **Secrets 丢失** | 新建 `nexbridge` 时未配置 5 个 Secrets 及 4 个明文变量 | `/health` 报 `missing`，Webhook 403/401，无法调 Telegram/Memos | **高** | 切换前在 `nexbridge` 预配置全部 Secrets 与明文变量 | 立即在 `nexbridge` 控制台补齐 Secrets/变量（无需改代码） |
| **Telegram Webhook 失效** | `SECRET_PATH` 或 `TELEGRAM_WEBHOOK_SECRET` 不一致，或域名切换超时 | Telegram 消息无法送达 Worker | **中** | 保持域名、`SECRET_PATH`、`TELEGRAM_WEBHOOK_SECRET` 完全一致 | 验证一致后调用 `getWebhookInfo`；必要时重设 `setWebhook` |
| **自定义域名冲突** | `tgmm.591694.xyz` 仍绑在 `tg-memos-worker` 时部署到 `nexbridge` | 域名绑定失败，新 Worker 无法承接公网流量 | **高** | 切换窗口期先从 `tg-memos-worker` 解绑域名，立即绑定到 `nexbridge` | 解绑 `nexbridge` 并重新绑回 `tg-memos-worker` |
| **D1 Migration 意外执行** | `deploy.yml` 未清理前误推 `master`，或误配 Deploy command | 重复/非预期执行 SQL | **低** | R3 清理 `deploy.yml`；Cloudflare Deploy command 仅用 `npx wrangler deploy` | 依据备份与手动 SQL 回滚（**不可**用 Worker 回滚替代） |
| **双重部署冲突** | GitHub Actions 与 Cloudflare Git 集成同时监听 `main` 部署 | 两个渠道并发部署同一 Worker 导致版本覆盖或竞争 | **中** | R2 在 `dev` 或受控窗口验证；R3 立即移除 Actions `deploy` job | 禁用其中一个渠道，在 Cloudflare 回滚到稳定版本 |
| **GitHub 分支关联错误** | Workers Builds 生产分支仍指向 `master` 或仓库更名后未同步 | `main` 推送不触发部署 | **中** | 控制台明确设置 Production branch 为 `main`；仓库更名后核对 Git 连接 | 在 Cloudflare `Settings > Builds` 重新选择仓库与 `main` 分支 |

### 8.2 分层回退方案

1. **代码回滚**：`git revert <commit>` 推送到 `main`，由 Cloudflare Git 集成自动构建部署上一版本。
2. **Worker 版本回滚**：在 Cloudflare Dashboard `nexbridge > Deployments` 中点击历史健康版本的 **Rollback**（秒级生效，仅回退 Worker 代码与配置，**不回滚 D1 数据库结构或数据**）。
3. **Worker 名称回退（`nexbridge` -> `tg-memos-worker`）**：若 R4 切换 `nexbridge` 出现阻断性故障且无法快速修复：
   - 从 `nexbridge` 解绑 `tgmm.591694.xyz` 并绑回 `tg-memos-worker`；
   - 移除 `nexbridge` 的 Queue Consumer，恢复 `tg-memos-worker` 的 Consumer 绑定（或在 `tg-memos-worker` 重新部署原配置）；
   - 通过 `/health/{ADMIN_HEALTH_SECRET}` 与 Telegram `getWebhookInfo` 确认恢复。
4. **域名及路由回退**：在 Cloudflare Dashboard `Domains & Routes` 将 `tgmm.591694.xyz` 重新指回 `tg-memos-worker`。
5. **Queue 消息恢复**：Queue 消息存储在 Cloudflare 服务端持久化队列中；只要任一健康 Worker 重新绑定为 `tg-memos-sync` 的 Consumer，未 `ack` 的积压消息将自动重新投递（超过 `max_retries = 3` 的消息若未配 DLQ 则会被丢弃，可在 D1 `sync_jobs` 表中查询 `status IN ('queued', 'processing', 'retrying')` 核对）。

---

## 9. 最终实施顺序

评估原定 R0–R5 顺序：**总体合理，但必须在 R4 细化“新建 Worker + Queue Consumer/域名切换”步骤**（因 Cloudflare 不支持 Worker 原地更名）。

| 阶段 | 前置条件 | 执行操作 | 验收标准 | 风险与回退 | 人工操作 |
|---|---|---|---|---|---|
| **R0：基线确认** | 无 | 在 Cloudflare 控制台核对第 2 节全部生产状态（Worker、版本、域名类型、Variables/Secrets 键名、Queue Consumer） | 全部生产现状有明确记录，`/health` 返回 `ok: true` | 无变更风险 | **需要（全人工核查）** |
| **R1：本地品牌与工程改造** | R0 完成 | 修改 `package.json`、`package-lock.json`、`README.md`、新增 `.node-version` (`22`) 及 SVG Logo（暂不改 `wrangler.toml` 的 `name`） | `npm run check` 与 `npm test` 全部通过 | 低风险；`git reset/revert` 即可 | 否（代码提交） |
| **R2：Cloudflare Git 集成验证** | R1 合入 `main` | 在现有 `tg-memos-worker` 开启 Workers Builds，关联当前仓库 `main` 分支（Build command 留空，Deploy command `npx wrangler deploy`），触发一次部署验证 | 构建成功，`keep_vars = true` 下现有 Variables/Secrets 完好，`/health` 正常 | 中风险；可回滚 `tg-memos-worker` 版本并断开 Git 集成 | **需要（控制台配置）** |
| **R3：GitHub Actions 收口** | R2 连续验证成功 | 修改 `.github/workflows/deploy.yml`：分支改为 `main`/`dev`，删除 `deploy` job，仅保留 `test` job；清理 Actions 生产 Secrets | 推送代码仅 Actions 跑测试，仅 Cloudflare 触发部署 | 低风险；恢复 `deploy.yml` 即可 | 部分需要（删 Actions Secrets） |
| **R4：仓库与 Worker 更名切换** | R3 完成，且确认当前无在途同步任务 | 1) GitHub 仓库更名为 `miozen/nexbridge`；<br>2) 修改 `wrangler.toml` `name = "nexbridge"`；<br>3) 在 Cloudflare 创建/通过 Git 部署 `nexbridge` 前，先在控制台或 CLI 解除 `tg-memos-worker` 的 Queue Consumer 与 `tgmm.591694.xyz` 域名；<br>4) 部署 `nexbridge`，补齐全部 Secrets 与明文变量，绑定 `tgmm.591694.xyz` 与 `nexbridge` 的 Git 集成 | `nexbridge` 部署成功且绑定 D1/Queue/KV 与域名；旧 `tg-memos-worker` 确认无流量后可停用/待观察后删除 | **高风险**（短时切换窗口）；按 8.2 第 3 步切回 `tg-memos-worker` | **需要（GitHub 更名 + CF 控制台切换）** |
| **R5：生产验收与收口** | R4 完成 | 验证 `/health/{ADMIN_HEALTH_SECRET}`、Telegram `getWebhookInfo`、发送一条真实测试消息验证图文同步到 Memos 与 TG 频道；更新文档收口 | 端到端同步成功，无错误日志，旧 Worker 安全下线 | 低风险；发现问题按 8.2 回退 | **需要（实测验收）** |

---

## 10. 需要用户在 Cloudflare 控制台完成的操作清单

1. **R0 核查**：登录 Cloudflare Dashboard，记录 `tg-memos-worker` 的当前版本、`tgmm.591694.xyz` 的绑定类型（Custom Domain 或 Worker Route）、`Variables and Secrets` 的完整键名列表，以及 Queue `tg-memos-sync` 的 Consumer 状态。
2. **R2 连接 Git**：进入 `tg-memos-worker > Settings > Builds`，授权 Cloudflare Workers & Pages GitHub App，连接仓库并设置 Production branch = `main`，Build command 留空，Deploy command = `npx wrangler deploy`。
3. **R4 资源与变量迁移**：
   - 解除 `tg-memos-worker` 对 `tgmm.591694.xyz` 的绑定及 Queue `tg-memos-sync` 的 Consumer 绑定；
   - 在新 Worker `nexbridge` 中重新录入全部 5 个 Secrets（`TELEGRAM_TOKEN`、`MEMOS_TOKEN`、`SECRET_PATH`、`TELEGRAM_WEBHOOK_SECRET`、`ADMIN_HEALTH_SECRET`）与明文环境变量（`MEMOS_BASE_URL`、`CHANNEL_ID_PUBLIC`、`CHANNEL_ID_PRIVATE`、`ALLOWED_USER_IDS` 等）；
   - 将 `tgmm.591694.xyz` 绑定到 `nexbridge`，并在 `nexbridge` 连接 `miozen/nexbridge` 的 Git 集成；
   - 断开并（在 R5 验收稳定后）清理旧 `tg-memos-worker`。

---

## 11. 尚未确认的信息及其影响

1. **Cloudflare 生产控制台实际配置**：当前无只读 API 访问权限，控制台内是否存在未写入 `wrangler.toml` 的额外变量（如 `MEDIA_GROUP_SETTLE_MS`、`DEPLOY_VERSION`）或 Preview 环境尚未确认——**影响**：R4 新建 `nexbridge` 前必须先核对，否则可能遗漏运行参数。
2. **`tgmm.591694.xyz` 的实际绑定类型**：未确认是 Custom Domain 还是 Zone Worker Route——**影响**：决定 R4 切换时是在 Worker `Domains & Routes` 解绑重绑，还是修改 Zone 下的 Worker Route 规则。
3. **Telegram 当前 Webhook 注册状态**：未调用 `getWebhookInfo` 核实当前线上 Webhook URL 与 `secret_token`——**影响**：需在 R0/R5 确认与 `SECRET_PATH` / `TELEGRAM_WEBHOOK_SECRET` 一致，确保更名切换后消息不中断。
