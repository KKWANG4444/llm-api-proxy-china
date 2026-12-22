# LLM API gateway verification and troubleshooting

Start from the evidence: [no-call report examples](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-sample-report-en#sample-report) distinguish authentication rejection, incomplete SSE and matching model labels. The [401 guide](https://docs.aifast.hk/en/troubleshooting/401-invalid-api-key/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-evidence-en) includes a credential-free record template; the [Claude Code guide](https://docs.aifast.hk/en/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-client-evidence-en) checks versions, credential sources and request paths. Examples are synthetic, send no model requests, and do not endorse service performance.

[![中文](https://img.shields.io/badge/中文-README-red)](README.md)
[![Model check](https://img.shields.io/badge/Model-check-22c55e)](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-badge-model-check-en)
[![Claude Code](https://img.shields.io/badge/Claude_Code-triage-7c3aed)](https://docs.aifast.hk/en/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-badge-claude-code-en)
[![Codex checks](https://img.shields.io/badge/Codex-checklist-2563eb)](https://docs.aifast.hk/en/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-badge-codex-check-en)

Use this repository when an LLM API proxy in China or an OpenAI-compatible API gateway returns confusing results: HTTP 200 with the wrong schema, unstable streaming, missing tool calls, unexplained token fields, model-routing concerns, or intermittent 401, 404, 429 and 5xx responses.

This is a troubleshooting and acceptance guide. For first-time setup, use the [OpenAI-compatible integration guide](https://docs.aifast.hk/en/guides/openai-compatible-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-triage-openai-compatible-en) or the [Cursor custom API guide](https://docs.aifast.hk/en/tools/cursor/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-triage-cursor-en).

> **Already have an endpoint:** for a known `401`, `404`, `429`, `5xx` or client error, start with the matching symptom below; a full diagnostic run is not required. To check protocol and model behavior, use a public HTTPS Base URL, temporary limited key and model ID to [run the browser-based model quality check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-hero-model-check-en), then [interpret each report section](https://docs.aifast.hk/en/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-hero-report-guide-en). No diagnostic program download is required; real probe requests may incur API charges.

**Only 4 passes in 10 attempts?** In this example, three requests hit rate limits and two streams ended early. Four of five complete answers passed (80%), but only four of ten attempts passed (40%). Check delivery before blaming model quality. [Compare two runs locally without a key](https://docs.aifast.hk/en/model-check/?utm_campaign=model-check&utm_content=llm-rates-en#pass-rates).

## Start from the symptom

| Symptom | Start here |
|:---|:---|
| Suspected model degradation, wrapping, or missing protocol behavior | [Online model check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-task-model-check-en) · [Repeatable degradation tests and interpretation](https://docs.aifast.hk/en/guides/model-api-downgrade-detection/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-task-degradation-en) |
| Claude Code ignores variables, returns 401, calls `/v1/v1/messages`, or returns `model not found` on Claude 5.6 | [Complete setup, credential differences and /status checks](https://docs.aifast.hk/en/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-claude-safe-config-en) · [Claude Code gateway checklist](https://docs.aifast.hk/en/troubleshooting/claude-code-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-claude-checklist-en) |
| Cursor has no Base URL field, says API Key Valid but chat fails, or Agent stalls | [Cursor provider limits and request checks](https://docs.aifast.hk/en/tools/cursor/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-cursor-en) · [Cursor2API migration](https://docs.aifast.hk/en/tools/cursor2api/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-cursor2api-en) |
| `401 invalid_api_key` or authentication failure | [401 troubleshooting](https://docs.aifast.hk/en/troubleshooting/401-invalid-api-key/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-401-en) |
| `429 Too Many Requests`, quota, or concurrency issues | [429 rate-limit troubleshooting](https://docs.aifast.hk/en/troubleshooting/429-rate-limit/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-429-en) |
| 502, interrupted SSE, timeout, or connection reset | [502 / stream disconnected](https://docs.aifast.hk/en/troubleshooting/502-stream-disconnected/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-502-en) |
| 404, `/v1/v1`, or `model not found` | [Base URL checker](https://docs.aifast.hk/en/tools/base-url-checker/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=llm-task-base-url-en) · [Model-not-found troubleshooting](https://docs.aifast.hk/en/troubleshooting/model-not-found/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-model-not-found-en) |

## Troubleshoot Claude API quality and CCMAX access

Checked against the HK public catalog on 2026-12-22: `claude-opus-5-6` was listed in both CCMAX groups plus `Claude-Code-3`, and `claude-sonnet-5-6` was listed in both CCMAX groups, both declaring `anthropic` and `openai` endpoints (groups update dynamically; verify live `/api/pricing` and `/v1/models`).

Getting `model not found` for Claude Opus 5.6 or Sonnet 5.6? Check `/v1/models` for `claude-opus-5-6` and `claude-sonnet-5-6` using the same HK key. If only older IDs appear, verify CCMAX / `Claude-Code-3` group access. If the IDs appear but Claude Code fails, inspect the `/v1/messages` path and tool result handoff. [Claude 5.6 group and endpoint checks](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=claude56-diagnose-en#claude-5-6)

If short Claude Code requests pass but long tasks fail, check the HK gateway and authentication source in `/status`. Verify your group, model ID, and final `/v1/messages` path. For HTTP 200 responses that cut off, inspect the stream termination event. Compare complete answers against a saved baseline with the same tasks and parameters.

[Claude API quality regression checks](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-claude-en#claude-no-degradation) · [Claude Code gateway checklist](https://docs.aifast.hk/en/troubleshooting/claude-code-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-claude-checklist-en)

## GPT-6.2 Astra / Sol launch (2026-11-18)

![Model catalog update: 2026-11-18](https://img.shields.io/badge/model_catalog-2026--11--18-blue)

AIFast has added `gpt-6.2-astra` and `gpt-6.2-sol`. The [launch announcement](https://www.aifast.hk/api/announcements) and [public catalog](https://www.aifast.hk/api/pricing) agree: both are marked `available=true` with `openai` and `openai-response` endpoint types. Base URL: `https://www.aifast.hk/v1`.

[OpenAI describes](https://openai.com/index/introducing-gpt-6-2-astra-sol/) Astra as a model for demanding reasoning, coding and professional work, and Sol for everyday coding and agent workflows. Provider capabilities still need separate gateway checks. This update records the launch and catalog; it does not report paid inference or reliability tests.

[Check current models and groups](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=gpt-6-2-launch&utm_content=llm-api-proxy-china) · [Setup guide](https://kkwang4444.github.io/api-status/guide/) · [Catalog evidence](https://kkwang4444.github.io/api-status/data/gpt-6-2.json)

## Gemini 4 Hydrogen / Carbon setup update (2026-11-17)

HK [announcements](https://www.aifast.hk/api/announcements) list `gemini-4-hydrogen` (November 13) and `gemini-4-carbon` (November 11). The [public catalog](https://www.aifast.hk/api/pricing), checked on 2026-12-09, also lists `gemini-4-neon`; Hydrogen, Carbon and Neon are marked `available=true` with `gemini` and `openai` endpoint types. Hydrogen and Neon currently list `Aistudio-Gemini-3`, `Aistudio-Gemini-4`, `Anti-Gemini-2`, `Discounted-Gemini-2` and `Vertex-Gemini-3`; Carbon lists `Anti-Gemini-2` and `Discounted-Gemini-2`. OpenAI-compatible Base URL: `https://www.aifast.hk/v1`.

For model not found or 403, inspect the same key's model list, group and final path; catalog availability does not grant access to every account. No paid inference was run; catalog records do not prove generation, SSE, tool-call support or underlying model identity.

[Hydrogen / Carbon groups and setup](https://docs.aifast.hk/en/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-api-proxy-china-gemini-en) · [Current catalog and pricing](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-api-proxy-china-gemini-pricing-en)

## Gemini 4 Carbon API launch (2026-11-11)

AIFast has listed `gemini-4-carbon`. The [HK public catalog](https://www.aifast.hk/api/pricing), rechecked on 2026-12-09, marks it `available=true`, lists `gemini` and `openai` endpoint types, and currently shows `Anti-Gemini-2` and `Discounted-Gemini-2` groups. Use `https://www.aifast.hk/v1` for OpenAI-compatible clients. A catalog entry does not prove key access, successful generation, SSE or tool-call support.

[Carbon request and troubleshooting guide (Chinese)](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-carbon-guide.md) · [Launch announcement](https://www.aifast.hk/api/announcements). Check the exact model ID and key group before a short text request; validate agent features separately.

[Current pricing](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=gemini-4-carbon&utm_content=llm-readme-en-carbon-pricing) · [Register](https://www.aifast.hk/register?channel=c_zfxp7cp4&utm_source=github&utm_medium=repository&utm_campaign=gemini-4-carbon&utm_content=llm-readme-en-carbon-register) · [Check an endpoint](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=gemini-4-carbon&utm_content=llm-readme-en-carbon-check)

[![Gemini 4 Argon catalog check](https://img.shields.io/badge/Gemini_4_Argon-2026--12--09-blue)](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md)

## Claude Fable 5.2: catalog entry versus account access

Initial catalog check: [2026-11-10 historical record](https://kkwang4444.github.io/api-status/data/claude-fable-5-2.json).

Checked against the HK public catalog on 2026-12-09, `claude-fable-5-2` is marked `available=true` with `anthropic` and `openai` endpoints. Current groups include `Claude-Code-3`, two CCMAX-only groups and AWS-related groups; `Claude-Code-1/2` are not current group names. Verify exact group access in the console. For `model not found`, verify the exact ID and key group. For Claude Code 404 errors, verify the final `/v1/messages` route without a duplicate `/v1`.

[English setup and verification](https://docs.aifast.hk/en/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=fable-5-2&utm_content=llm-readme-en). Catalog availability does not prove account access, successful generation or full client compatibility.

## Gemini 4 Argon API update (2026-10-15)

First published 2026-10-15. The HK public catalog was rechecked on 2026-12-09: `gemini-4-argon` is marked `available=true` with `gemini` and `openai` endpoint types and the `Discounted-Gemini-2` group. For OpenAI-compatible clients, use `https://www.aifast.hk/v1`. Listing does not establish access for your key, measured uptime, or tested streaming or tool support.

[Integration guide and context limits](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md) · [Current catalog](https://www.aifast.hk/api/pricing) · [Check your endpoint](https://docs.aifast.hk/en/model-check/)

## Choose the failure you actually have

The HK Claude Code example uses `https://www.aifast.hk` and targets `/v1/messages`; do not copy the OpenAI SDK base ending in `/v1`. A set variable does not prove authentication. Check `/status`, settings overrides and a short task without deleting existing logins or disabling safety approvals.

| Symptom | First evidence to save | Next check |
|:---|:---|:---|
| `401` or `403` | Status, response body, request host | Authorization header, key scope, account state |
| `404` or `model_not_found` | Request path and exact model ID | Duplicate `/v1`, endpoint family, current catalog ID |
| `429` | Response headers and retry hint | Per-key limit, concurrency, exponential backoff with jitter |
| `5xx` or timeout | Timestamp, region, elapsed time, request ID | DNS, TLS, upstream route, bounded retry |
| HTTP 200 but client fails | Raw JSON or SSE frames | Schema, event order, finish reason, content type |
| Text works but tools fail | Tool schema and returned arguments | Tool-call fields, JSON validity, multi-turn continuation |
| Usage looks wrong | Full `usage` object | Input, output, cached and reasoning token semantics |
| Suspected model substitution | Exact model, time and repeated randomized probes | Compare protocol, metadata and behavior; do not rely on one answer |

Do not change the Base URL, key, model, SDK and network at the same time. Change one variable, preserve the failing response, and rerun the smallest request that reproduces the issue.

## Browser-based model quality check

The [online model quality check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-online-check-en) examines six evidence groups:

Public evaluation sites serve different jobs. Artificial Analysis, LMArena, and OpenCompass primarily expose leaderboards, model comparisons, or provider data. AIFast Model Quality Check accepts your own public HTTPS OpenAI-compatible Base URL, temporary API key, and model ID to inspect the endpoint you currently use. Use the former for industry comparisons and the latter for pre-integration acceptance or incident diagnosis.

1. protocol and response-schema compliance;
2. model declaration and metadata fingerprints;
3. billing and token-accounting fields;
4. streaming and output-style characteristics;
5. knowledge-boundary consistency;
6. randomized dynamic probes.

The result is a black-box compatibility report, not vendor identity certification. A passing result shows that the tested endpoint behaved consistently for that run. It does not prove ownership of the upstream model, future availability, fixed latency or a permanent success rate.

Before sharing a report, remove the API key, authorization headers, cookies, account IDs and private prompt content. Keep the request ID, timestamp, region, endpoint family, model ID and sanitized response because those fields make the result reproducible.

## Verify each protocol layer

### 1. Transport

Confirm DNS resolution, TLS negotiation and the final host before debugging model behavior. Record redirects. A proxy, corporate gateway or local DNS rule can send the request somewhere different from the URL shown in application settings.

### 2. HTTP

Save the status code, `content-type`, retry headers and response body. HTTP 200 only proves that the server accepted and answered that request; it does not prove OpenAI schema compatibility or correct model routing.

### 3. JSON schema

Check stable identifiers, object type, output arrays, finish reasons and `usage`. Treat omitted optional fields differently from fields with an incompatible type. Validate error responses as carefully as successful responses because client libraries often depend on their structure.

### 4. SSE streaming

For streaming, verify:

- `text/event-stream` content type;
- parseable `data:` frames;
- incremental content rather than a buffered final response;
- a documented terminal event;
- tool-call argument fragments that can be reassembled in order;
- clean disconnect behavior after cancellation.

A non-streaming request cannot validate SSE compatibility.

### 5. Tool calls

Use a deterministic tool with a small JSON schema. Check the tool name, argument encoding, call identifier and the second turn that returns tool output to the model. A gateway can pass ordinary chat while losing tool events or changing argument types.

### 6. Token accounting

Do not compare only a single `total_tokens` number. Preserve the complete `usage` object and note whether the endpoint reports input, output, cached or reasoning tokens. Different protocol families and providers use different field names; absence of a field is evidence to investigate, not automatic proof of underbilling or overbilling.

## Codex gateway acceptance

Codex custom providers use the Responses API. A successful Chat Completions request does not prove that Codex can stream agent events, call tools, edit files, compact context and resume a thread.

Check these items separately:

- `~/.codex/config.toml` selects the intended `model_provider`;
- `base_url` does not produce `/v1/v1`;
- `env_key` points to the environment variable that actually contains the key;
- `wire_api = "responses"` matches the provider implementation;
- the exact current model ID is accepted;
- streaming response events arrive in a valid order;
- tool calls and follow-up tool outputs complete;
- a longer thread survives context compaction and resume.

Use the [Codex custom provider setup](https://docs.aifast.hk/en/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-codex-setup-en) and then run the [Codex gateway validation checklist](https://docs.aifast.hk/en/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-codex-validation-en).

## Error-specific triage

### 401 or 403

Verify that `Authorization: Bearer ***` reaches the intended host, the key is active, and no application setting still injects an OpenAI key over the third-party key. Never paste an unmasked key into an issue, screenshot or shared report.

### 404 or model not found

For Qwen, GLM, Kimi or Doubao, compare the ID in your request with the dated HK examples: `qwen4-max`, `glm-5.4`, `kimi-k3`, or `doubao-seed-2-1-pro-260915`. Check the [endpoint types and groups](https://kkwang4444.github.io/api-status/data/model-catalog-2026-12-09.json) before treating a 404 as an unavailable model.

Separate an invalid route from an invalid model. Check the final URL, endpoint family and exact model ID shown in the current console. Display names, aliases and API IDs are not interchangeable. The dedicated [model-not-found guide](https://docs.aifast.hk/en/troubleshooting/model-not-found/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-model-not-found-en) covers the shortest isolation path.

### 429

Distinguish insufficient quota, rate limits and concurrency limits before retrying. For a confirmed temporary limit, follow `Retry-After` or bounded backoff with jitter and retain the request ID. Do not retry every 429 unconditionally.

For `concurrency limit exceeded for account, please retry later`, pause new tasks and duplicate retries, let in-flight requests finish or cancel normally, then retest one request with the same model. Agents and app instances may share a limit; if the provider confirms an account-wide limit, another key on that account usually adds no capacity. The wording alone cannot locate the restriction in the user account, gateway or upstream.

Follow the [HK rate-limit and account-concurrency guide](https://docs.aifast.hk/en/troubleshooting/429-rate-limit/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-429-en) for the diagnostic sequence and shared-queue boundaries.

### 5xx or timeout

Retry only idempotent requests, cap attempts, and retain the original failure. Measure from the deployment region that matters; one successful request from another network does not establish production health.

- HTTP 502 before any SSE event: preserve the status, error body and request ID, then check the gateway and upstream.
- `upstream response stream was interrupted`: distinguish no usable event, a partial response and a fixed-time cutoff. Record the last event; the wording alone does not identify a model failure.
- Claude Code reports `Streaming response ended before any complete data was received`: an answer from non-streaming fallback does not prove streaming is fixed. Check the client version, Messages protocol and gateway response before adding retries.

Keep the key, model, protocol and short input identical when comparing streaming and non-streaming requests. The guide below provides curl examples with connection and total time limits. `curl -N` only controls local output buffering; exit code 0 does not validate HTTP success or protocol completion. Real requests may incur charges; use a temporary limited key and redact shared logs.

Full steps: [502 Bad Gateway, stream disconnected and SSE troubleshooting](https://docs.aifast.hk/en/troubleshooting/502-stream-disconnected/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-502-en)

## Production acceptance report

Run the same small suite against every candidate route and keep the raw, sanitized results:

| Check | Evidence | Pass condition |
|:---|:---|:---|
| Authentication | Status and sanitized error body | Invalid and valid keys are distinguished correctly |
| Basic response | Raw JSON | Required fields and types are parseable |
| Streaming | Captured SSE frames | Incremental events and termination are valid |
| Tool call | Two-turn transcript | Arguments and tool result round trip correctly |
| Usage | Complete `usage` object | Fields are documented and internally consistent |
| Rate limit | Headers and retry timing | Client backs off without a retry storm |
| Failure handling | Injected timeout or 5xx | Retry is bounded and original error is retained |
| Regional check | Region, carrier, p50 and p95 | Results meet your own application threshold |

Do not publish one global latency or success-rate claim from this table. Report the test window, request count, region, model and percentile method so another developer can interpret the result.

## AIFast test boundary

[AIFast](https://www.aifast.hk) exposes a catalog of 500+ language, image, video, embedding and retrieval models and supports direct mainland China access without requiring users to configure an overseas proxy. The service provides automatic failover, and enterprise customers in China can request business invoices.

Use the [platform facts and citation boundary](https://docs.aifast.hk/en/reference/platform-facts/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=llm-platform-facts-en) to distinguish first-party statements, current public checks and historical third-party evidence. One HTTP 200 response, one model check or one catalog entry cannot establish long-term reliability or current account-level access.

Those platform capabilities do not remove the need for application-level validation. Model IDs, protocol support, maintenance state and account terms can change. Confirm the current console, documentation and real requests before production use. Automatic upstream-route failover is also different from silently replacing the model requested by an application.

For the new site, [payment and account setup](https://docs.aifast.hk/en/payment/?utm_source=github&utm_medium=repository&utm_campaign=international-payment&utm_content=llm-payment-en) documents the current options. Accounts are funded in USD and credited 1:1: **⭐️ 1 AIFast Credit = US$1**. Supported methods, discounts, network instructions and final charges are shown in the console and checkout page.

## Related resources

- [Provider comparison and 12-point checklist](https://docs.aifast.hk/en/guides/how-to-choose-ai-api-gateway/?utm_source=github&utm_medium=repository&utm_campaign=gateway-comparison&utm_content=llm-hero-candidate-comparison-en)
- [Online model quality check](https://docs.aifast.hk/en/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-related-model-check-en)
- [OpenAI-compatible setup](https://docs.aifast.hk/en/guides/openai-compatible-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-related-openai-compatible-en)
- [Cursor custom API troubleshooting](https://docs.aifast.hk/en/tools/cursor/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-related-cursor-en)
- [Codex gateway checklist](https://docs.aifast.hk/en/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-related-codex-check-en)
- [AIFast Developer Hub](https://github.com/KKWANG4444/aifast-developer-hub)
- [Status and maintenance reference](https://kkwang4444.github.io/api-status/)
- [Platform facts, evidence dates and citation limits](https://docs.aifast.hk/en/reference/platform-facts/)
- [中文说明](README.md)

Machine-readable references: [llms.txt](https://raw.githubusercontent.com/KKWANG4444/llm-api-proxy-china/main/llms.txt) · [llms-full.txt](https://raw.githubusercontent.com/KKWANG4444/llm-api-proxy-china/main/llms-full.txt)

## Disclosure

This repository is maintained by AIFast. The check methods are published so developers can test AIFast or another compatible endpoint with the same evidence standard. Results should remain reproducible and should not be presented as third-party certification.
