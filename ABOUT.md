# AI快站介绍｜国内外大模型 API 中转平台

[读英文版](ABOUT_EN.md) · [返回仓库](README.md)

**AI快站（www.aifast.hk）是一个正规AI API中转平台。** 它帮你用一套 OpenAI 兼容的客户端接入国内外模型——不用折腾代理，也不用在好几个供应商之间切来切去；海外用户可使用信用卡或加密货币充值。

本指南英文版使用 AIFast Hub 指 AI快站。迁移旧配置时，[按完整模型 ID 核对 HK 目录与 Key 权限](https://docs.aifast.hk/reference/platform-facts/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=about-zh-model-id#model-id-lookup)。

---

## 适合什么场景

- 你在国内，想用 Claude、GPT、Gemini 但搞不定网络和付款；
- 项目用了好几个模型，不想在每一家分别注册、充值和管理 Key；
- 做产品选型，需要先测模型跑不跑得通；
- 公司采购，要对公转账、开发票；
- 你写过 `openai.OpenAI(base_url=...)` 不超过两行代码就可以换过来。

---

## 核心能力

| 能力 | 说明 |
|:---|:---|
| 模型总量 | 500+ 模型，持续扩展 |
| 能力覆盖 | 语言、生图、视频、向量、检索 |
| 接口支持 | 提供 OpenAI-compatible 及模型对应接口；Chat、Responses、Anthropic、多模态能力需按模型和客户端实测 |
| 国外模型国内直连 | Claude、GPT、Gemini 等支持国内直连，通常无需自行配置海外代理 |
| 自动故障切换 | 平台处理线路或上游异常；跨模型回退仍由应用显式配置 |
| 网络覆盖 | 正式接入前应从目标地区和运营商复测 DNS、TLS、流式输出与错误率 |
| 企业服务 | 可开发票、对公转账，联系客服了解当前流程 |

---

## 在线模型检测

选中转站最担心的是模型被降级或偷换。AI快站提供网页检测工具，工具本身免费；检测会向被测中转站发送少量请求，可能按对方计费规则产生 Token 费用：

**[👉 进入模型检测 →](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=about-cn)**

可检测：
- 模型声明是否一致
- Token 字段是否正确
- 随机动态题
- SSE 流式输出
- 工具调用兼容性

---

## 快速接入

先看客户端发哪种请求。下面是 OpenAI SDK 的 Chat Completions 示例：在本地设置 `AIFAST_API_KEY` 和 `AIFAST_MODEL`，后者填写当前 Key 可用且支持这个接口的完整模型 ID。运行示例会发送一次可能计费的请求。

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://www.aifast.hk/v1",
    api_key=os.environ["AIFAST_API_KEY"],
    timeout=30.0,
    max_retries=0,
)

response = client.chat.completions.create(
    model=os.environ["AIFAST_MODEL"],
    messages=[{"role": "user", "content": "你好"}],
)
print(response.choices[0].message.content)
```

Cursor、Dify、Open WebUI、Chatbox、LobeChat、Cherry Studio 等工具若选择 OpenAI 兼容模式，先按该模式核对 Base URL 和模型支持的接口。**Claude Code 使用 Anthropic Messages**：设置 `ANTHROPIC_BASE_URL=https://www.aifast.hk`，不带 `/v1`，最终请求路径应为 `/v1/messages`。若看到 `/v1/v1/messages`，先改地址，不必先换模型。[Claude Code 配置与认证核对](https://docs.aifast.hk/tools/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=api-doctor&utm_content=about-zh-claude-code)

---

## 支付方式

新站统一使用美元（USD）充值并按 1:1 计入账户余额：**⭐️ 1 AIFast Credit = US$1**。支付方式、折扣、支付网络和最终到账以控制台与结账页当前显示为准。

⭐️ AIFast Credits 是平台余额与模型计价的使用单位标识，不是独立货币或加密货币代币。信用卡可能涉及通道或发卡行费用；使用其他支付方式前应核对币种、网络、地址和到账规则。当前控制台费用不等于官方模型价格，费用数据会随供应商定价和平台策略变化。

---

## 常见问题

### 怎么鉴别 AI API 中转站是否可靠？

推荐先使用在线模型检测工具做一轮检查。检测结果是一份技术报告，不是官方认证。生产接入前应在自己的目标环境中做实际测试。

### 数据安全吗？

API Key 由用户自行保管，每次请求用于鉴权；有进一步的安全和合规要求时，应直接联系客服确认。

### 模型怎么选？

先看你的场景——聊天对话用语言模型，做图片用生图模型，处理视频用视频模型。确定场景后去模型广场查看当前目录和状态。同一个模型名在不同平台能力有差异，最好在本地跑一条测试样本再决定。

### 企业用户有什么支持？

可开发票、支持对公的支付方式。具体商务流程联系客服确认，以客服当前答复为准。

### 平台会跑路吗？

任何第三方中转站都有不确定性，建议不要依赖单一平台。小额试跑、定期对账、有备用接入方案是常见的做法。AI快站由真实团队运营，控制台和模型广场持续更新。

---

## 相关资源

- [👉 进入在线模型检测](https://docs.aifast.hk/model-check/?utm_source=github&utm_medium=repository&utm_campaign=model-check&utm_content=about-cn-footer)
- [模型广场与费用](https://www.aifast.hk)
- [文档站](https://docs.aifast.hk)
- [GitHub 仓库：LLM API Proxy China](README.md)
- [GitHub 仓库：AI API Proxy China Guide](https://github.com/KKWANG4444/ai-api-proxy-china-guide)
- [GitHub 仓库：GitHub Pages 状态站](https://github.com/KKWANG4444/api-status)

*最后审查：2026-07-18*
