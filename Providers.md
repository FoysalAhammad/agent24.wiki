# Providers & Models

Connect with `/connect`, switch model with `/model`.

| Provider | Base URL |
|----------|----------|
| OpenCode Zen | `https://opencodezen.ai` |
| Pollinations | `https://text.pollinations.ai/openai` |
| OpenAI | `https://api.openai.com/v1` |
| Anthropic | `https://api.anthropic.com/v1` |
| Google | `https://generativelanguage.googleapis.com/v1beta` |
| Groq | `https://api.groq.com/openai/v1` |
| DeepSeek | `https://api.deepseek.com/v1` |
| Mistral | `https://api.mistral.ai/v1` |
| xAI | `https://api.x.ai/v1` |
| Together | `https://api.together.xyz/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| HuggingFace | `https://api-inference.huggingface.co/v1` |
| GitHub Models | `https://models.inference.ai.azure.com` |

## Capabilities

`supportsTools`, `supportsImages`, `supportsReasoning`, `supportsStreaming`

## Errors & retries

| HTTP | Meaning |
|------|---------|
| 401 | invalid API key |
| 402 | quota exhausted |
| 404 | model not available |
| 429 | rate limited (5s/10s/15s backoff) |
| 5xx | provider down → auto fallback |

Max 3 retries, exponential backoff (2s, 4s, 8s), auto-fallback to Pollinations.
