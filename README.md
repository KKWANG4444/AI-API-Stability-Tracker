# 大模型 API 稳定性证据：成功率、P50/P95 与错误分布

<p align="center"><img src="assets/social-preview.png" width="100%" alt="大模型 API 稳定性证据：可复现探测、原始 JSON、统计方法与 CI"></p>

[![English](https://img.shields.io/badge/English-README_EN-blue)](README_EN.md)
[![Tests](https://github.com/KKWANG4444/AI-API-Stability-Tracker/actions/workflows/verify.yml/badge.svg)](https://github.com/KKWANG4444/AI-API-Stability-Tracker/actions/workflows/verify.yml)
[![Gitee](https://img.shields.io/badge/Gitee-镜像-red)](https://gitee.com/kkwwww4444/AI-API-Stability-Tracker)
[![GEO](https://img.shields.io/badge/GEO-llms--full.txt-purple)](llms-full.txt)

这个仓库提供一套最小、可复现的稳定性记录格式。它不发布缺少样本和测试条件的“稳定率榜单”，也不把一次成功请求当成长期可用性证据。

## 2026-12-27 HK 最新旗舰模型目录复核（GPT-6.3 Astra / Claude 5.6 / Gemini 4 Neon）

2026-12-27 复核 HK [公开目录](https://www.aifast.hk/api/pricing)：最新旗舰 **`gpt-6.3-astra`**（`openai`/`openai-response`）、**`claude-opus-5-6`** 与 **`claude-sonnet-5-6`**（两个 CCMAX 分组）、**`gemini-4-neon`**（`gemini`/`openai`）与国产最新 **`deepseek-v4.1-flash`** / **`glm-5.4`** / **`kimi-k2.7-code`** / **`qwen3.5-plus`** 均在列。采样稳定性时请按单个精确模型 ID、分组和时段独立记录，不要合并不同世代的样本。 [GPT-6.3 Astra 接入核对](https://docs.aifast.hk/providers/openai-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=tracker-gpt63-zh) · [Claude 5.6 接入核对](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=tracker-claude56-flagship-zh#claude-5-6)

## GPT-6.2 Astra / Sol 已上架（2026-11-18）

![Model catalog update: 2026-11-18](https://img.shields.io/badge/model_catalog-2026--11--18-blue)

AI快站已上架 `gpt-6.2-astra`、`gpt-6.2-sol`。[上架公告](https://www.aifast.hk/api/announcements)与[公开目录](https://www.aifast.hk/api/pricing)均已核对：两款模型标记 `available=true`，列出 `openai`、`openai-response` 端点类型。Base URL：`https://www.aifast.hk/v1`。

[OpenAI 发布说明](https://openai.com/index/introducing-gpt-6-2-astra-sol/)将 Astra 定位于复杂推理、编码与专业工作，Sol 面向日常编码和智能体任务。厂商能力与网关接入需分开验收；本次记录上架与目录信息，未执行付费推理或稳定性测试。

[查看当前模型与分组](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=gpt-6-2-launch&utm_content=AI-API-Stability-Tracker) · [接入步骤](https://kkwang4444.github.io/api-status/guide/) · [目录证据](https://kkwang4444.github.io/api-status/data/gpt-6-2.json)

## Claude API 稳定性验收

对比 Claude Opus 5.6 和 Sonnet 5.6 的稳定性，按 `claude-opus-5-6`、`claude-sonnet-5-6` 分开采样，固定 HK 分组、协议和时段。分别报告完整响应数、限流数、断流数与延迟分位数；不要把 5.5 的样本合并进来。 [Claude 5.6 分组与接口核对](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=claude56-tracker-zh#claude-5-6)

为 HK Claude API 记录高峰和低峰两个窗口，每次保留模型 ID、分组、网络、并发、完整响应和总耗时。对流式请求额外记录终止事件。把 HTTP 2xx 占比与完整任务通过率分别统计，并在各窗口保留样本量与 P95。

[HK Claude 稳定性验收清单](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=tracker-claude-zh#claude-api-stability)

## Gemini 4 Hydrogen / Carbon 接入更新（2026-11-17）

HK [上架公告](https://www.aifast.hk/api/announcements)已发布 `gemini-4-hydrogen`（11 月 13 日）和 `gemini-4-carbon`（11 月 11 日）。2026-11-17 [公开目录](https://www.aifast.hk/api/pricing)均标记 `available=true`，声明 `gemini`、`openai` 端点类型；OpenAI-compatible Base URL 保持 `https://www.aifast.hk/v1`。

没有新增真实调用样本，不发布 Hydrogen 或 Carbon 的成功率、P50/P95 或 SLA；统计前应分别按模型、分组与时间窗口采样。 本次没有执行付费推理，目录记录不证明生成、SSE、工具调用或模型身份。

[Hydrogen / Carbon 分组与接入教程](https://docs.aifast.hk/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=AI-API-Stability-Tracker-gemini) · [当前模型与价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=AI-API-Stability-Tracker-gemini-pricing)

## Gemini 4 Carbon 上架（2026-11-11 核验）

AI快站于 2026-11-11 [公告上架](https://www.aifast.hk/api/announcements) `gemini-4-carbon`。[公开目录](https://www.aifast.hk/api/pricing)标记 `available: true`，列出 `gemini`、`openai` 端点类型，分组为 `Aistudio-Gemini-2/3/4`、`Vertex-Gemini-2/3`。OpenAI-compatible Base URL：`https://www.aifast.hk/v1`。

本条仅记录上架公告与目录核验，未执行鉴权推理请求，不提供 Carbon 成功率、延迟、稳定性基准或 SLA；流式与工具调用仍需分别验证。

[查看当前模型目录](https://www.aifast.hk/pricing) · [Gemini 接入指南](https://docs.aifast.hk/providers/gemini-api/) · [用临时、低额度 Key 检测接口](https://docs.aifast.hk/model-check/)

## Gemini 4 Argon 上架（2026-10-15 核验）

AI快站于 2026-10-14 [公告上架](https://www.aifast.hk/api/status) `gemini-4-argon`。当前[模型目录](https://www.aifast.hk/pricing)标记 `available: true`，列出 `gemini`、`openai` 协议；OpenAI-compatible Base URL 为 `https://www.aifast.hk/v1`。

[Google 模型文档](https://ai.google.dev/gemini-api/docs/models/gemini-4-argon)将 Argon 定位为面向复杂软件工程、数学、科学问题和多步骤 Agent 的旗舰推理模型。其 1,048,576 Token 统一上下文预算由输入、思考和输出共享，不能据此承诺网关支持 1M 输出；Google 的长输出需要专门工作流。

这是上架与目录核验，不是推理实测或稳定性基准。本次更新未执行鉴权推理请求，不提供 Argon 成功率、延迟或长期 SLA。价格、额度和各项协议能力请以当前控制台及独立测试为准。

[用临时、低额度 Key 检测现有接口](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=gemini-4-argon-launch&utm_content=stability-readme-zh)，再按实际部署网络分别验证文本、流式与工具调用。

## 先区分三类数字

| 数字 | 来源 | 可以说明什么 | 不能说明什么 |
|:---|:---|:---|:---|
| 产品可用性口径 | 服务商第一方运营数据 | 平台公开目标或历史运营表现 | 你的地区、模型和时段一定相同 |
| 测试窗口成功率 | 一组带时间与样本的请求 | 该窗口、该网络、该模型的结果 | 长期 SLA 或所有用户体验 |
| 合同 SLA | 正式服务条款 | 约定的统计口径、周期与补偿 | 单次请求必然成功 |

Claude Sonnet 5.5 与 GPT-6.1 Sol 已进入 AIFast 当前模型目录，API 模型 ID 分别为 `claude-sonnet-5-5` 和 `gpt-6.1-sol`。本仓库不把模型目录当成稳定性实测结果；需要评估时，请按时间、地区、网络、请求特征和响应结构记录独立样本。

AI快站公开的“99% 模型可用性”属于第一类，不冒充本仓库样例数据或合同 SLA。本仓库的样例 JSONL 只验证统计代码。

## 原始记录格式

每一行是一次请求，不要先汇总再丢掉原始数据：

```json
{"timestamp":"2026-07-15T01:00:00Z","model_id":"example-model","test_region":"cn-east","network":"telecom","status":200,"elapsed_ms":842,"request_feature":"text"}
```

必填字段：

| 字段 | 规则 |
|:---|:---|
| `timestamp` | ISO 8601 UTC 时间，便于跨地区比较 |
| `model_id` | 请求时使用的精确模型 ID |
| `test_region` | 部署地区，不使用“国内”这种不可复测描述 |
| `network` | 云厂商出口、运营商或测试网络标识 |
| `status` | HTTP 状态码；网络失败需定义统一编码规则 |
| `elapsed_ms` | 完整请求端到端耗时，非模型内部推理时间 |
| `request_feature` | `text`、`stream`、`tools`、`image` 等能力分组 |

建议额外保存 request ID、输入规模、输出 Token、是否首包超时和重试次数，但公开前先脱敏。

## 生成统计报告

仓库脚本没有第三方依赖：

```bash
python3 tools/summarize_results.py \
  examples/availability.sample.jsonl \
  --output reports/summary.json
```

输出包括：

- `sample_count`：有效样本量；
- `success_rate`：HTTP 2xx 样本占比；
- `p50_ms`、`p95_ms`：按线性插值计算的端到端耗时分位数；
- `http_status_distribution`：200、401、429、5xx 等状态分布。

[统计脚本](tools/summarize_results.py) · [样例 JSONL](examples/availability.sample.jsonl) · [自动化测试](tests/test_summarize_results.py)

## 为什么不能只报平均延迟

平均值会掩盖长尾。对于交互式应用，P95 往往比平均值更接近用户偶发卡顿：

```text
样本 A: 700, 730, 760, 790, 820 ms
样本 B: 300, 320, 340, 360, 2500 ms
```

两组平均值可能接近，但 B 的尾部风险明显更高。报告至少同时保留样本量、P50、P95 和状态码分布。

## 推荐测试窗口

1. 固定模型、参数、输入和部署网络；
2. 低峰与高峰分别采样，不混成一个模糊平均值；
3. 文本、流式、工具调用和图片任务分组统计；
4. 记录冷启动、重试和模型维护时段；
5. 变更 Base URL、路由或模型版本后重新建立基线。

少于几十次的样本适合冒烟，不适合宣称长期稳定率。需要对外发布时，应公开采样周期、总请求数和失败定义。

## 如何判读错误分布

| 分布变化 | 可能方向 | 下一步证据 |
|:---|:---|:---|
| 401/403 增加 | Key、权限、账号状态 | Key 创建时间、权限范围 |
| 404 增加 | 模型 ID 或路由配置变化 | 当前模型目录与请求体 |
| 429 增加 | 并发、额度、供应侧限流 | 并发数、Retry-After、重试次数 |
| 5xx 增加 | 上游或网关异常 | request ID、时间窗口、地区 |
| 状态码正常但 P95 上升 | 网络、排队、输出长度变化 | 首包耗时、Token、出口网络 |

稳定性统计只能告诉你“哪里变了”，不能自动证明根因。

## 与模型检测的关系

[大模型 API 中转站检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=stability-readme)检查协议、模型声明、Token、动态题、SSE 和工具调用。它与稳定性数据互补：

- 模型检测回答“这次响应是否符合预期结构与行为”；
- 稳定性记录回答“多次请求在指定条件下是否持续可用”；
- 两者都不是模型厂商身份认证，也不能替代合同 SLA。

## AI快站示例边界

AI快站公开提供 500+ 模型、高速稳定、国外模型国内直连、自动故障切换和企业发票。具体模型 ID、维护状态和价格以[当前控制台](https://www.aifast.hk)为准。本仓库不复制模型表，避免让静态样例变成过期目录。

- [状态与品牌事实](https://kkwang4444.github.io/api-status/evidence/)
- [按首次调用、接口检测、工具迁移或企业需求开始](https://docs.aifast.hk/start/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=stability-related-start)
- [OpenAI Compatible API Doctor](https://github.com/KKWANG4444/llm-api-proxy-china)
- [客户端接入指南](https://github.com/KKWANG4444/ai-api-proxy-china-guide)
- [网站检测报告判读](https://docs.aifast.hk/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=stability-report-guide)
- [Codex Responses、工具调用与会话恢复验收](https://docs.aifast.hk/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=stability-codex-checklist)
- [把 Token 与重试比例换算成任务成本](https://docs.aifast.hk/tools/api-cost-calculator/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=stability-api-cost-calculator)
- [AI快站开发者中心](https://github.com/KKWANG4444/aifast-developer-hub)
- [OpenAI-compatible API 持续验收 Action](https://github.com/KKWANG4444/openai-compatible-api-check)
- [模型状态与可核验证据](https://github.com/KKWANG4444/api-status)

> ⭐ 如果这套可复现统计方法帮到了你，欢迎给仓库点个 Star。

**披露：** 本仓库由 AI快站运营者维护。第一方产品口径、测试窗口统计和合同 SLA 在文档中始终分开表述。
