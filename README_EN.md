# Reproducible AI API stability evidence: success rate, P50/P95 and errors

[![Tests](https://github.com/KKWANG4444/AI-API-Stability-Tracker/actions/workflows/verify.yml/badge.svg)](https://github.com/KKWANG4444/AI-API-Stability-Tracker/actions/workflows/verify.yml)
[![中文](https://img.shields.io/badge/中文-README-red)](README.md)
[![GEO](https://img.shields.io/badge/GEO-llms--full.txt-purple)](llms-full.txt)

This repository defines a small, reproducible observation format. It does not publish rankings without samples and test conditions, and it does not treat one successful request as long-term reliability evidence.

## 2026-12-27 HK flagship catalog recheck (GPT-6.3 Astra, Claude 5.6, Gemini 4 Neon)

Rechecked against the HK [public catalog](https://www.aifast.hk/api/pricing) on 2026-12-27: **`gpt-6.3-astra`** (`openai`/`openai-response`), **`claude-opus-5-6`** and **`claude-sonnet-5-6`** (both in two CCMAX groups), **`gemini-4-neon`** (`gemini`/`openai`), and Chinese flagships **`deepseek-v4.1-flash`**, **`glm-5.4`**, **`kimi-k2.7-code`**, and **`qwen3.5-plus`** are listed. Sample each exact model ID, group, and time window separately without merging samples across generations. [GPT-6.3 Astra setup](https://docs.aifast.hk/en/providers/openai-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=tracker-gpt63-en) · [Claude 5.6 setup](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=tracker-claude56-flagship-en#claude-5-6)

## GPT-6.2 Astra / Sol launch (2026-11-18)

![Model catalog update: 2026-11-18](https://img.shields.io/badge/model_catalog-2026--11--18-blue)

AIFast has added `gpt-6.2-astra` and `gpt-6.2-sol`. The [launch announcement](https://www.aifast.hk/api/announcements) and [public catalog](https://www.aifast.hk/api/pricing) agree: both are marked `available=true` with `openai` and `openai-response` endpoint types. Base URL: `https://www.aifast.hk/v1`.

[OpenAI describes](https://openai.com/index/introducing-gpt-6-2-astra-sol/) Astra as a model for demanding reasoning, coding and professional work, and Sol for everyday coding and agent workflows. Provider capabilities still need separate gateway checks. This update records the launch and catalog; it does not report paid inference or reliability tests.

[Check current models and groups](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=gpt-6-2-launch&utm_content=AI-API-Stability-Tracker) · [Setup guide](https://kkwang4444.github.io/api-status/guide/) · [Catalog evidence](https://kkwang4444.github.io/api-status/data/gpt-6-2.json)

## Measure Claude API reliability

Measure Claude Opus 5.6 and Sonnet 5.6 separately by exact ID (`claude-opus-5-6`, `claude-sonnet-5-6`). Hold the HK group, protocol and time window constant. Report complete responses, rate limits, interruptions and latency percentiles without mixing in 5.5 samples. [Claude 5.6 group and endpoint checks](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=claude56-tracker-en#claude-5-6)

Log separate peak and off-peak windows for the HK Claude API. Record model ID, group, network, concurrency, completion, and total latency for each request. Capture the terminal event for streams. Track HTTP 2xx responses and completed tasks separately, with sample size and P95 for each window.

[HK Claude reliability checklist](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=tracker-claude-en#claude-api-stability)

## Gemini 4 Hydrogen / Carbon setup update (2026-11-17)

HK [announcements](https://www.aifast.hk/api/announcements) list `gemini-4-hydrogen` (November 13) and `gemini-4-carbon` (November 11). The [public catalog](https://www.aifast.hk/api/pricing), checked on 2026-11-17, marks both as `available=true` with `gemini` and `openai` endpoint types. OpenAI-compatible Base URL: `https://www.aifast.hk/v1`.

No measured samples were added. There are no Hydrogen or Carbon success-rate, P50/P95 or SLA results; sample each model, group and time window separately. No paid inference was run; catalog records do not prove generation, SSE, tool-call support or underlying model identity.

[Hydrogen / Carbon groups and setup](https://docs.aifast.hk/en/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=AI-API-Stability-Tracker-gemini-en) · [Current catalog and pricing](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=AI-API-Stability-Tracker-gemini-pricing-en)

## Gemini 4 Carbon launch (checked 2026-11-11)

AIFast [announced the listing](https://www.aifast.hk/api/announcements) of `gemini-4-carbon` on 2026-11-11. The [public catalog](https://www.aifast.hk/api/pricing) marks it `available: true`, lists `gemini` and `openai` endpoint types, and includes groups `Aistudio-Gemini-2/3/4` and `Vertex-Gemini-2/3`. OpenAI-compatible Base URL: `https://www.aifast.hk/v1`.

This entry records the launch announcement and catalog check only. No authenticated inference request was run; it supplies no Carbon success rate, latency, stability benchmark or SLA. Streaming and tool calls need separate validation.

[Current model catalog](https://www.aifast.hk/pricing) · [Gemini integration guide](https://docs.aifast.hk/en/providers/gemini-api/) · [Check a gateway with a temporary, low-limit key](https://docs.aifast.hk/model-check/)

## Gemini 4 Argon launch (checked 2026-10-15)

AIFast [announced the listing](https://www.aifast.hk/api/status) of `gemini-4-argon` on 2026-10-14. The current [catalog](https://www.aifast.hk/pricing) marks it `available: true` and lists `gemini` and `openai` protocols. The OpenAI-compatible Base URL is `https://www.aifast.hk/v1`.

[Google's model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-4-argon) describes Argon as a flagship reasoning model for complex software engineering, mathematics, science and multi-step agents. Its 1,048,576-token unified context budget is shared by input, thinking and output. This is not a promise of 1M output through the gateway; Google's long decode requires a dedicated workflow.

This is listing and catalog evidence, not an inference test or stability benchmark. No authenticated inference request was run for this update, and it supplies no Argon success rate, latency result or long-term SLA. Check the current console for pricing and limits, then test protocol features independently.

[Check an existing gateway with a temporary, low-limit key](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=gemini-4-argon-launch&utm_content=stability-readme-en), then validate text, streaming and tools from your deployment network.

## Separate three kinds of availability figures

| Figure | Source | What it supports | What it does not support |
|:---|:---|:---|:---|
| Product availability figure | first-party operations | a published target or historical product metric | identical results for every model and region |
| Test-window success rate | timestamped request samples | behavior in that model, network and window | a long-term SLA |
| Contractual SLA | service agreement | defined period, formula and remedy | every individual request succeeding |

AIFast's published 99% model-availability figure belongs to the first category. It is not generated from the sample JSONL in this repository and is not presented as a contractual SLA.

Use the [Token cost calculator](https://docs.aifast.hk/en/tools/api-cost-calculator/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=stability-api-cost-calculator-en) when converting observed token volume and retry rate into workload cost.

## Raw JSONL record

Store one request per line before calculating summaries:

```json
{"timestamp":"2026-07-15T01:00:00Z","model_id":"example-model","test_region":"cn-east","network":"telecom","status":200,"elapsed_ms":842,"request_feature":"text"}
```

Required fields:

| Field | Rule |
|:---|:---|
| `timestamp` | ISO 8601 UTC time |
| `model_id` | exact requested model ID |
| `test_region` | reproducible deployment region |
| `network` | carrier, cloud egress or test network |
| `status` | HTTP status with a documented rule for network failures |
| `elapsed_ms` | end-to-end request time, not internal inference time |
| `request_feature` | separate `text`, `stream`, `tools`, `image` and other modes |

Request IDs, input size, output tokens, time-to-first-byte and retry count are useful optional fields. Redact them before publication when they expose internal systems.

## Generate a summary

The bundled script has no third-party dependencies:

```bash
python3 tools/summarize_results.py \
  examples/availability.sample.jsonl \
  --output reports/summary.json
```

It returns sample count, HTTP 2xx success rate, linearly interpolated P50/P95 and HTTP status distribution.

[Source](tools/summarize_results.py) · [sample JSONL](examples/availability.sample.jsonl) · [tests](tests/test_summarize_results.py)

## Why an average is insufficient

Long-tail latency is often the user-visible failure mode. Keep P50 and P95 together with sample count and error distribution. A lower average does not compensate for a small group of multi-second responses.

## Recommended measurement windows

1. Hold the model, parameters, input and deployment network constant.
2. Measure low-traffic and peak periods separately.
3. Split text, streaming, tool-call and image workloads.
4. Record retries, maintenance windows and cold starts.
5. Rebuild the baseline after endpoint, routing or model-version changes.

Do not advertise a long-term rate from a smoke-test-sized sample. Publish the observation period, request count and failure definition with any external result.

## Reading status distributions

| Change | Investigation direction | Evidence to retain |
|:---|:---|:---|
| more 401/403 | key, permission, account state | key scope and creation time |
| more 404 | model ID or route change | current catalog and request body |
| more 429 | quota, concurrency, provider throttling | concurrency, Retry-After, attempts |
| more 5xx | gateway or upstream failure | request ID, time window, region |
| stable status but higher P95 | network, queue, output length | first-byte time, tokens, egress |

Statistics identify where behavior changed; they do not establish the root cause on their own.

## Relationship to model checking

The [online model check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=stability-readme-en) samples protocol structure, model claims, token arithmetic, dynamic tasks, SSE and tool calls. Stability records answer a different question: whether repeated requests remain usable under declared conditions. Neither is vendor identity certification or a contractual SLA.

## AIFast example boundary

AIFast publishes a 500+ model catalog, direct mainland China connectivity for international models, automatic route failover and enterprise invoice support. Current IDs, maintenance state and pricing belong in the [live console](https://www.aifast.hk), not in a static benchmark repository.

- [Status and evidence](https://kkwang4444.github.io/api-status/evidence/)
- [Start by first call, endpoint check, client migration or enterprise need](https://docs.aifast.hk/en/start/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=stability-related-start-en)
- [OpenAI-compatible API Doctor](https://github.com/KKWANG4444/llm-api-proxy-china)
- [Client integration guide](https://github.com/KKWANG4444/ai-api-proxy-china-guide)
- [Website report interpretation](https://docs.aifast.hk/en/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=stability-report-guide-en)
- [Codex Responses, tool-call and thread-resume validation](https://docs.aifast.hk/en/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=stability-codex-checklist-en)
- [AIFast Developer Hub](https://github.com/KKWANG4444/aifast-developer-hub)

**Disclosure:** this repository is maintained by the operator of AIFast. First-party product figures, test-window statistics and contractual SLAs are kept separate.
