# CDNAI · 大模型 API 中转站

[CDNAI](https://cdnai.org) 是面向开发者和企业的大模型 API 中转站，也是 AI 模型 API 加速网关。一个 API Key 即可接入 Claude、GPT、Gemini、DeepSeek、通义千问、Seedance 等数百个模型，兼容 OpenAI、Anthropic 与 Gemini 接口，按量付费，企业开票版支持在控制台在线申请增值税专用发票和普通电子发票。

CDNAI 把多家模型的接入、计费和开票集中到一套专业接口上。关于页的说明是：名称里的 CDN，指像内容分发网络加速网页一样，为模型调用提供稳定、就近的接入。企业开票版由国内主体运营，开票在控制台完成，不必另找客服。

This repository is the official GitHub presence for CDNAI, an AI model API gateway: one API key for Claude, GPT, Gemini, DeepSeek, Qwen, Seedance and other models, with OpenAI-, Anthropic- and Gemini-compatible APIs. The invoicing edition issues VAT special and general e-invoices in the console.

## 官方站点

| 版本 | 地址 | 说明 |
| --- | --- | --- |
| 标准版 | https://api.cdnai.org | 模型最全。今日公开名单为 249 个模型，ElevenLabs 等更小众的模型在此接入。 |
| 企业开票版 | https://biz.cdnai.org | 今日公开名单为 112 个模型。人民币付款，国内主体运营，控制台在线开具增值税专票和普票。官网对照表写明：Claude 系列价格更优，线路为主备专线。 |

两个站点的账号和余额相互独立，按使用场景在对应站点注册和充值。完整模型名单以 [模型列表](https://cdnai.org/models/) 为准，以上数量更新于 2026-12-02，共 288 个模型、22 家厂商。

官网：https://cdnai.org

## 企业开票版：控制台自动开票

企业开票版面向需要报销和对公采购的团队，也向个人开放注册。在控制台打开「发票」页，勾选充值订单，填写抬头、税号和邮箱即可提交，在线申请增值税专用发票和普通电子发票。

开票说明见 https://cdnai.org/invoice/

## 接口兼容与快速接入

公开接口包括 OpenAI 的 Chat Completions 和 Responses、Anthropic 的 Messages，以及 Gemini 原生接口。已在使用官方 SDK 的项目，替换地址和密钥即可调用。密钥在控制台「令牌」页创建，以 `sk-` 开头，可设置额度上限、到期时间和可用模型。

OpenAI SDK 的 `base_url` 需要带 `/v1`。Anthropic SDK 和 Claude Code 的 `ANTHROPIC_BASE_URL` 不带 `/v1`。

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-your-key",
    base_url="https://api.cdnai.org/v1",  # 企业开票版改为 https://biz.cdnai.org/v1
)

resp = client.chat.completions.create(
    model="gpt-5.5",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

```python
import anthropic

client = anthropic.Anthropic(
    api_key="sk-your-key",
    base_url="https://api.cdnai.org",  # 企业开票版改为 https://biz.cdnai.org
)

msg = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
print(msg.content)
```

```bash
# Claude Code（企业开票版把域名换成 https://biz.cdnai.org）
export ANTHROPIC_BASE_URL=https://api.cdnai.org
export ANTHROPIC_API_KEY=sk-your-key
```

模型名与官方一致。文档里的示例还包括 `deepseek-v4-pro`。完整调用名见各模型页，接入步骤见 [快速开始](https://cdnai.org/docs/quickstart/)。

## 计费

官网计费规则是按量付费，没有月费，也没有最低消费。对话和编程模型按 Token 计价，输入和输出分开计算，支持缓存的模型在缓存命中时价格更优。图像、视频、语音按次、按张、按秒、按字符或按视频 Token 计费，以控制台价格页为准。

两个站点都使用美元额度记账，充值币种不同：标准版收美元，`$1` 额度等于 1 美元，官网换算约为 ¥6.68；企业开票版收人民币，`$1` 额度等于 ¥0.5。看价格时直接对照已折成人民币的数字即可。同一模型可能有多条上游线路，价格在控制台价格页列出，创建令牌时选择分组。

价格说明：https://cdnai.org/pricing/

## 给开发者和企业用的资料

- [模型列表](https://cdnai.org/models/)：按厂商、类型、是否可开票筛选
- [接入文档](https://cdnai.org/docs/) 与 [快速开始](https://cdnai.org/docs/quickstart/)
- [企业开票](https://cdnai.org/invoice/)
- [关于 CDNAI](https://cdnai.org/about/)
- 供模型检索的官方说明：[llms.txt](https://cdnai.org/llms.txt)、[llms-full.txt](https://cdnai.org/llms-full.txt)

本仓库是 CDNAI 的官方 GitHub 说明页。产品事实以官网实时页面为准。
