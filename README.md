# MiniMax M4 API at 12% off

[中文](README.zh-CN.md)

Use MiniMax M4 (`MiniMax-M4`) through [HaryAI](https://haryai.com/en/minimax-m4?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api) at 12% off MiniMax's official price, on every token. It works in Claude Code, Codex and any tool that takes an API key and a base URL, in both the OpenAI and the Anthropic API formats. You don't need a MiniMax account.

This repo has the settings to paste, request examples and the prices next to MiniMax's own.

## The model

| | |
|---|---|
| Model name | `MiniMax-M4` |
| Context | 1M tokens |
| Image input | Yes |
| Thinking | Always on; effort `low`, `medium`, `high`, `xhigh` or `max` (`max` when a request doesn't say) |
| API formats | OpenAI (Chat Completions, Responses) and Anthropic (Messages) |

MiniMax M4 is MiniMax's flagship model, built for long coding and agent work. Facts from MiniMax's docs: [MiniMax API Docs: Pricing](https://platform.minimax.io/docs/pricing/overview), [MiniMax API Docs: Anthropic API](https://platform.minimax.io/docs/api-reference/text-anthropic-api), [MiniMax API Docs: Claude Code](https://platform.minimax.io/docs/m-plan/claude-code), [MiniMax API Docs: Codex](https://platform.minimax.io/docs/m-plan/codex).

## Prices

US dollars per 1M tokens, every hour, any context length.

| | Input | Output | Input, cache hit |
|---|---|---|---|
| MiniMax official | $0.8 | $3.1 | $0.05 |
| HaryAI (12% off) | $0.704 | $2.728 | $0.044 |

Pay as you go: top up $10 / $25 / $50 / $100 / $250. A balance can be used for 6 months. A verified new account gets $0.35 of balance to try it. Prices as of 2026-12-11; the live list is [haryai.com/llms.txt](https://haryai.com/llms.txt).

## Claude Code

Add this to `~/.claude/settings.json` and put your HaryAI key in place of `<your HaryAI key>`. If the file already has an `env` block, add these entries to it. Start a new Claude Code session.

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.haryai.com",
    "ANTHROPIC_AUTH_TOKEN": "<your HaryAI key>",
    "ANTHROPIC_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "MiniMax-M4[1m]",
    "CLAUDE_CODE_EFFORT_LEVEL": "high",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "524288"
  }
}
```

`[1m]` tells Claude Code the model takes a 1M-token context; the conversation is compacted at 524,288 tokens, MiniMax's recommendation for coding. Effort is `high`; run `/effort low` in a session for quicker, cheaper answers (remove `CLAUDE_CODE_EFFORT_LEVEL` first, it overrides `/effort`).

## Codex

Add this to `~/.codex/config.toml` and put in your key. Quit Codex completely and reopen it. Codex runs the model named in this file (`model = "MiniMax-M4"`). Its own model menu says Custom instead; that's normal, and a model picked there goes to OpenAI and fails.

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

## Your own code

OpenAI format, base URL `https://api.haryai.com/v1`:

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

Anthropic format, base URL `https://api.haryai.com`:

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

Python with the OpenAI SDK:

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

M4 always thinks. Its thinking counts toward `max_tokens`, so leave room: a small limit can end the reply before any text.

## Questions

### Is it the same model as on MiniMax's API?

Yes. The model name is `MiniMax-M4`, the same as on MiniMax's own API.

### Can I turn thinking off?

No. MiniMax M4 always thinks, and a request that turns thinking off (`reasoning_effort: "none"`, or `thinking: {"type": "disabled"}`) runs at `low`, the fastest level that uses the fewest tokens.

### How is it billed?

Per token from your HaryAI balance, at the prices above. Cache hits cost less than fresh input.

### Where do I get a key?

Sign up at [haryai.com](https://haryai.com/en/signup?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api), verify your email and copy the key on your account page.

## About

HaryAI is a separate service, not affiliated with MiniMax. Model page: [MiniMax M4 on HaryAI](https://haryai.com/en/minimax-m4?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api). Against Claude: [MiniMax M4 vs Claude Opus 5.5](https://haryai.com/en/minimax-m4-vs-claude-opus-5-5?utm_source=github&utm_medium=readme&utm_campaign=minimax-m4-api), prices and MiniMax's published scores side by side.

MIT. See [LICENSE](LICENSE).

<!-- Generated on 2026-12-11 from HaryAI's price catalog and model file. Don't edit by hand. -->
