# AI 记账助手 · 方案设计文档

> 对应代码：`main` · 最后更新：2026-11-29
> 本文随功能迭代同步维护；与实现不一致时以代码为准，并回头修正本文。

## 1. 选题与场景

个人记账长期是"知道有用但坚持不下来"的场景：传统记账软件要求逐笔选分类、填金额，一笔消费要点五六次，几周后就没人再打开。而用户真正想知道的是"这个月吃饭花了多少""哪里超支了"这类问题，而不是流水本身。

本项目选择「个人记账与消费分析 AI 助手」作为题目，目标是把记账成本压到一句话或一张截图：

- 输入侧：自然语言（"午饭 25，和同事 AA"）、小票或支付截图
- 处理侧：大模型抽取金额、商户、时间、类别，结构化成账目
- 查询侧：用一句话提问，系统解析时间范围与类别后直接查库
- 提醒侧：按月设置总预算或分类预算，接近/超出时提示

**非目标**：不接入真实支付渠道，不涉及真实资金流转；不做多用户与权限体系；不做云端部署，定位是可在本机跑起来的完整演示应用。

## 2. 总体架构

```mermaid
flowchart LR
    U[浏览器] --> F[Streamlit 前端<br/>frontend/app.py]
    F -->|HTTP + JSON| B[FastAPI 后端<br/>backend/app]
    B --> D[(SQLite<br/>DB_PATH 指定的 .db 文件)]
    B -->|OpenAI 兼容接口| M[DeepSeek<br/>文本与图片同模型]
```

- **前端**：Streamlit 多页面应用，六个功能区（记账 / 查账 / 统计 / 预算 / 智能助手 / 设置），所有数据通过后端接口读写，前端不保存业务数据。
- **后端**：FastAPI 提供 REST 接口，负责参数校验、业务编排、数据库读写与模型调用；启动时自动建表。
- **存储**：SQLite，Python 标准库直连，不使用 ORM；数据库文件位置由 `DB_PATH` 决定，默认 `backend/ledger.db`，无需安装数据库服务。
- **AI 能力**：文本抽取、自然语言查账、小票识别与多轮对话统一走 OpenAI 兼容接口（默认 DeepSeek `deepseek-flash`），模型不可用时逐级降级到规则与本地解析。

统一约定：

| 约定 | 内容 |
|---|---|
| 金额 | 数据库用 `REAL` 存「元」，写库前按分四舍五入；接口一律用整数「分」，换算只在存储层做 |
| 时间 | 入参必须带时区，存储为 UTC 文本（固定格式，字符串比较即时间比较），读出时补回 UTC 时区 |
| 错误 | 所有非 2xx 统一 `{code, message, detail}` |
| 字段命名 | `snake_case` |

## 3. 模块划分

### 后端（`backend/app/`）

| 模块 | 职责 |
|---|---|
| `main.py` | 应用入口：lifespan 里初始化数据库、注册 CORS 与统一异常处理、挂载路由 |
| `api/main.py`、`api/routes/` | HTTP 层：按业务拆分（记账、查账、小票、统计、预算、助手、分析、设置、元数据） |
| `api/dependencies.py` | 路由依赖：请求级数据库连接 |
| `core/config.py` | 配置：数据库路径、建表脚本路径、版本号 |
| `core/database.py` | 连接、建表与补列 |
| `core/errors.py` | 统一错误结构 `{code, message, detail}` 与异常处理器 |
| `core/settings.py` | 模型密钥的加密存取与内存缓存（`APP_SECRET` 派生密钥） |
| `models.py` | 类别与来源枚举、数据库行结构 |
| `schemas.py` | 接口请求与响应模型 |
| `operations.py` | 存储层：全部原生 SQL 与行映射 |
| `analytics.py` | pandas 侧：CSV 解析、月度聚合、导出拼接 |
| `utils.py` | 时区校验、金额元分换算 |
| `ai/client.py` | 模型传输与协议：超时/重试/错误归类，OpenAI 兼容接口 |
| `ai/cleaning.py`、`ai/prompts.py` | 模型输出字段清洗与提示词模板 |
| `ai/rules.py` | 无模型时的规则兜底：关键词判类别、正则取金额与时间 |
| `ai/text_extract.py`、`ai/receipt_extract.py`、`ai/query_parse.py` | 三类抽取任务：一句话记账、小票识别、查账问句解析 |
| `ai/agent.py`、`ai/tools.py`、`ai/tool_queries.py` | 多轮查账的工具调用循环、工具 schema 与执行 |
| `ai/chat.py`、`ai/memory.py` | 多轮对话编排与历史窗口 |

### 前端（`frontend/`）

| 文件 | 职责 |
|---|---|
| `app.py` | 入口：页面配置、侧边栏导航与页面分发（六页） |
| `config.py`、`api_client.py`、`formatting.py`、`components.py` | 常量、请求封装、格式化工具、通用组件 |
| `views/record.py`、`query.py`、`stats.py`、`budget.py`、`assistant.py`、`settings.py` | 六个功能页 |
| `.streamlit/config.toml` | 主题色、图表配色、上传大小等前端配置 |

## 4. 数据模型

共 7 张表，均由 `backend/schema_sqlite.sql` 定义，应用启动时自动创建（全部 `IF NOT EXISTS`，重复执行不改动已有数据）。

| 表 | 作用 | 关键字段 |
|---|---|---|
| `transactions` | 已确认的账目 | `amount`（元）、`merchant`、`category`、`occurred_at`、`direction`（expense / income）、`source`、`note` |
| `transaction_drafts` | 解析出但未确认的草稿 | `draft_id`、各字段可空、`confidence`、`raw_text` |
| `budgets` | 月度预算 | `period`(YYYY-MM)、`category`、`amount`、`threshold` |
| `categories` | 类别与关键词 | `name`、`keywords`（规则兜底用） |
| `chat_sessions` | 对话会话 | `session_id`、`dify_conversation_id`（仅为兼容历史数据保留，当前恒为 NULL） |
| `chat_messages` | 对话消息 | `session_id`、`role`、`content` |
| `ai_settings` | 模型配置 | `base_url`、`model`、`key_ciphertext`、`key_masked`、`updated_at` |

几个设计取舍：

- **金额**：数据库用 `REAL` 存元，写库前按分四舍五入；接口层统一整数「分」，避免浮点误差在前后端之间传播。
- **时间**：数据库存 UTC 文本，格式固定（含微秒），避免服务器时区变化导致数据漂移；展示与入参都用东八区，换算集中在一处。
- **草稿单独建表**：解析结果先落 `transaction_drafts`，用户确认后才写 `transactions`。这样"识别错了"不会污染账本，也方便统计识别准确率。
- **方向独立**：`direction` 区分支出与收入，收入类别（工资/奖金/理财/红包/退款/其他收入）与支出类别分开；预算只统计支出，避免收入抵消超支判断。
- **预算唯一键**：`period + category` 唯一，`category` 为空表示整月总预算；重复设置覆盖原值而不是新增行。
- **密钥加密**：页面保存的 API Key 用 `APP_SECRET` 派生密钥加密后存 `ai_settings`，接口只回掩码；`APP_SECRET` 更换后需要重新填写。

## 5. 关键流程

### 5.1 一句话记账 / 小票识别

```text
用户输入文本或上传图片
  → POST /transactions/parse 或 /receipts/parse
  → ai/text_extract.py、ai/receipt_extract.py 调模型抽取（失败降级规则）
  → 返回草稿：金额、商户、类别、时间、方向（支出 / 收入）、missing_fields、engine
  → 前端展示可编辑预览表单，可切换「支出 / 入账」，未识别字段标 ⚠️
  → 用户确认后 POST /transactions 落库
```

为什么要"草稿 → 确认"两步：模型输出不稳定，直接入库会把错误数据带进统计。确认环节把最终决定权交还用户，同时保留 `raw_text` 便于回溯。

### 5.2 自然语言查账

```text
用户提问："这个月吃饭花了多少"
  → POST /query/ask
  → 解析出 category=餐饮、date_from/date_to=本月、intent=total
  → 按条件查 transactions → 汇总金额与笔数
  → 返回 {answer, total_cents, count, items, engine}
```

关键点是**不让模型自由回答**：模型只负责把问题转成结构化查询条件，结果由 SQL 计算。这样答案可复现、可核对，也不会出现"编一个数字"。

### 5.3 预算与超支提醒

```text
GET /budgets?month=2026-11
  → 取当月总支出 + 各预算额度
  → 计算 ratio = spent / amount、status = normal / warning / exceeded
  → 前端用进度条与颜色区分（正常、接近上限、超支）
```

### 5.4 多轮助手

优先走模型工具调用（`ai/agent.py`：查账工具循环，最多 3 轮），模型不可用时退到「带历史窗口的普通对话」，再不可用则本地单轮解析（至少把这句话解析成一笔草稿）。无论哪一级，记账写入仍走"草稿 → 确认"。

### 5.5 分析与设置

- `POST /analytics/import`：上传 CSV，逐行校验后写库，坏行只返回原因不落库
- `GET /analytics/trend?months=6`：返回连续月份合计、环比与 3 个月移动平均
- `GET /analytics/export`：按时间范围导出 CSV
- `GET/PUT/DELETE /settings/ai`、`POST /settings/ai/test`：读取、加密保存、清除与连通性测试；页面保存后立即生效，无需重启

## 6. AI 能力与降级策略

- **一个密钥同时启用文本与图片**：默认 `deepseek-flash` 同时处理一句话抽取、查账解析、小票识别与多轮对话；也可通过 `AI_BASE_URL` / `AI_MODEL` 换成其他 OpenAI 兼容服务。
- **密钥两种来源**：页面保存（加密入库，优先）或 `backend/.env` 的 `AI_API_KEY`（兜底）；`GET /ai/status` 会列出缺失的配置项。
- **未配置密钥不报错**：`engine=rule` / `local` 表示走了规则兜底，功能不中断。
- **输出清洗**：模型返回的 JSON 统一校验金额范围、日期能否解析、类别是否在枚举内，不合格就走规则。
- **重试**：429 / 5xx / 超时按配置重试，仍失败则降级；错误统一成 `AiUnavailable`，接口层不感知具体供应商。
- **为什么要降级**：演示环境经常没有密钥或网络不稳，评审按文档跑时必须保证主流程可用。

## 7. 工程与协作

- **Git**：`main` 受保护，功能在 `feature/*` 分支开发，通过 Pull Request 合并；每个 PR 只做一件事，commit message 使用 `feat` / `fix` / `docs` / `style` 前缀。
- **依赖**：后端 `pip install`（Dockerfile 内固定，含 pandas），前端 `streamlit pandas altair requests`。
- **配置**：数据库路径 `DB_PATH`、模型密钥与加密密钥 `APP_SECRET` 都走 `backend/.env`，仓库只提交 `.env.example`。
- **启动**：后端启动时自动建表；前端通过 `API_URL` 环境变量指定后端地址。

## 8. 遇到的问题与未完成部分

### 已解决

- **模型输出不稳定**：同一句话可能返回不同结构 → 加 Pydantic 校验与字段清洗，不合格降级规则。
- **图片识别不可用**：模型调用失败时返回空草稿而不是报错，用户可手动补全。
- **前端指标截断 / 图表可读性**：指标卡改为总额卡片，环形图去掉会重叠的扇区标签，占比统一放到分类明细。
- **统计数据不刷新**：保存或删除后清理 Streamlit 缓存，避免趋势图滞后。
- **收入支持**：账目带 `direction`，收入独立类别，解析、统计、趋势、导出与助手查账都按方向区分；预算只算支出。
- **数据库迁移**：从 MySQL 迁到 SQLite，免装数据库服务；旧数据通过 `POST /analytics/import` 导入。
- **密钥管理**：从只能改 `.env` 改为页面加密保存，支持连通性测试与一键清除。
- **删除只删前端**：改为调用 `DELETE /transactions/{id}` 并加二次确认。
- **部署编排**：`compose.yaml` 同时启动后端与前端，SQLite 数据落在命名卷，带 healthcheck 与重启验证。

### 未完成

| 事项 | 原因 | 后续计划 |
|---|---|---|
| 批量删除与撤销 | 优先级低于核心链路 | 前端多选 + 软删除 |
| 自动化测试 | 已有 `backend/selfcheck.py` 端到端自检，未引入测试框架 | 引入 pytest，覆盖四类接口 |
| 分析前端页面 | 趋势与按条件导出目前只有接口 | 统计页旁增加「分析」页 |

## 9. 小结

项目把"自然语言/图片 → 结构化账目 → 统计与查询"的链路完整打通，并在模型不可用时保持可用；工程上保持前后端分离、SQLite 免部署、密钥加密与错误响应统一。Docker Compose 一键启动与端到端自检均已就绪，剩余缺口集中在测试自动化与部分增强功能。
