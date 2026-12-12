# Claude Code / Codex CLI / Cursor / Cherry Studio 第三方 API 中转站接入与排错指南

面向将 **Claude Code、Codex CLI、Cursor、Cline / Roo Code、Cherry Studio、n8n / Dify** 接入第三方 AI API 中转站（One-API / New-API 兼容网关）的开发者，聚焦 **401 / 403 / 404 报错排查、`wire_api = "responses"` 路径纠偏、余额折算与充值前状态核验**。

## 快速入口（按你的问题直达）

| 当前问题 | 直接使用（零密钥上传） |
| :--- | :--- |
| 充值前核对中转站近 30 天官网可达记录 | [中转站存活榜 `/alive`](https://jvlangai.com/alive?utm_source=github&utm_campaign=tutorial-share) |
| 账单扣了余额单位，想知道实际花了多少人民币 | [余额换算器 `/guides/api-cost#calculator`](https://jvlangai.com/guides/api-cost?utm_source=github&utm_campaign=tutorial-share#calculator) |
| 模型单价相同，核对不同分组倍率/充值比例差价 | [计费倍率换算 `/tools/relay-rate-auditor`](https://jvlangai.com/tools/relay-rate-auditor?utm_source=github&utm_campaign=tutorial-share) |
| Claude Code / Codex CLI 环境变量与 `config.toml` 生成 | [客户端配置生成器 `/tools/config-generator`](https://jvlangai.com/tools/config-generator?utm_source=github&utm_campaign=tutorial-share) |
| n8n / Dify / Coze 报 `/v1/v1` 404 路径纠偏 | [工作流接入纠偏 `/tools/workflow-relay-config`](https://jvlangai.com/tools/workflow-relay-config?utm_source=github&utm_campaign=tutorial-share) |

> **2026-12-12 探活快照（[`alive.json`](https://jvlangai.com/assets/v2/data/alive.json)）**：共跟踪 **776** 家中转站 —— 稳定在线 **356** 家、近期波动 **7** 家、连续失联 **410** 家、证据不足 **3** 家。  
> **边界声明**：官网可达不代表 API 调用通过或资金安全，单次失联不等于跑路；实际可用性请以小额实测为准。

---

## 1. Claude Code 接入与 401 / 403 / 404 排查

> 以下所有域名与密钥均为占位示例，**切勿在公共脚本或网页工具中填写真实 API Key**。

### 标准环境变量（先清冲突变量）

很多 `401 Unauthorized` 报错是因为终端里同时残留了 `ANTHROPIC_API_KEY`，导致 Claude Code 优先发送旧 Key 而忽略 `ANTHROPIC_AUTH_TOKEN`。

```bash
# macOS / Linux (Bash / Zsh)
unset ANTHROPIC_API_KEY
export ANTHROPIC_BASE_URL="https://api.example-relay.test"
export ANTHROPIC_AUTH_TOKEN="sk-your-key-here"
claude
```

```powershell
# Windows PowerShell
Remove-Item Env:ANTHROPIC_API_KEY -ErrorAction SilentlyContinue
$env:ANTHROPIC_BASE_URL = "https://api.example-relay.test"
$env:ANTHROPIC_AUTH_TOKEN = "sk-your-key-here"
claude
```

### 高频报错速查

| 报错码 / 现象 | 常见根因 | 排查步骤 |
| :--- | :--- | :--- |
| **`401 Unauthorized` / `invalid x-api-key`** | 同时设置了 `ANTHROPIC_API_KEY` 与 `ANTHROPIC_AUTH_TOKEN`，或令牌分组未勾选 Claude 模型 | 先执行 `unset ANTHROPIC_API_KEY`，仅保留 `ANTHROPIC_AUTH_TOKEN`；在服务商后台核对令牌分组权限 |
| **`404 Not Found`** | `ANTHROPIC_BASE_URL` 末尾多加或少加了 `/v1` | 原生 Anthropic 透传网关通常**不带** `/v1`（如 `https://api.example-relay.test`）；若仍报 404 再核对服务商文档是否要求带 `/v1` |
| **`403 Forbidden`** | 令牌绑定了仅限 OpenAI 分组、地区受限或账户余额不足 | 检查令牌分组与账户余额；确认中转站支持 Anthropic Messages 协议 |
| **`429 Too Many Requests` / `529 Overloaded`** | 共享号池并发打满或上游限流 | 核对 [存活榜 `/alive`](https://jvlangai.com/alive?utm_source=github&utm_campaign=tutorial-share) 与 [Claude API 专区](https://jvlangai.com/best/claude-api?utm_source=github&utm_campaign=tutorial-share) 的近期状态 |
| **账单偏高 / Prompt Caching 未命中** | 网关未透传缓存头或缓存计费倍率不同 | 检查响应中 `cache_read_input_tokens` 是否非零，并结合 [倍率换算工具](https://jvlangai.com/tools/relay-rate-auditor?utm_source=github&utm_campaign=tutorial-share) 核对分组倍率 |

---

## 2. Codex CLI `config.toml` 与 `/responses/responses` 404 对照表

### 标准配置（`~/.codex/config.toml`）

```toml
model_provider = "relay"
model = "gpt-5.4"

[model_providers.relay]
name = "Example Relay"
base_url = "https://api.example-relay.test/v1"
env_key = "OPENAI_API_KEY"
wire_api = "responses"
```

### 路径拼接 404 对照（无密钥示例）

| 你填的 `base_url` | 客户端实际请求路径 | 结果 | 正确改法 |
| :--- | :--- | :--- | :--- |
| `https://api.example-relay.test/v1/responses` | `.../v1/responses/responses` | **404** | 去掉末尾 `/responses`，改为 `https://api.example-relay.test/v1` |
| `https://api.example-relay.test/v1/`（部分版本） | `.../v1//responses` | **404** | 去掉末尾斜杠，改为 `https://api.example-relay.test/v1` |
| `https://api.example-relay.test/v1/v1` | `.../v1/v1/responses` | **404** | 折叠重复 `/v1`，改为 `https://api.example-relay.test/v1` |
| `https://api.example-relay.test/v1` | `.../v1/responses` | 正常路径 | 若网关不支持 Responses API，按服务商文档切换兼容模式 |

- 完整 Codex CLI 接入与报错排查：[Codex 接入指南 `/guides/codex`](https://jvlangai.com/guides/codex?utm_source=github&utm_campaign=tutorial-share)
- Codex 额度重置周期说明：[Codex 额度重置 `/codex-reset`](https://jvlangai.com/codex-reset?utm_source=github&utm_campaign=tutorial-share)
- 近 30 天支持 Codex 的中转站列表：[Codex API 专区 `/best/codex-api`](https://jvlangai.com/best/codex-api?utm_source=github&utm_campaign=tutorial-share)

---

## 3. Cursor / Cherry Studio / Cline / n8n / Dify 避坑清单

1. **Cursor**：在 `Settings -> Models -> Override OpenAI Base URL` 填 `https://api.example-relay.test/v1`，手动添加目标模型完整名称。
2. **Cherry Studio**：默认会自动在 Base URL 后拼接 `/v1/chat/completions`；若服务商路径非标准，请在 URL 末尾加 `#` 禁止自动拼接。
3. **Cline / Roo Code**：开启 Prompt Caching 后，建议在服务商日志核对 `cache_read_input_tokens` 是否生效。
4. **n8n / Dify / Coze**：OpenAI 节点默认会自动拼 `/chat/completions` 或 `/v1`，误填完整端点会触发 `/v1/v1` 404；可用 [工作流配置纠偏页](https://jvlangai.com/tools/workflow-relay-config?utm_source=github&utm_campaign=tutorial-share) 一键去重校验。

---

## 4. 余额换算与分组倍率（虚拟示例）

> 以下为**虚拟示例**，仅演示计算公式，不代表任何具体服务商报价。

**账单上都扣了 5 个余额单位，实际花的钱一样吗？**
- **假设账户甲**：实付 `80` 元到账 `100` 余额单位 → 每扣 `5` 单位摊掉 `5 × 80 ÷ 100 = 4.00` 元；
- **假设账户乙**：实付 `100` 元到账 `160` 余额单位 → 每扣 `5` 单位摊掉 `5 × 100 ÷ 160 = 3.125` 元；
- 两者相差 `0.875` 元。公式：`本次扣减 × 充值实付 ÷ 实际到账`（到账与扣减须为同一种余额单位，不同平台对同一任务的扣减量与分组倍率可能不同）。

- 直接填自己的数字验算：[余额换算器 `/guides/api-cost#calculator`](https://jvlangai.com/guides/api-cost?utm_source=github&utm_campaign=tutorial-share#calculator)
- 对比相同单价下的不同分组倍率：[计费倍率换算 `/tools/relay-rate-auditor`](https://jvlangai.com/tools/relay-rate-auditor?utm_source=github&utm_campaign=tutorial-share)

---

## 5. 相关工具、披露与联系

- **自动化探活数据与命令行查活脚本**：[2EU55/ai-api-relay-monitor](https://github.com/2EU55/ai-api-relay-monitor)
- **无需折腾 API Key 的成品号/代充参考**：[GPT / Codex 成品号比价 `/gpt-recharge`](https://jvlangai.com/gpt-recharge?utm_source=github&utm_campaign=tutorial-share)
- **Remote MCP（免安装查询存活与比价）**：`https://jvlangai.com/mcp`
- **巨浪 AI 官网**：[jvlangai.com](https://jvlangai.com/?utm_source=github&utm_campaign=tutorial-share)
- **透明披露**：站内标注的 `USD_CREDIT` 为服务商站内美元余额单位（充值汇率未统一核验，不直接折算美元折扣）；广告 / 赞助推荐位均独立标注，不影响自然列表与探活记录。
- **商务 / 客服微信**：`Fi1oveafs`（昵称 `2EU5`，第三位为数字 `1`）
