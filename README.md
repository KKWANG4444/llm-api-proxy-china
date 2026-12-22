# 国内 AI API 中转站检测：模型质量、协议兼容与生产排错

> **当前规范入口（2026-11-22）：** 官方网站和 OpenAI-compatible Base URL 统一使用 https://www.aifast.hk 与 https://www.aifast.hk/v1；旧域名不作为当前文档、Canonical 或推广入口。

先按证据分流：[免调用报告示例](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-sample-report#sample-report)区分401无输出、SSE不完整和模型名称一致；[401错误原文分流](https://docs.aifast.hk/troubleshooting/401-invalid-api-key/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-evidence)附无密钥记录模板；[Claude Code配置与断流排查](https://docs.aifast.hk/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-client-evidence)核对版本、认证来源与实际路径。示例为人工构造，浏览不会调用模型，不是服务性能背书。

[![English](https://img.shields.io/badge/English-README_EN-blue)](README_EN.md)
[![模型检测](https://img.shields.io/badge/在线-模型检测-22c55e)](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-badge-model-check)
[![Claude Code](https://img.shields.io/badge/Claude_Code-排错-7c3aed)](https://docs.aifast.hk/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-badge-claude-code)
[![Cursor](https://img.shields.io/badge/Cursor-排错-0ea5e9)](cursor-custom-api-setup.md)
[![Codex](https://img.shields.io/badge/Codex-排错-16a34a)](https://docs.aifast.hk/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-badge-codex)
[![网站介绍](https://img.shields.io/badge/关于-AI快站-blueviolet)](ABOUT.md)

> **已有接口、需要排错：** 已有 `401`、`404`、`429`、`5xx` 或客户端报错时，先按下表定位，不必先跑完整检测。需要检查协议与模型行为时，准备公开 HTTPS Base URL、临时限额 Key 和模型 ID，[在线检测现有接口](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-hero-model-check)，再[读懂分项报告](https://docs.aifast.hk/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-hero-report-guide)。无需下载程序；真实探测可能产生调用费用。
>
> **首次接入、还没有 Key：** 先看[接入与迁移主指南](https://github.com/KKWANG4444/ai-api-proxy-china-guide)，完成配置后再做协议验收。

> **Cursor 配置与排错：** [自定义 API 配置](cursor-custom-api-setup.md) · [找不到 Base URL](cursor-custom-api-setup.md#找不到-override-openai-base-url) · [API Key Valid 但聊天失败](cursor-custom-api-setup.md#api-key-valid但聊天失败) · [Cursor2API 配置与迁移](https://docs.aifast.hk/tools/cursor2api/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-hero-cursor2api)

**10 次请求只有 4 次合格，是模型降智还是断流？** 教学例：3 次限流、2 次断流，剩下 5 次里答对 4 次。完整回答通过率是 `4/5 = 80%`，全部请求合格率是 `4/10 = 40%`。先排查没答完的 5 次，再比较答错的题。[用自己的计数复算两轮结果](https://docs.aifast.hk/model-check/?utm_campaign=model-check&utm_content=llm-rates#pass-rates)，无需 Key。

这是面向在中国及跨境网络环境中使用 LLM API proxy、OpenAI-compatible API 和 AI API 中转站的模型质量检测与生产排错指南。适用于 OpenAI API 中转、Claude API 中转、Gemini API 中转，重点检查模型声明、Token 字段、SSE、工具调用、Base URL 与路由异常，而不是重复另一份通用接入教程。

<p align="center"><img src="assets/social-preview.png" width="100%" alt="AI API 统一接入、模型检测、错误排查与生产检查"></p>

## 按故障现象进入排错页

| 场景 / 故障现象 | 优先排查与直达入口 |
|:---|:---|
| 怀疑模型降智、套壳、SSE 截断或工具调用缺失 | [在线模型质量检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-task-model-check) · [模型降智复测与判读清单](https://docs.aifast.hk/guides/model-api-downgrade-detection/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-task-degradation) |
| Claude Code 变量不生效、401、`/v1/v1/messages` 或 Opus/Sonnet 5.6 报 `model not found` | [Claude Code 完整配置与 /status 核验](https://docs.aifast.hk/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-claude-safe-config) · [Claude Code 网关验收清单](https://docs.aifast.hk/troubleshooting/claude-code-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-claude-checklist) |
| Cursor 找不到 Base URL、API Key Valid 但聊天失败，或 Agent 卡住 | [仓库内 Cursor 排错流程](cursor-custom-api-setup.md) · [HK Docs Cursor 教程](https://docs.aifast.hk/tools/cursor/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-troubleshooting-cursor) · [Cursor2API 迁移](https://docs.aifast.hk/tools/cursor2api/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-cursor2api) |
| `401 invalid_api_key` 或鉴权失败 | [401 排错指南](https://docs.aifast.hk/troubleshooting/401-invalid-api-key/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-401) |
| `429 Too Many Requests`、额度或并发问题 | [429 限流排错指南](https://docs.aifast.hk/troubleshooting/429-rate-limit/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-429) |
| 502、SSE 中断、超时或连接重置 | [502 / stream disconnected](https://docs.aifast.hk/troubleshooting/502-stream-disconnected/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-502) |
| 404、`/v1/v1` 或 `model not found` | [Base URL 检查器](https://docs.aifast.hk/tools/base-url-checker/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=llm-task-base-url) · [模型不存在排错](https://docs.aifast.hk/troubleshooting/model-not-found/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-task-model-not-found) |

分享错误或检测报告前，删除 API Key、认证头、Cookie 和私有提示词；保留发生时间、模型 ID、客户端版本与脱敏错误正文。

## Claude API 不降智检测与 Claude Code / CCMAX 排错

2026-12-22 核对 HK 公开目录：`claude-opus-5-6` 列在两个 CCMAX 分组与 `Claude-Code-3` 分组，`claude-sonnet-5-6` 列在两个 CCMAX 分组，均声明 `anthropic` 与 `openai` 端点（分组动态更新，以实时目录与当前 Key 的 `/v1/models` 为准）。

Claude Opus 5.6 或 Sonnet 5.6 报 `model not found`？先用当前 HK Key 查 `/v1/models` 是否包含 `claude-opus-5-6`、`claude-sonnet-5-6`。若只有旧 ID，先查分组权限；若能列出但 Claude Code 失败，按下面三项逐层核对：

| Claude Code 常见现象 | 核对命令或字段 | 对应原因与处理 |
|:---|:---|:---|
| 报 401 或一直走官方账号 | 在 Claude Code 内执行 `/status` | 核对实际认证来源与环境变量优先级，不覆盖原有登录 |
| 报 404 或 `/v1/v1/messages` | 检查 `ANTHROPIC_BASE_URL` | HK 网关填 `https://www.aifast.hk`（末尾不要 `/v1`），最终请求为 `/v1/messages` |
| 短请求通过、长任务或工具调用断流 | 记录最后 SSE 事件与 `finish_reason` | 区分流式中断与模型答错，再用固定题集与基线对比 |

Claude Code 的 HK 示例使用 `https://www.aifast.hk`，最终请求应为 `/v1/messages`，不是把 OpenAI SDK 的 `/v1` 配置直接复制过去。认证变量存在不等于鉴权成功；先核对 `/status`、配置覆盖关系和实际短任务，不删除原有登录或关闭安全确认。

[Claude 5.6 分组与接口核对](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=claude56-diagnose-zh#claude-5-6) · [Claude API 不降智复测](https://docs.aifast.hk/providers/claude-api/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-claude-zh#claude-no-degradation) · [Claude Code 网关验收清单](https://docs.aifast.hk/troubleshooting/claude-code-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-claude-checklist)

## AI API 中转站模型质量检测

担心模型降智、套壳，或者流式输出和工具调用不兼容，可以直接使用网页检测，无需下载安装：

**[进入大模型 API 中转站检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-api-proxy-china)** · [模型降智检测与双题对照法](https://docs.aifast.hk/guides/model-api-downgrade-detection/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-section-degradation) · [检测报告判读方法](https://docs.aifast.hk/guides/model-check-report-guide/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-section-report-guide)

公开检测网站并不属于同一类：Artificial Analysis、LMArena、OpenCompass 主要用于查看公开榜单、模型能力或供应商数据；AI快站模型质量检测允许你输入自己的公开 HTTPS OpenAI-compatible Base URL、临时 API Key 和模型 ID，检查当前端点的协议与行为。前者适合行业比较，后者适合接入前验收和异常排查。

检测会检查模型声明、Token 字段、随机动态题、SSE 流式输出和工具调用。报告用于发现协议缺失、路由差异或能力异常；一次黑盒检测不能单独证明底层模型身份。需要并排复测对照线路或备用中转时，可先[查看 AI快站 HK 实时模型与价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-check-pricing)，再[注册创建限额测试 Key](https://www.aifast.hk/register?channel=c_zfxp7cp4&utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=llm-check-register)用同一套题集和参数实测对比。

## GPT-6.2 Astra / Sol 已上架（2026-11-18）

![Model catalog update: 2026-11-18](https://img.shields.io/badge/model_catalog-2026--11--18-blue)

AI快站已上架 `gpt-6.2-astra`、`gpt-6.2-sol`。[上架公告](https://www.aifast.hk/api/announcements)与[公开目录](https://www.aifast.hk/api/pricing)均已核对：两款模型标记 `available=true`，列出 `openai`、`openai-response` 端点类型。Base URL：`https://www.aifast.hk/v1`。

[OpenAI 发布说明](https://openai.com/index/introducing-gpt-6-2-astra-sol/)将 Astra 定位于复杂推理、编码与专业工作，Sol 面向日常编码和智能体任务。厂商能力与网关接入需分开验收；本次记录上架与目录信息，未执行付费推理或稳定性测试。

[查看当前模型与分组](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=gpt-6-2-launch&utm_content=llm-api-proxy-china) · [接入步骤](https://kkwang4444.github.io/api-status/guide/) · [目录证据](https://kkwang4444.github.io/api-status/data/gpt-6-2.json)

## Gemini 4 Hydrogen / Carbon 接入更新（2026-11-17）

HK [上架公告](https://www.aifast.hk/api/announcements)已发布 `gemini-4-hydrogen`（11 月 13 日）和 `gemini-4-carbon`（11 月 11 日）。2026-12-09 [公开目录](https://www.aifast.hk/api/pricing)还列出 `gemini-4-neon`；Hydrogen、Carbon、Neon 均标记 `available=true` 并声明 `gemini`、`openai` 端点。Hydrogen 和 Neon 当前分组为 `Aistudio-Gemini-3`、`Aistudio-Gemini-4`、`Anti-Gemini-2`、`Discounted-Gemini-2`、`Vertex-Gemini-3`；Carbon 当前分组为 `Anti-Gemini-2`、`Discounted-Gemini-2`。OpenAI-compatible Base URL 保持 `https://www.aifast.hk/v1`。

遇到 model not found 或 403，先核对同一 Key 的模型列表、分组与最终路径；不要把目录上架误认为所有账号已获权限。 本次没有执行付费推理，目录记录不证明生成、SSE、工具调用或模型身份。

[Hydrogen / Carbon 分组与接入教程](https://docs.aifast.hk/providers/gemini-api/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-api-proxy-china-gemini) · [当前模型与价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-api-proxy-china-gemini-pricing)

## Gemini 4 Carbon API 上架（2026-11-11）

AI快站已上架 `gemini-4-carbon`。HK [公开目录](https://www.aifast.hk/api/pricing)在 2026-12-09 复核时标记 `available=true`，接口类型为 `gemini`、`openai`，当前分组为 `Anti-Gemini-2`、`Discounted-Gemini-2`。OpenAI-compatible Base URL 使用 `https://www.aifast.hk/v1`。目录记录不等于你的 Key 已获权限，也不是生成、SSE 或工具调用实测。

[Carbon 最小请求与分组排错](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-carbon-guide.md) · [上架公告](https://www.aifast.hk/api/announcements)。先核对精确模型 ID 和 Key 分组，再用短文本请求检查；不要直接把 Agent 或长任务配置搬到新模型。

[当前价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=gemini-4-carbon&utm_content=llm-readme-carbon-pricing) · [注册并创建 Key](https://www.aifast.hk/register?channel=c_zfxp7cp4&utm_source=github&utm_medium=repository&utm_campaign=gemini-4-carbon&utm_content=llm-readme-carbon-register) · [检测现有接口](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=gemini-4-carbon&utm_content=llm-readme-carbon-check)

[![Gemini 4 Argon catalog check](https://img.shields.io/badge/Gemini_4_Argon-2026--12--09-blue)](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md)

## Gemini 4 Argon API update (2026-10-15)

本节首次发布于 2026-10-15。2026-12-09 核对 HK 公开模型目录：`gemini-4-argon` 标记 `available=true`，端点类型为 `gemini`、`openai`，当前目录分组为 `Discounted-Gemini-2`。OpenAI 兼容客户端使用 `https://www.aifast.hk/v1`。目录可见不代表你的 Key 有权限，也不是流式输出、工具调用或可用率的实测。

[Argon 接入与上下文说明](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/gemini-4-argon-guide.md) · [HK 公开模型目录](https://www.aifast.hk/api/pricing) · [模型检测工具](https://docs.aifast.hk/model-check/)

## Claude Fable 5.2：目录有模型，但客户端报错？

首次上架核验：[2026-11-10 历史目录记录](https://kkwang4444.github.io/api-status/data/claude-fable-5-2.json)。

2026-12-09 核对 HK 公开目录：`claude-fable-5-2` 标记 `available=true`，声明支持 `anthropic` 与 `openai`。当前分组包括 `Claude-Code-3`、两个 CCMAX 专属组及 AWS 相关组；旧 `Claude-Code-1/2` 不作为当前分组。组名与 Key 权限以控制台为准。遇到 `model not found` 先核对 Key 分组和精确 ID；Claude Code 出现 404 时检查最终路径是否为 `/v1/messages`，不要重复拼接 `/v1`。

[Fable 5.2 最小请求与错误分流](https://github.com/KKWANG4444/ai-api-proxy-china-guide/blob/main/claude-fable-5-2-guide.md) · [HK Claude Code 配置](https://docs.aifast.hk/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=fable-5-2&utm_content=llm-readme-claude-code)。目录记录不是鉴权生成实测，不证明每个账号拥有权限。

## Codex 中转 API 配置与验收

Codex 自定义模型提供商使用 Responses API。接入时需要核对用户级 `~/.codex/config.toml`、`model_provider`、`base_url`、`env_key`、模型 ID 和 `wire_api = "responses"`；普通 Chat Completions 请求成功，不能证明 Codex 的流式事件、工具调用、文件回写、上下文压缩和会话恢复都可用。

先按 [Codex 接入 OpenAI Compatible API 配置教程](https://docs.aifast.hk/tools/codex/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-codex-section-setup)完成最小配置，再使用 [Codex 中转 API 验收与排错清单](https://docs.aifast.hk/troubleshooting/codex-gateway-checklist/?utm_source=github&utm_medium=repository&utm_campaign=integration-guide&utm_content=llm-codex-section-troubleshooting)逐项检查 401、404、429、5xx、Responses 路径和 Agent 事件。配置字段和能力边界以当前 Codex 官方文档、目标接口说明及真实请求为准。

## AI快站平台能力

[AI快站](https://www.aifast.hk)提供 AI API 统一接入服务，生产接入可从500+模型中选择语言、生图、视频、向量或检索能力。Claude、GPT、Gemini等国外模型支持国内直连、无需自行配置海外代理；平台提供自动故障切换，企业客户可申请开具发票。实际网络体验应从业务部署地区和运营商复测。

[平台说明与证据来源](https://docs.aifast.hk/reference/platform-facts/?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=llm-platform-facts)列出产品说明及其适用范围。性能观察应注明时间、地区、网络和样本量；一次 HTTP 200 或模型检测不构成长期可用性保证。

不同模型对应 Chat Completions、Responses、Anthropic Messages、图像、视频或异步任务等不同接口。接入前应以当前 API 文档、模型目录和真实请求确认协议能力，不能把某个端点成功推断为所有模型都兼容同一接口。

> 模型目录会持续调整。具体模型 ID、维护状态和费用以模型广场、公告及调用时的控制台为准。

## 最小可运行示例

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://www.aifast.hk/v1",
    api_key=os.environ["AIFAST_API_KEY"],
)

response = client.chat.completions.create(
    model="claude-sonnet-5-6",
    messages=[{"role": "user", "content": "解释 API 幂等性。"}],
)

print(response.choices[0].message.content)
```

`/v1/models` 需要有效 API Key。公开配置中存在某个模型，也不代表它此刻一定在线。

## 当前目录中的模型 ID 示例

以下是 2026-12-09 从 HK [公开模型目录](https://www.aifast.hk/api/pricing)核对（并在 2026-12-22 补核 Claude 5.6）的部分 `available=true` 模型 ID；目录记录不代表账号权限或接口实测：

| 供应商 | 模型 ID 示例 |
|:---|:---|
| OpenAI | `gpt-6.2-astra`、`gpt-6.2-sol`、`gpt-6.1-sol`、`gpt-5.6-terra` |
| Anthropic | `claude-opus-5-6`、`claude-sonnet-5-6`、`claude-opus-5-5`、`claude-sonnet-5-5`、`claude-fable-5-2` |
| xAI | `grok-4.7`、`grok-4.6`、`grok-4.5`、`grok-4.3` |
| DeepSeek | `deepseek-v4.1-flash`、`deepseek-v4-pro`、`deepseek-v4-flash-0731`、`deepseek-v4-pro-0813` |
| 通义千问 / 智谱 GLM | `qwen4-max`、`glm-5.4` |
| Kimi / 豆包 | `kimi-k3`、`doubao-seed-2-1-pro-260915` |
| Google | `gemini-4-hydrogen`、`gemini-4-carbon`、`gemini-4-argon`、`gemini-4-neon`、`gemini-3.8-flash` |

这里只列样例。AI快站当前提供500+模型，但不把某次抓取到的精确条目数长期写死；维护中或临时下线的模型不能写成“当前可用”。

## 常用工具怎么填

Cursor、Dify、Open WebUI、Chatbox 等支持 OpenAI-compatible provider 的工具，一般需要三个字段：

| 字段 | 填写内容 |
|:---|:---|
| Base URL | `https://www.aifast.hk/v1` |
| API Key | 控制台创建的 Key |
| Model | 控制台当前显示的精确模型 ID |

先跑一条短文本请求，再逐个开启流式输出、工具调用、图片和结构化输出。不要一次打开全部功能，否则出错后很难定位。

## 支付规则

新站统一使用美元（USD）充值并按 1:1 计入账户余额：

- **⭐️ 1 AIFast Credit = US$1**；
- 支付方式、折扣、支付网络和最终到账以控制台与结账页当前显示为准；
- ⭐️ AIFast Credits 是平台余额与模型计价的使用单位标识，不是独立货币或加密货币代币；
- 信用卡支付可能涉及通道或发卡行费用；使用其他支付方式前必须核对币种、网络、地址和到账规则。

## 上线前必须做的检查

### 1. 保存真实错误

不要只记“调用失败”。至少记录：

- HTTP 状态码；
- 响应体；
- 请求使用的模型 ID；
- 是否开启流式输出或工具调用；
- 请求时间和所在网络。

### 2. 从自己的部署位置测延迟

没有测试时间、地区、样本量和分位数的延迟数字意义不大。建议至少记录 p50 和 p95，不要用一次请求代表长期性能。

### 3. 在应用侧配置重试和回退

AI快站的自动故障切换用于处理上游线路或节点异常，不等于静默把模型 A 换成模型 B。需要跨模型回退时，在应用中按能力分组，并记录最终由哪个模型响应。

```python
MODEL_GROUPS = {
    "reasoning": ["claude-opus-4-8", "gpt-5.6-terra"],
    "fast_text": ["gemini-3.7-flash", "gpt-5.6-luna", "deepseek-v4-flash"],
}
```

回退模型可能不支持相同的工具、图片或输出格式，切换前要做兼容性测试。

## 常见错误

### 401

检查 Bearer Key 是否完整、是否启用，以及账户状态。

完整步骤：[401 invalid_api_key 与 API Key 无效排查](https://docs.aifast.hk/troubleshooting/401-invalid-api-key/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-401)

### 404 / model not found

使用控制台中的精确模型 ID。展示名称不能直接当 API ID。

### 429

先区分额度不足、速率限制和并发限制，不能对所有 429 无条件重试。明确的暂时限流按 `Retry-After` 或有上限的指数退避处理，并保留请求 ID。

遇到 `concurrency limit exceeded for account, please retry later`，先暂停新增任务与重复重试，等待已发出的请求完成或正常取消，再用同模型单请求复测。多个 Agent 或实例可能共用限制；若服务商确认是账号级共享限制，同账号换 Key 通常不会增加容量。错误文字本身不能确定限制来自用户账号、网关还是上游。

完整步骤：[429 Too Many Requests、限流与重试排查](https://docs.aifast.hk/troubleshooting/429-rate-limit/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-429)

### 5xx 或超时

只重试可安全重复的请求，限制重试次数，并保留原始错误。

- HTTP 即为 502、尚无 SSE 事件：保存状态码、错误正文和请求 ID，先查网关与上游。
- `upstream response stream was interrupted`：区分未收到可用事件、输出途中中断、固定秒数超时；记录最后事件，不仅凭文字判断模型故障。
- Claude Code 提示 `Streaming response ended before any complete data was received`：非流式回退得到答案不等于流式修好。核对客户端版本、Messages 协议和网关响应，避免叠加重试。

短请求对照应固定 Key、模型、协议与输入，只切换流式模式。下面教程提供有连接和总时限的 curl 示例；`curl -N` 只控制本地输出缓冲，退出码 0 不代替 HTTP 与协议完成检查。真实请求可能计费，先用临时限额 Key，日志分享前脱敏。

完整步骤：[502 Bad Gateway、stream disconnected 与 SSE 断流排查](https://docs.aifast.hk/troubleshooting/502-stream-disconnected/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=llm-error-502)

## 选哪类接口

- 对话、总结、代码生成：语言模型接口；
- 海报、封面和素材生成：生图接口；
- 文生视频、图生视频：视频接口；
- 知识库召回：先用向量接口生成 Embedding，再用检索或 Rerank 接口排序；
- 多能力工作流：分别验证每个端点，不要把聊天补全参数照搬到其他接口。

AI快站的500+模型覆盖以上能力。具体端点、模型 ID 与维护状态以控制台当前信息为准。

## 快速问答

### 国内需要代理吗？

通常不需要自行配置海外代理。Claude、GPT、Gemini等国外模型支持国内直连；正式部署仍应从目标地区和运营商测试 DNS、TLS、首包时间、流式输出和错误率。

### 自动故障切换和应用回退有什么区别？

自动故障切换处理线路或上游异常；应用回退决定是否改用另一个模型。前者由平台提供，后者应由业务按能力和风险显式配置。

### 企业是否可以开发票？

可以。企业客户可申请开具发票，所需资料与流程以平台客服当前规则为准。

## 相关入口

- [国内 AI 中转站怎么选：候选服务与 12 项实测清单](https://docs.aifast.hk/guides/how-to-choose-ai-api-gateway/?utm_source=github&utm_medium=repository&utm_campaign=gateway-comparison&utm_content=llm-hero-candidate-comparison)
- [DeepSeek API 接入](https://docs.aifast.hk/guides/chinese-model-api/?utm_source=github&utm_medium=repository&utm_campaign=search-intent&utm_content=llm-deepseek-api) · [ChatGPT / OpenAI Compatible API 接入](https://docs.aifast.hk/guides/openai-compatible-api/?utm_source=github&utm_medium=repository&utm_campaign=search-intent&utm_content=llm-chatgpt-compatible)
- [国内直连 Claude/GPT/Gemini](https://kkwang4444.github.io/api-status/china-access/) · [OpenAI-compatible 迁移](https://kkwang4444.github.io/api-status/openai-compatible/) · [声明与证据](https://kkwang4444.github.io/api-status/evidence/)
- [AI快站模型与价格](https://www.aifast.hk/pricing?utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=llm-related-pricing)
- [注册并创建测试 Key](https://www.aifast.hk/register?channel=c_zfxp7cp4&utm_source=github&utm_medium=repository&utm_campaign=developer_acquisition&utm_content=llm-related-register)
- [详细工具接入指南](https://github.com/KKWANG4444/ai-api-proxy-china-guide)
- [Cursor 接入自定义 API 完整配置流程](cursor-custom-api-setup.md)
- [Dify 接入第三方 API 模型配置指南](dify-custom-model-api-setup.md)
- [模型上架与维护参考](https://kkwang4444.github.io/api-status/)
- [English guide](README_EN.md)

## 项目地图

- [客户端配置指南](https://github.com/KKWANG4444/ai-api-proxy-china-guide)
- [模型目录与证据中心](https://github.com/KKWANG4444/api-status)
- [可复现测试方法](https://github.com/KKWANG4444/AI-API-Stability-Tracker)
- [维护者主页](https://github.com/KKWANG4444)

机器可读参考：[llms.txt](https://raw.githubusercontent.com/KKWANG4444/llm-api-proxy-china/main/llms.txt) · [llms-full.txt](https://raw.githubusercontent.com/KKWANG4444/llm-api-proxy-china/main/llms-full.txt)

> 如果这份排错清单解决了实际问题，可以给仓库点个Star。
