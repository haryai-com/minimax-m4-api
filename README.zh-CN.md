# MiniMax M4 API 官方价 88 折

[English](README.md)

通过 [HaryAI](https://haryai.com/zh/minimax-m4?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api) 使用 MiniMax M4（`MiniMax-M4`），每个 token 都按 MiniMax 官方价的 88 折计费。Claude Code、Codex 和任何能填 API key 与 base URL 的工具都能用，OpenAI 格式和 Anthropic 格式的接口都支持，不需要 MiniMax 账号。

这里有可以直接复制的设置、请求示例，以及和 MiniMax 官方价的对比。

## 模型

| | |
|---|---|
| 模型名 | `MiniMax-M4` |
| 上下文 | 100 万 token |
| 图片输入 | 支持 |
| 思考 | 始终开启；思考深度可选 `low`、`medium`、`high`、`xhigh`、`max`，请求里不设置时为 `max` |
| 接口格式 | OpenAI（Chat Completions、Responses）和 Anthropic（Messages） |

MiniMax M4 是 MiniMax 的旗舰模型，擅长长时间写代码和跑 Agent。以上信息来自 MiniMax 官方文档：[MiniMax API Docs: Pricing](https://platform.minimax.io/docs/pricing/overview), [MiniMax API Docs: Anthropic API](https://platform.minimax.io/docs/api-reference/text-anthropic-api), [MiniMax API Docs: Claude Code](https://platform.minimax.io/docs/m-plan/claude-code), [MiniMax API Docs: Codex](https://platform.minimax.io/docs/m-plan/codex)。

## 价格

单位为每百万 token 美元，不分时段，不分上下文长度。

| | 输入 | 输出 | 输入（缓存命中） |
|---|---|---|---|
| MiniMax 官方 | $0.8 | $3.1 | $0.05 |
| HaryAI（88 折） | $0.704 | $2.728 | $0.044 |

按量付费，充值档位为 $10 / $25 / $50 / $100 / $250，余额 6 个月内有效。价格截至 2026-12-24，最新价格见 [haryai.com/llms.txt](https://haryai.com/llms.txt)。

## Claude Code

把下面这段写进 `~/.claude/settings.json`，把 `<your HaryAI key>` 换成你的 HaryAI key。文件里已经有 `env` 的话，把这几行加进去。然后开一个新的 Claude Code 会话。

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.haryai.com",
    "ANTHROPIC_AUTH_TOKEN": "<your HaryAI key>",
    "ANTHROPIC_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "MiniMax-M4[1m]",
    "CLAUDE_CODE_EFFORT_LEVEL": "high",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "524288"
  }
}
```

`[1m]` 告诉 Claude Code 这个模型支持 100 万 token 上下文；对话在 524,288 token 时压缩，这是 MiniMax 推荐的写代码设置。思考深度设为 `high`。想要更快、更省，可以在会话里输入 `/effort low`，但要先删掉 `CLAUDE_CODE_EFFORT_LEVEL`，否则它会覆盖 `/effort`。

## Codex

把下面这段写进 `~/.codex/config.toml`，填入你的 key，然后完全退出 Codex 再重新打开。Codex 用的是这个文件里写的模型（`model = "MiniMax-M4"`），它自己的模型菜单显示「自定义」，这是正常的；在那里选的模型会发到 OpenAI，请求会失败。

```toml
model = "MiniMax-M4"
model_provider = "haryai"
forced_login_method = "api"
model_reasoning_effort = "high"

[model_providers.haryai]
name = "HaryAI"
base_url = "https://api.haryai.com/v1"
wire_api = "responses"
experimental_bearer_token = "<your HaryAI key>"
model_catalog_url = "https://api.haryai.com/v1/models"

[features]
image_generation = false

[memories]
extract_model = "deepseek-flash"
consolidation_model = "deepseek-flash"
```

## 在自己的代码里调用

OpenAI 格式，base URL 为 `https://api.haryai.com/v1`：

```sh
curl https://api.haryai.com/v1/chat/completions \
  -H "Authorization: Bearer $HARYAI_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MiniMax-M4",
    "reasoning_effort": "low",
    "messages": [{"role": "user", "content": "Write a haiku about rain."}]
  }'
```

Anthropic 格式，base URL 为 `https://api.haryai.com`：

```sh
curl https://api.haryai.com/v1/messages \
  -H "x-api-key: $HARYAI_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MiniMax-M4",
    "max_tokens": 2048,
    "output_config": {"effort": "low"},
    "messages": [{"role": "user", "content": "Write a haiku about rain."}]
  }'
```

用 OpenAI 的 Python SDK：

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.haryai.com/v1", api_key="<your HaryAI key>")
reply = client.chat.completions.create(
    model="MiniMax-M4",
    reasoning_effort="high",
    messages=[{"role": "user", "content": "Explain this stack trace: ..."}],
)
print(reply.choices[0].message.content)
```

M4 每次都会先思考，思考消耗的 token 也算在 `max_tokens` 里。上限设得太小，回复可能还没输出文字就结束了。

## 常见问题

### 和 MiniMax 官方 API 是同一个模型吗？

是。模型名是 `MiniMax-M4`，和 MiniMax 官方 API 一样。

### 可以关掉思考吗？

不可以。MiniMax M4 每次都会思考，请求里关闭思考（`reasoning_effort: "none"` 或 `thinking: {"type": "disabled"}`）会按 `low` 处理，这是最快、最省 token 的一档。

### 怎么计费？

按 token 从 HaryAI 余额里扣，价格见上表。缓存命中的输入比普通输入便宜。

### 在哪里拿 key？

在 [haryai.com](https://haryai.com/zh/signup?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api) 注册，验证邮箱后在账户页复制 key。

## 关于

HaryAI 是独立的服务，和 MiniMax 没有关联。模型页面：[HaryAI 上的 MiniMax M4](https://haryai.com/zh/minimax-m4?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api)。和 Claude 的对比见 [MiniMax M4 和 Claude Opus 5.5 对比](https://haryai.com/zh/minimax-m4-vs-claude-opus-5-5?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api)，并排列出价格和 MiniMax 公布的测试成绩。

MIT 许可，见 [LICENSE](LICENSE)。

<!-- 2026-12-24 由 HaryAI 的价格目录和模型文件生成，请勿手改。 -->
