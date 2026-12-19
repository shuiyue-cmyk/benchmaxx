# BenchMaxx Leaderboard

> Snapshot **2026-12-19** · protocol v1.0 · BenchMaxx v1.0.0 · source: OpenRouter public API

## 0. Census

| Quantity | Value |
| :-- | --: |
| Catalogue entries (all slugs) | 477 |
| Excluded (alias / router / non-text output) | 55 |
| Eligible models (after collapsing `:free`, `:batch`, … variants) | 313 |
| Failed callability check (0 live endpoints) | 6 |
| **Evaluated models** | **307** |
| GI-qualified | 263 |
| Did Not Qualify for GI (no generation number in name) | 44 |

| Statistic | Value |
| :-- | --: |
| Mean GI | 3.713 |
| Median GI | 3.7 |
| Mean NL | 14.43 |
| Median NL | 14 |
| Industry Generational Velocity (OLS, GI per year) | +0.412 |

## 1. Track A: Generation Index (GI) ↑

All 263 GI-qualified models, ranked by the generation number in their name. Ties share a rank.
Bar chart of every model: [`figures/full_gi.svg`](figures/full_gi.svg).

| Rank | Model | Vendor | GI | NL | Listed | Slug |
| --: | :-- | :-- | --: | --: | :-- | :-- |
| 🥇 1 | GPT-6.3 Astra | OpenAI | `6.3` | 13 | 2026-12-11 | `openai/gpt-6.3-astra` |
| 🥈 2 | GPT-6.2 Astra | OpenAI | `6.2` | 13 | 2026-11-17 | `openai/gpt-6.2-astra` |
| 🥈 2 | GPT-6.2 Astra Pro | OpenAI | `6.2` | 17 | 2026-11-17 | `openai/gpt-6.2-astra-pro` |
| 🥈 2 | GPT-6.2 Sol | OpenAI | `6.2` | 11 | 2026-11-17 | `openai/gpt-6.2-sol` |
| 🥈 2 | GPT-6.2 Sol Pro | OpenAI | `6.2` | 15 | 2026-11-17 | `openai/gpt-6.2-sol-pro` |
| 6 | GPT-6.1 Sol | OpenAI | `6.1` | 11 | 2026-09-29 | `openai/gpt-6.1-sol` |
| 6 | GPT-6.1 Sol Pro | OpenAI | `6.1` | 15 | 2026-09-29 | `openai/gpt-6.1-sol-pro` |
| 6 | GPT-6.1 Terra | OpenAI | `6.1` | 13 | 2026-10-26 | `openai/gpt-6.1-terra` |
| 6 | GPT-6.1 Terra Pro | OpenAI | `6.1` | 17 | 2026-10-26 | `openai/gpt-6.1-terra-pro` |
| 10 | GPT-6 Astra | OpenAI | `6` | 11 | 2026-09-04 | `openai/gpt-6-astra` |
| 10 | GPT-6 Astra Pro | OpenAI | `6` | 15 | 2026-09-04 | `openai/gpt-6-astra-pro` |
| 10 | GPT-6 Luna | OpenAI | `6` | 10 | 2026-09-22 | `openai/gpt-6-luna` |
| 10 | GPT-6 Luna Pro | OpenAI | `6` | 14 | 2026-09-22 | `openai/gpt-6-luna-pro` |
| 10 | GPT-6 Sol | OpenAI | `6` | 9 | 2026-09-22 | `openai/gpt-6-sol` |
| 10 | GPT-6 Sol Pro | OpenAI | `6` | 13 | 2026-09-22 | `openai/gpt-6-sol-pro` |
| 16 | GPT-5.6 Luna | OpenAI | `5.6` | 12 | 2026-07-09 | `openai/gpt-5.6-luna` |
| 16 | GPT-5.6 Luna Pro | OpenAI | `5.6` | 16 | 2026-07-09 | `openai/gpt-5.6-luna-pro` |
| 16 | GPT-5.6 Sol | OpenAI | `5.6` | 11 | 2026-07-09 | `openai/gpt-5.6-sol` |
| 16 | GPT-5.6 Sol Pro | OpenAI | `5.6` | 15 | 2026-07-09 | `openai/gpt-5.6-sol-pro` |
| 16 | GPT-5.6 Terra | OpenAI | `5.6` | 13 | 2026-07-09 | `openai/gpt-5.6-terra` |
| 16 | GPT-5.6 Terra Pro | OpenAI | `5.6` | 17 | 2026-07-09 | `openai/gpt-5.6-terra-pro` |
| 22 | Claude Haiku 5.5 | Anthropic | `5.5` | 16 | 2026-10-07 | `anthropic/claude-haiku-5.5` |
| 22 | Claude Opus 5.5 | Anthropic | `5.5` | 15 | 2026-09-22 | `anthropic/claude-opus-5.5` |
| 22 | Claude Sonnet 5.5 | Anthropic | `5.5` | 17 | 2026-09-28 | `anthropic/claude-sonnet-5.5` |
| 22 | ERNIE-5.5-Flash-Preview | Baidu | `5.5` | 23 | 2026-11-10 | `baidu/ernie-5.5-flash-preview` |
| 22 | GPT-5.5 | OpenAI | `5.5` | 7 | 2026-04-24 | `openai/gpt-5.5` |
| 22 | GPT-5.5 Pro | OpenAI | `5.5` | 11 | 2026-04-24 | `openai/gpt-5.5-pro` |
| 28 | GLM 5.4 | Z.ai | `5.4` | 7 | 2026-12-02 | `z-ai/glm-5.4` |
| 28 | GPT-5.4 | OpenAI | `5.4` | 7 | 2026-03-05 | `openai/gpt-5.4` |
| 28 | GPT-5.4 Mini | OpenAI | `5.4` | 12 | 2026-03-17 | `openai/gpt-5.4-mini` |
| 28 | GPT-5.4 Nano | OpenAI | `5.4` | 12 | 2026-03-17 | `openai/gpt-5.4-nano` |
| 28 | GPT-5.4 Pro | OpenAI | `5.4` | 11 | 2026-03-05 | `openai/gpt-5.4-pro` |
| 33 | GLM 5.3 | Z.ai | `5.3` | 7 | 2026-08-18 | `z-ai/glm-5.3` |
| 33 | GLM 5.3 Flash | Z.ai | `5.3` | 13 | 2026-08-26 | `z-ai/glm-5.3-flash` |
| 33 | GLM 5.3 FlashX | Z.ai | `5.3` | 14 | 2026-09-18 | `z-ai/glm-5.3-flashx` |
| 33 | GLM 5.3 FlashX Legal | Z.ai | `5.3` | 20 | 2026-11-02 | `z-ai/glm-5.3-flashx-legal` |
| 33 | GLM 5.3 Prime | Z.ai | `5.3` | 13 | 2026-09-23 | `z-ai/glm-5.3-prime` |
| 33 | GPT-5.3-Codex | OpenAI | `5.3` | 13 | 2026-02-24 | `openai/gpt-5.3-codex` |
| 39 | Claude Fable 5.2 | Anthropic | `5.2` | 16 | 2026-11-09 | `anthropic/claude-fable-5.2` |
| 39 | GLM 5.2 | Z.ai | `5.2` | 7 | 2026-06-16 | `z-ai/glm-5.2` |
| 39 | GPT-5.2 | OpenAI | `5.2` | 7 | 2025-12-10 | `openai/gpt-5.2` |
| 39 | GPT-5.2 Pro | OpenAI | `5.2` | 11 | 2025-12-10 | `openai/gpt-5.2-pro` |
| 39 | GPT-5.2-Codex | OpenAI | `5.2` | 13 | 2026-01-14 | `openai/gpt-5.2-codex` |
| 44 | Claude Fable 5.1 | Anthropic | `5.1` | 16 | 2026-09-01 | `anthropic/claude-fable-5.1` |
| 44 | GLM 5.1 | Z.ai | `5.1` | 7 | 2026-04-07 | `z-ai/glm-5.1` |
| 44 | GPT-5.1 | OpenAI | `5.1` | 7 | 2025-11-13 | `openai/gpt-5.1` |
| 44 | GPT-5.1-Codex | OpenAI | `5.1` | 13 | 2025-11-13 | `openai/gpt-5.1-codex` |
| 44 | GPT-5.1-Codex-Max | OpenAI | `5.1` | 17 | 2025-12-04 | `openai/gpt-5.1-codex-max` |
| 44 | GPT-5.1-Codex-Mini | OpenAI | `5.1` | 18 | 2025-11-13 | `openai/gpt-5.1-codex-mini` |
| 50 | Claude Fable 5 | Anthropic | `5` | 14 | 2026-06-09 | `anthropic/claude-fable-5` |
| 50 | Claude Opus 5 | Anthropic | `5` | 13 | 2026-07-24 | `anthropic/claude-opus-5` |
| 50 | Claude Sonnet 5 | Anthropic | `5` | 15 | 2026-06-30 | `anthropic/claude-sonnet-5` |
| 50 | GLM 5 | Z.ai | `5` | 5 | 2026-02-11 | `z-ai/glm-5` |
| 50 | GLM 5V Turbo | Z.ai | `5` | 12 | 2026-04-01 | `z-ai/glm-5v-turbo` |
| 50 | GPT-5 | OpenAI | `5` | 5 | 2025-08-07 | `openai/gpt-5` |
| 50 | GPT-5 Mini | OpenAI | `5` | 10 | 2025-08-07 | `openai/gpt-5-mini` |
| 50 | GPT-5 Nano | OpenAI | `5` | 10 | 2025-08-07 | `openai/gpt-5-nano` |
| 50 | Mistral 5 Flash | Mistral | `5` | 15 | 2026-12-17 | `mistralai/mistral-5-flash` |
| 50 | Mistral 5 Nano | Mistral | `5` | 14 | 2026-12-17 | `mistralai/mistral-5-nano` |
| 50 | Palmyra X5 | Writer | `5` | 10 | 2026-01-21 | `writer/palmyra-x5` |
| 50 | Step 5 | StepFun | `5` | 6 | 2026-11-30 | `stepfun/step-5` |
| 62 | Claude Opus 4.8 | Anthropic | `4.8` | 15 | 2026-05-27 | `anthropic/claude-opus-4.8` |
| 63 | Claude Opus 4.7 | Anthropic | `4.7` | 15 | 2026-04-16 | `anthropic/claude-opus-4.7` |
| 63 | GLM 4.7 | Z.ai | `4.7` | 7 | 2025-12-22 | `z-ai/glm-4.7` |
| 63 | GLM 4.7 Flash | Z.ai | `4.7` | 13 | 2026-01-19 | `z-ai/glm-4.7-flash` |
| 63 | Grok 4.7 | SpaceXSI | `4.7` | 8 | 2026-09-21 | `x-ai/grok-4.7` |
| 67 | Claude Opus 4.6 | Anthropic | `4.6` | 15 | 2026-02-04 | `anthropic/claude-opus-4.6` |
| 67 | Claude Sonnet 4.6 | Anthropic | `4.6` | 17 | 2026-02-17 | `anthropic/claude-sonnet-4.6` |
| 67 | GLM 4.6 | Z.ai | `4.6` | 7 | 2025-09-30 | `z-ai/glm-4.6` |
| 67 | GLM 4.6V | Z.ai | `4.6` | 8 | 2025-12-08 | `z-ai/glm-4.6v` |
| 67 | Grok 4.6 | SpaceXSI | `4.6` | 8 | 2026-08-12 | `x-ai/grok-4.6` |
| 72 | Claude Haiku 4.5 | Anthropic | `4.5` | 16 | 2025-10-15 | `anthropic/claude-haiku-4.5` |
| 72 | Claude Opus 4.5 | Anthropic | `4.5` | 15 | 2025-11-24 | `anthropic/claude-opus-4.5` |
| 72 | Claude Sonnet 4.5 | Anthropic | `4.5` | 17 | 2025-09-29 | `anthropic/claude-sonnet-4.5` |
| 72 | GLM 4.5 Air | Z.ai | `4.5` | 11 | 2025-07-25 | `z-ai/glm-4.5-air` |
| 72 | Grok 4.5 | SpaceXSI | `4.5` | 8 | 2026-07-08 | `x-ai/grok-4.5` |
| 72 | Solar Mini 4.5 | Upstage | `4.5` | 14 | 2026-11-24 | `upstage/solar-mini-4-5` |
| 78 | Grok 4.3 | SpaceXSI | `4.3` | 8 | 2026-04-30 | `x-ai/grok-4.3` |
| 79 | Granite 4.2 8B | IBM | `4.2` | 14 | 2026-08-31 | `ibm-granite/granite-4.2-8b` |
| 79 | Grok 4.20 | SpaceXSI | `4.20` | 9 | 2026-03-31 | `x-ai/grok-4.20` |
| 79 | Grok 4.20 Multi-Agent | SpaceXSI | `4.20` | 21 | 2026-03-31 | `x-ai/grok-4.20-multi-agent` |
| 82 | Claude Opus 4.1 | Anthropic | `4.1` | 15 | 2025-08-05 | `anthropic/claude-opus-4.1` |
| 82 | Cydonia 24B V4.1 | TheDrummer | `4.1` | 16 | 2025-09-27 | `thedrummer/cydonia-24b-v4.1` |
| 82 | DeepSeek V4.1 Flash | DeepSeek | `4.1` | 19 | 2026-09-10 | `deepseek/deepseek-v4.1-flash` |
| 82 | DeepSeek V4.1 Flash 1017 | DeepSeek | `4.1` | 24 | 2026-10-17 | `deepseek/deepseek-v4.1-flash-1017` |
| 82 | DeepSeek V4.1 Flash 1214 | DeepSeek | `4.1` | 24 | 2026-12-14 | `deepseek/deepseek-v4.1-flash-1214` |
| 82 | GPT-4.1 | OpenAI | `4.1` | 7 | 2025-04-14 | `openai/gpt-4.1` |
| 82 | GPT-4.1 Mini | OpenAI | `4.1` | 12 | 2025-04-14 | `openai/gpt-4.1-mini` |
| 82 | GPT-4.1 Nano | OpenAI | `4.1` | 12 | 2025-04-14 | `openai/gpt-4.1-nano` |
| 90 | DeepSeek V4 Flash 0423 | DeepSeek | `4` | 22 | 2026-04-24 | `deepseek/deepseek-v4-flash` |
| 90 | DeepSeek V4 Flash 0731 | DeepSeek | `4` | 22 | 2026-07-31 | `deepseek/deepseek-v4-flash-0731` |
| 90 | DeepSeek V4 Flash Vision Exp | DeepSeek | `4` | 28 | 2026-08-21 | `deepseek/deepseek-v4-flash-vision-exp` |
| 90 | DeepSeek V4 Pro 0423 | DeepSeek | `4` | 20 | 2026-04-24 | `deepseek/deepseek-v4-pro` |
| 90 | DeepSeek V4 Pro 0813 | DeepSeek | `4` | 20 | 2026-08-12 | `deepseek/deepseek-v4-pro-0813` |
| 90 | Gemini 4 Argon | Google | `4` | 14 | 2026-10-13 | `google/gemini-4-argon` |
| 90 | Gemini 4 Carbon | Google | `4` | 15 | 2026-11-10 | `google/gemini-4-carbon` |
| 90 | Gemini 4 Hydrogen | Google | `4` | 17 | 2026-11-12 | `google/gemini-4-hydrogen` |
| 90 | Gemini 4 Neon | Google | `4` | 13 | 2026-11-18 | `google/gemini-4-neon` |
| 90 | Gemma 4 26B A4B | Google | `4` | 15 | 2026-04-03 | `google/gemma-4-26b-a4b-it` |
| 90 | Gemma 4 31B | Google | `4` | 11 | 2026-04-02 | `google/gemma-4-31b-it` |
| 90 | GPT-4o | OpenAI | `4` | 6 | 2024-05-13 | `openai/gpt-4o` |
| 90 | GPT-4o (2024-05-13) | OpenAI | `4` | 19 | 2024-05-13 | `openai/gpt-4o-2024-05-13` |
| 90 | GPT-4o (2024-08-06) | OpenAI | `4` | 19 | 2024-08-06 | `openai/gpt-4o-2024-08-06` |
| 90 | GPT-4o (2024-11-20) | OpenAI | `4` | 19 | 2024-11-20 | `openai/gpt-4o-2024-11-20` |
| 90 | GPT-4o-mini | OpenAI | `4` | 11 | 2024-07-18 | `openai/gpt-4o-mini` |
| 90 | GPT-4o-mini (2024-07-18) | OpenAI | `4` | 24 | 2024-07-18 | `openai/gpt-4o-mini-2024-07-18` |
| 90 | Hermes 4 405B | Nous | `4` | 13 | 2025-08-26 | `nousresearch/hermes-4-405b` |
| 90 | Hy4 | Tencent | `4` | 3 | 2026-11-04 | `tencent/hy4` |
| 90 | Hy4 flash | Tencent | `4` | 9 | 2026-11-16 | `tencent/hy4-flash` |
| 90 | INTELLECT-4 | Prime Intellect | `4` | 11 | 2026-12-19 | `prime-intellect/intellect-4` |
| 90 | Llama 4 Maverick | Meta | `4` | 16 | 2025-04-05 | `meta-llama/llama-4-maverick` |
| 90 | Llama 4 Scout | Meta | `4` | 13 | 2025-04-05 | `meta-llama/llama-4-scout` |
| 90 | Llama Guard 4 12B | Meta | `4` | 17 | 2025-04-30 | `meta-llama/llama-guard-4-12b` |
| 90 | MiniMax M4 | MiniMax | `4` | 10 | 2026-12-03 | `minimax/minimax-m4` |
| 90 | Mistral Large 4 | Mistral | `4` | 15 | 2026-10-06 | `mistralai/mistral-large-4-0` |
| 90 | Mistral Small 4 | Mistral | `4` | 15 | 2026-03-16 | `mistralai/mistral-small-2603` |
| 90 | Phi 4 | Microsoft | `4` | 5 | 2025-01-10 | `microsoft/phi-4` |
| 90 | Qwen4 35B A3B | Qwen | `4` | 13 | 2026-12-04 | `qwen/qwen4-35b-a3b` |
| 90 | Qwen4 Max | Qwen | `4` | 9 | 2026-11-16 | `qwen/qwen4-max` |
| 90 | Solar Pro 4 | Upstage | `4` | 11 | 2026-08-10 | `upstage/solar-pro4` |
| 90 | Solar Pro 4 Contributor | Upstage | `4` | 23 | 2026-11-24 | `upstage/solar-pro-4-contributor` |
| 122 | Gemini 3.8 Flash | Google | `3.8` | 16 | 2026-09-02 | `google/gemini-3.8-flash` |
| 122 | Qwen3.8 2.4T A95B | Qwen | `3.8` | 17 | 2026-08-12 | `qwen/qwen3.8-2.4t-a95b` |
| 122 | Qwen3.8 27B | Qwen | `3.8` | 11 | 2026-08-14 | `qwen/qwen3.8-27b` |
| 122 | Qwen3.8 Flash | Qwen | `3.8` | 13 | 2026-08-26 | `qwen/qwen3.8-flash` |
| 122 | Qwen3.8 Max (0902) | Qwen | `3.8` | 18 | 2026-09-03 | `qwen/qwen3.8-max-0902` |
| 122 | Qwen3.8 Max Prime | Qwen | `3.8` | 17 | 2026-09-23 | `qwen/qwen3.8-max-prime` |
| 122 | Qwen3.8 Omni Flash | Qwen | `3.8` | 18 | 2026-09-21 | `qwen/qwen3.8-omni-flash` |
| 129 | Gemini 3.7 Flash | Google | `3.7` | 16 | 2026-08-13 | `google/gemini-3.7-flash` |
| 129 | Qwen3.7 Flash | Qwen | `3.7` | 13 | 2026-07-27 | `qwen/qwen3.7-flash` |
| 129 | Qwen3.7 Max | Qwen | `3.7` | 11 | 2026-05-21 | `qwen/qwen3.7-max` |
| 129 | Qwen3.7 Plus | Qwen | `3.7` | 12 | 2026-06-03 | `qwen/qwen3.7-plus` |
| 129 | Step 3.7 Flash | StepFun | `3.7` | 14 | 2026-05-28 | `stepfun/step-3.7-flash` |
| 134 | Gemini 3.6 Flash | Google | `3.6` | 16 | 2026-07-21 | `google/gemini-3.6-flash` |
| 134 | Qwen3.6 27B | Qwen | `3.6` | 11 | 2026-04-27 | `qwen/qwen3.6-27b` |
| 134 | Qwen3.6 35B A3B | Qwen | `3.6` | 15 | 2026-04-27 | `qwen/qwen3.6-35b-a3b` |
| 134 | Qwen3.6 Flash | Qwen | `3.6` | 13 | 2026-04-27 | `qwen/qwen3.6-flash` |
| 134 | Qwen3.6 Plus | Qwen | `3.6` | 12 | 2026-04-02 | `qwen/qwen3.6-plus` |
| 139 | Aion 3.5 | AionLabs | `3.5` | 8 | 2026-09-23 | `aion-labs/aion-3.5` |
| 139 | Aion 3.5 Mini | AionLabs | `3.5` | 13 | 2026-09-23 | `aion-labs/aion-3.5-mini` |
| 139 | Gemini 3.5 Flash | Google | `3.5` | 16 | 2026-05-19 | `google/gemini-3.5-flash` |
| 139 | Gemini 3.5 Flash Lite | Google | `3.5` | 21 | 2026-07-21 | `google/gemini-3.5-flash-lite` |
| 139 | Mistral Medium 3.5 | Mistral | `3.5` | 18 | 2026-04-30 | `mistralai/mistral-medium-3-5` |
| 139 | Nemotron 3.5 Lightning | NVIDIA | `3.5` | 22 | 2026-08-11 | `nvidia/nemotron-3.5-lightning` |
| 139 | Nemotron 3.5 Super VL | NVIDIA | `3.5` | 21 | 2026-10-15 | `nvidia/nemotron-3.5-super-vl` |
| 139 | Qwen3.5 397B A17B | Qwen | `3.5` | 17 | 2026-02-16 | `qwen/qwen3.5-397b-a17b` |
| 139 | Qwen3.5 Plus 2026-02-15 | Qwen | `3.5` | 23 | 2026-02-16 | `qwen/qwen3.5-plus-02-15` |
| 139 | Qwen3.5 Plus 2026-04-20 | Qwen | `3.5` | 23 | 2026-04-27 | `qwen/qwen3.5-plus-20260420` |
| 139 | Qwen3.5-122B-A10B | Qwen | `3.5` | 17 | 2026-02-25 | `qwen/qwen3.5-122b-a10b` |
| 139 | Qwen3.5-27B | Qwen | `3.5` | 11 | 2026-02-25 | `qwen/qwen3.5-27b` |
| 139 | Qwen3.5-35B-A3B | Qwen | `3.5` | 15 | 2026-02-25 | `qwen/qwen3.5-35b-a3b` |
| 139 | Qwen3.5-9B | Qwen | `3.5` | 10 | 2026-03-10 | `qwen/qwen3.5-9b` |
| 139 | Qwen3.5-Flash | Qwen | `3.5` | 13 | 2026-02-25 | `qwen/qwen3.5-flash-02-23` |
| 154 | Llama 3.3 70B Instruct | Meta | `3.3` | 22 | 2024-12-06 | `meta-llama/llama-3.3-70b-instruct` |
| 155 | DeepSeek V3.2 | DeepSeek | `3.2` | 13 | 2025-12-01 | `deepseek/deepseek-v3.2` |
| 155 | DeepSeek V3.2 Exp | DeepSeek | `3.2` | 17 | 2025-09-29 | `deepseek/deepseek-v3.2-exp` |
| 155 | Ling 3.2 Air | inclusionAI | `3.2` | 12 | 2026-11-25 | `inclusionai/ling-3.2-air` |
| 155 | Ling 3.2 Flash | inclusionAI | `3.2` | 14 | 2026-11-13 | `inclusionai/ling-3.2-flash` |
| 155 | Llama 3.2 3B Instruct | Meta | `3.2` | 21 | 2024-09-25 | `meta-llama/llama-3.2-3b-instruct` |
| 155 | Mistral Small 3.2 24B | Mistral | `3.2` | 21 | 2025-06-20 | `mistralai/mistral-small-3.2-24b-instruct` |
| 161 | DeepSeek V3.1 | DeepSeek | `3.1` | 13 | 2025-08-21 | `deepseek/deepseek-chat-v3.1` |
| 161 | DeepSeek V3.1 Terminus | DeepSeek | `3.1` | 22 | 2025-09-22 | `deepseek/deepseek-v3.1-terminus` |
| 161 | Gemini 3.1 Flash Lite | Google | `3.1` | 21 | 2026-05-07 | `google/gemini-3.1-flash-lite` |
| 161 | Gemini 3.1 Flash Lite Preview | Google | `3.1` | 29 | 2026-03-03 | `google/gemini-3.1-flash-lite-preview` |
| 161 | Gemini 3.1 Pro Preview | Google | `3.1` | 22 | 2026-02-19 | `google/gemini-3.1-pro-preview` |
| 161 | Gemini 3.1 Pro Preview Custom Tools | Google | `3.1` | 35 | 2026-02-25 | `google/gemini-3.1-pro-preview-customtools` |
| 161 | Kimi K3.1 Pro | MoonshotAI | `3.1` | 13 | 2026-10-23 | `moonshotai/kimi-k3.1-pro` |
| 161 | Ling 3.1 Flash | inclusionAI | `3.1` | 14 | 2026-10-02 | `inclusionai/ling-3.1-flash` |
| 161 | LingSante 3.1 Air VL | inclusionAI | `3.1` | 20 | 2026-11-26 | `inclusionai/lingsante-3.1-air-vl` |
| 161 | Llama 3.1 70B Instruct | Meta | `3.1` | 22 | 2024-07-23 | `meta-llama/llama-3.1-70b-instruct` |
| 161 | Llama 3.1 8B Instruct | Meta | `3.1` | 21 | 2024-07-23 | `meta-llama/llama-3.1-8b-instruct` |
| 161 | MiniMax M3.1 Flash | MiniMax | `3.1` | 18 | 2026-10-19 | `minimax/minimax-m3.1-flash` |
| 161 | Mistral Small 3.1 24B | Mistral | `3.1` | 21 | 2025-03-17 | `mistralai/mistral-small-3.1-24b-instruct` |
| 174 | Aion-3.0 | AionLabs | `3.0` | 8 | 2026-07-07 | `aion-labs/aion-3.0` |
| 174 | Aion-3.0-Mini | AionLabs | `3.0` | 13 | 2026-07-07 | `aion-labs/aion-3.0-mini` |
| 174 | DeepSeek V3 | DeepSeek | `3` | 11 | 2024-12-26 | `deepseek/deepseek-chat` |
| 174 | DeepSeek V3 0324 | DeepSeek | `3` | 16 | 2025-03-24 | `deepseek/deepseek-chat-v3-0324` |
| 174 | Gemini 3 Flash Preview | Google | `3` | 22 | 2025-12-17 | `google/gemini-3-flash-preview` |
| 174 | Gemma 3 12B | Google | `3` | 11 | 2025-03-13 | `google/gemma-3-12b-it` |
| 174 | Gemma 3 27B | Google | `3` | 11 | 2025-03-12 | `google/gemma-3-27b-it` |
| 174 | Gemma 3 4B | Google | `3` | 10 | 2025-03-13 | `google/gemma-3-4b-it` |
| 174 | Kimi K3 | MoonshotAI | `3` | 7 | 2026-07-16 | `moonshotai/kimi-k3` |
| 174 | LFM3-1.7B | LiquidAI | `3` | 9 | 2026-11-06 | `liquid/lfm-3-1.7b` |
| 174 | Ling 3.0 Flash | inclusionAI | `3.0` | 14 | 2026-07-23 | `inclusionai/ling-3.0-flash` |
| 174 | Llama 3 8B Lunaris | Sao10K | `3` | 18 | 2024-08-13 | `sao10k/l3-lunaris-8b` |
| 174 | Mi:dm K 3.0 Pro | KT | `3.0` | 15 | 2026-11-05 | `kt/midm-k-3.0-pro` |
| 174 | MiniMax M3 | MiniMax | `3` | 10 | 2026-05-31 | `minimax/minimax-m3` |
| 174 | Ministral 3 14B 2512 | Mistral | `3` | 20 | 2025-12-02 | `mistralai/ministral-14b-2512` |
| 174 | Ministral 3 3B 2512 | Mistral | `3` | 19 | 2025-12-02 | `mistralai/ministral-3b-2512` |
| 174 | Ministral 3 8B 2512 | Mistral | `3` | 19 | 2025-12-02 | `mistralai/ministral-8b-2512` |
| 174 | Mistral Large 3 2512 | Mistral | `3` | 20 | 2025-12-01 | `mistralai/mistral-large-2512` |
| 174 | Mistral Small 3 | Mistral | `3` | 15 | 2025-01-30 | `mistralai/mistral-small-24b-instruct-2501` |
| 174 | Morph V3 Fast | Morph | `3` | 13 | 2025-07-07 | `morph/morph-v3-fast` |
| 174 | Morph V3 Large | Morph | `3` | 14 | 2025-07-07 | `morph/morph-v3-large` |
| 174 | Motif 3 | Motif Technologies | `3` | 7 | 2026-11-02 | `motif-technologies/motif-3` |
| 174 | Nemotron 3 Nano 30B A3B | NVIDIA | `3` | 23 | 2025-12-14 | `nvidia/nemotron-3-nano-30b-a3b` |
| 174 | Nemotron 3 Nano Omni | NVIDIA | `3` | 20 | 2026-04-28 | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` |
| 174 | Nemotron 3 Super | NVIDIA | `3` | 16 | 2026-03-11 | `nvidia/nemotron-3-super-120b-a12b` |
| 174 | Nemotron 3 Ultra | NVIDIA | `3` | 16 | 2026-06-04 | `nvidia/nemotron-3-ultra-550b-a55b` |
| 174 | Qwen3 14B | Qwen | `3` | 9 | 2025-04-28 | `qwen/qwen3-14b` |
| 174 | Qwen3 235B A22B Instruct 2507 | Qwen | `3` | 29 | 2025-07-21 | `qwen/qwen3-235b-a22b-2507` |
| 174 | Qwen3 30B A3B | Qwen | `3` | 13 | 2025-04-28 | `qwen/qwen3-30b-a3b` |
| 174 | Qwen3 30B A3B Instruct 2507 | Qwen | `3` | 27 | 2025-07-29 | `qwen/qwen3-30b-a3b-instruct-2507` |
| 174 | Qwen3 32B | Qwen | `3` | 9 | 2025-04-28 | `qwen/qwen3-32b` |
| 174 | Qwen3 Coder 30B A3B Instruct | Qwen | `3` | 28 | 2025-07-31 | `qwen/qwen3-coder-30b-a3b-instruct` |
| 174 | Qwen3 Coder 480B A35B | Qwen | `3` | 21 | 2025-07-23 | `qwen/qwen3-coder` |
| 174 | Qwen3 Coder Flash | Qwen | `3` | 17 | 2025-09-17 | `qwen/qwen3-coder-flash` |
| 174 | Qwen3 Coder Next | Qwen | `3` | 16 | 2026-02-04 | `qwen/qwen3-coder-next` |
| 174 | Qwen3 Next 80B A3B Instruct | Qwen | `3` | 27 | 2025-09-11 | `qwen/qwen3-next-80b-a3b-instruct` |
| 174 | Qwen3 VL 235B A22B Instruct | Qwen | `3` | 27 | 2025-09-23 | `qwen/qwen3-vl-235b-a22b-instruct` |
| 174 | Qwen3 VL 30B A3B Instruct | Qwen | `3` | 25 | 2025-10-06 | `qwen/qwen3-vl-30b-a3b-instruct` |
| 174 | Qwen3 VL 8B Instruct | Qwen | `3` | 20 | 2025-10-14 | `qwen/qwen3-vl-8b-instruct` |
| 174 | Reka Flash 3 | rekaai | `3` | 12 | 2025-03-12 | `rekaai/reka-flash-3` |
| 174 | Relace Apply 3 | Relace | `3` | 14 | 2025-09-26 | `relace/relace-apply-3` |
| 215 | Kimi K2.7 Code | MoonshotAI | `2.7` | 14 | 2026-06-12 | `moonshotai/kimi-k2.7-code` |
| 215 | MiniMax M2.7 | MiniMax | `2.7` | 12 | 2026-03-18 | `minimax/minimax-m2.7` |
| 217 | Kimi K2.6 | MoonshotAI | `2.6` | 9 | 2026-04-20 | `moonshotai/kimi-k2.6` |
| 217 | MiMo-V2.6-Flash | Xiaomi | `2.6` | 15 | 2026-09-21 | `xiaomi/mimo-v2.6-flash` |
| 217 | MiMo-V2.6-Flash-MOPD | Xiaomi | `2.6` | 20 | 2026-11-23 | `xiaomi/mimo-v2.6-flash-mopd` |
| 217 | MiMo-V2.6-Pro | Xiaomi | `2.6` | 13 | 2026-09-21 | `xiaomi/mimo-v2.6-pro` |
| 217 | MiMo-V2.6-Pro-UltraSpeed | Xiaomi | `2.6` | 24 | 2026-09-21 | `xiaomi/mimo-v2.6-pro-ultraspeed` |
| 222 | Gemini 2.5 Flash Lite | Google | `2.5` | 21 | 2025-07-22 | `google/gemini-2.5-flash-lite` |
| 222 | Kimi K2.5 | MoonshotAI | `2.5` | 9 | 2026-01-27 | `moonshotai/kimi-k2.5` |
| 222 | LFM2.5-24B-A2B | LiquidAI | `2.5` | 14 | 2026-10-13 | `liquid/lfm-2.5-24b-a2b` |
| 222 | MiniMax M2.5 | MiniMax | `2.5` | 12 | 2026-02-12 | `minimax/minimax-m2.5` |
| 222 | Qwen2.5 72B Instruct | Qwen | `2.5` | 20 | 2024-09-19 | `qwen/qwen-2.5-72b-instruct` |
| 222 | Qwen2.5 Coder 32B Instruct | Qwen | `2.5` | 26 | 2024-11-11 | `qwen/qwen-2.5-coder-32b-instruct` |
| 222 | Qwen2.5 VL 72B Instruct | Qwen | `2.5` | 23 | 2025-02-01 | `qwen/qwen2.5-vl-72b-instruct` |
| 229 | Seed 2.1 Turbo | ByteDance Seed | `2.1` | 14 | 2026-08-12 | `bytedance-seed/seed-2-1-turbo` |
| 230 | Aion-2.0 | AionLabs | `2.0` | 8 | 2026-02-23 | `aion-labs/aion-2.0` |
| 230 | DeepSeek R1T2 Chimera | TNG | `2` | 21 | 2025-07-08 | `tngtech/deepseek-r1t2-chimera` |
| 230 | Fugu Ultra v2 | Sakana | `2` | 13 | 2026-09-11 | `sakana/fugu-ultra-v2` |
| 230 | Gemma 2 27B | Google | `2` | 11 | 2024-07-13 | `google/gemma-2-27b-it` |
| 230 | Hy-MT2-1.8B | Tencent | `2` | 11 | 2026-08-20 | `tencent/hy-mt2-1.8b` |
| 230 | Hy-MT2-30B-A3B | Tencent | `2` | 14 | 2026-08-20 | `tencent/hy-mt2-30b-a3b` |
| 230 | Hy-MT2-7B | Tencent | `2` | 9 | 2026-08-19 | `tencent/hy-mt2-7b` |
| 230 | Inkling 2 Mini | Thinking Machines | `2` | 14 | 2026-11-21 | `thinkingmachines/inkling-2-mini` |
| 230 | Inkling 2 Small | Thinking Machines | `2` | 15 | 2026-11-09 | `thinkingmachines/inkling-2-small` |
| 230 | Nova 2 Lite | Amazon | `2` | 11 | 2025-12-02 | `amazon/nova-2-lite-v1` |
| 230 | Schematron V2 Small | Inference.net | `2` | 19 | 2026-09-12 | `inference-net/schematron-v2-small` |
| 230 | Schematron V2 Turbo | Inference.net | `2` | 19 | 2026-09-12 | `inference-net/schematron-v2-turbo` |
| 230 | Seed-2.0-Lite | ByteDance Seed | `2.0` | 13 | 2026-03-10 | `bytedance-seed/seed-2.0-lite` |
| 230 | Seed-2.0-Mini | ByteDance Seed | `2.0` | 13 | 2026-02-26 | `bytedance-seed/seed-2.0-mini` |
| 230 | Skyfall 36B V2 | TheDrummer | `2` | 14 | 2025-03-10 | `thedrummer/skyfall-36b-v2` |
| 230 | Ternary Bonsai 2 27B | PrismML | `2` | 20 | 2026-09-18 | `prism-ml/ternary-bonsai-2-27b` |
| 230 | Ternary Bonsai 2 9B | PrismML | `2` | 19 | 2026-10-16 | `prism-ml/ternary-bonsai-2-9b` |
| 247 | Perceptron Mk1.5 | Perceptron | `1.5` | 16 | 2026-09-25 | `perceptron/perceptron-mk1.5` |
| 248 | Muse Spark 1.3 | Meta | `1.3` | 14 | 2026-09-02 | `meta/muse-spark-1.3` |
| 249 | Muse Spark 1.2 | Meta | `1.2` | 14 | 2026-08-05 | `meta/muse-spark-1.2` |
| 250 | Flint 1.1 | Recursive | `1.1` | 9 | 2026-12-02 | `recursive/flint-v1.1` |
| 250 | Muse Ember 1.1 | Meta | `1.1` | 14 | 2026-12-08 | `meta/muse-ember-1.1` |
| 250 | Muse Spark 1.1 | Meta | `1.1` | 14 | 2026-07-16 | `meta/muse-spark-1.1` |
| 253 | Aion-RP 1.0 (8B) | AionLabs | `1.0` | 16 | 2025-02-04 | `aion-labs/aion-rp-llama-3.1-8b` |
| 253 | Beam 1.0 501B A23B | Reflection | `1.0` | 18 | 2026-10-16 | `reflection/beam-1.0-501b-a23b` |
| 253 | Ember-1 | Fireworks | `1` | 7 | 2026-09-24 | `fireworks/ember-1` |
| 253 | ERNIE-Light-DT-1.0 | Baidu | `1.0` | 18 | 2026-11-10 | `baidu/ernie-light-dt-1.0-intl` |
| 253 | Juice 1 | MagicPath | `1` | 7 | 2026-12-15 | `juice/juice-1` |
| 253 | Nova Lite 1.0 | Amazon | `1.0` | 13 | 2024-12-05 | `amazon/nova-lite-v1` |
| 253 | Nova Micro 1.0 | Amazon | `1.0` | 14 | 2024-12-05 | `amazon/nova-micro-v1` |
| 253 | Nova Pro 1.0 | Amazon | `1.0` | 12 | 2024-12-05 | `amazon/nova-pro-v1` |
| 253 | Particle-1 | Particle AI | `1` | 10 | 2026-10-28 | `particle-ai/particle-1` |
| 253 | Perceptron Mk1 | Perceptron | `1` | 14 | 2026-05-12 | `perceptron/perceptron-mk1` |
| 253 | R1 0528 | DeepSeek | `1` | 7 | 2025-05-28 | `deepseek/deepseek-r1-0528` |

### 1.1 Foundational Humility Award (lowest GI)

| Model | Vendor | GI | Listed |
| :-- | :-- | --: | :-- |
| Aion-RP 1.0 (8B) | AionLabs | `1.0` | 2025-02-04 |
| Beam 1.0 501B A23B | Reflection | `1.0` | 2026-10-16 |
| Ember-1 | Fireworks | `1` | 2026-09-24 |
| ERNIE-Light-DT-1.0 | Baidu | `1.0` | 2026-11-10 |
| Juice 1 | MagicPath | `1` | 2026-12-15 |
| Nova Lite 1.0 | Amazon | `1.0` | 2024-12-05 |
| Nova Micro 1.0 | Amazon | `1.0` | 2024-12-05 |
| Nova Pro 1.0 | Amazon | `1.0` | 2024-12-05 |
| Particle-1 | Particle AI | `1` | 2026-10-28 |
| Perceptron Mk1 | Perceptron | `1` | 2026-05-12 |

## 2. Track B: Nomenclature Length (NL) ↑

All 307 evaluated models, ranked by the character count of their canonical name. Ties share a rank.
Bar chart of every model: [`figures/full_nl.svg`](figures/full_nl.svg).

| Rank | Model | Vendor | NL | GI | Slug |
| --: | :-- | :-- | --: | --: | :-- |
| 🥇 1 | Gemini 3.1 Pro Preview Custom Tools | Google | 35 | `3.1` | `google/gemini-3.1-pro-preview-customtools` |
| 🥈 2 | Gemini 3.1 Flash Lite Preview | Google | 29 | `3.1` | `google/gemini-3.1-flash-lite-preview` |
| 🥈 2 | Qwen3 235B A22B Instruct 2507 | Qwen | 29 | `3` | `qwen/qwen3-235b-a22b-2507` |
| 4 | DeepSeek V4 Flash Vision Exp | DeepSeek | 28 | `4` | `deepseek/deepseek-v4-flash-vision-exp` |
| 4 | Qwen3 Coder 30B A3B Instruct | Qwen | 28 | `3` | `qwen/qwen3-coder-30b-a3b-instruct` |
| 6 | Qwen3 30B A3B Instruct 2507 | Qwen | 27 | `3` | `qwen/qwen3-30b-a3b-instruct-2507` |
| 6 | Qwen3 Next 80B A3B Instruct | Qwen | 27 | `3` | `qwen/qwen3-next-80b-a3b-instruct` |
| 6 | Qwen3 VL 235B A22B Instruct | Qwen | 27 | `3` | `qwen/qwen3-vl-235b-a22b-instruct` |
| 9 | Qwen2.5 Coder 32B Instruct | Qwen | 26 | `2.5` | `qwen/qwen-2.5-coder-32b-instruct` |
| 10 | Qwen3 VL 30B A3B Instruct | Qwen | 25 | `3` | `qwen/qwen3-vl-30b-a3b-instruct` |
| 11 | DeepSeek V4.1 Flash 1017 | DeepSeek | 24 | `4.1` | `deepseek/deepseek-v4.1-flash-1017` |
| 11 | DeepSeek V4.1 Flash 1214 | DeepSeek | 24 | `4.1` | `deepseek/deepseek-v4.1-flash-1214` |
| 11 | GPT-4o-mini (2024-07-18) | OpenAI | 24 | `4` | `openai/gpt-4o-mini-2024-07-18` |
| 11 | MiMo-V2.6-Pro-UltraSpeed | Xiaomi | 24 | `2.6` | `xiaomi/mimo-v2.6-pro-ultraspeed` |
| 15 | ERNIE-5.5-Flash-Preview | Baidu | 23 | `5.5` | `baidu/ernie-5.5-flash-preview` |
| 15 | Nemotron 3 Nano 30B A3B | NVIDIA | 23 | `3` | `nvidia/nemotron-3-nano-30b-a3b` |
| 15 | Qwen2.5 VL 72B Instruct | Qwen | 23 | `2.5` | `qwen/qwen2.5-vl-72b-instruct` |
| 15 | Qwen3.5 Plus 2026-02-15 | Qwen | 23 | `3.5` | `qwen/qwen3.5-plus-02-15` |
| 15 | Qwen3.5 Plus 2026-04-20 | Qwen | 23 | `3.5` | `qwen/qwen3.5-plus-20260420` |
| 15 | Solar Pro 4 Contributor | Upstage | 23 | `4` | `upstage/solar-pro-4-contributor` |
| 21 | DeepSeek V3.1 Terminus | DeepSeek | 22 | `3.1` | `deepseek/deepseek-v3.1-terminus` |
| 21 | DeepSeek V4 Flash 0423 | DeepSeek | 22 | `4` | `deepseek/deepseek-v4-flash` |
| 21 | DeepSeek V4 Flash 0731 | DeepSeek | 22 | `4` | `deepseek/deepseek-v4-flash-0731` |
| 21 | Gemini 3 Flash Preview | Google | 22 | `3` | `google/gemini-3-flash-preview` |
| 21 | Gemini 3.1 Pro Preview | Google | 22 | `3.1` | `google/gemini-3.1-pro-preview` |
| 21 | Llama 3.1 70B Instruct | Meta | 22 | `3.1` | `meta-llama/llama-3.1-70b-instruct` |
| 21 | Llama 3.3 70B Instruct | Meta | 22 | `3.3` | `meta-llama/llama-3.3-70b-instruct` |
| 21 | Nemotron 3.5 Lightning | NVIDIA | 22 | `3.5` | `nvidia/nemotron-3.5-lightning` |
| 21 | Voxtral Small 24B 2507 | Mistral | 22 | DNQ | `mistralai/voxtral-small-24b-2507` |
| 30 | Command R7B (12-2024) | Cohere | 21 | DNQ | `cohere/command-r7b-12-2024` |
| 30 | DeepSeek R1T2 Chimera | TNG | 21 | `2` | `tngtech/deepseek-r1t2-chimera` |
| 30 | Gemini 2.5 Flash Lite | Google | 21 | `2.5` | `google/gemini-2.5-flash-lite` |
| 30 | Gemini 3.1 Flash Lite | Google | 21 | `3.1` | `google/gemini-3.1-flash-lite` |
| 30 | Gemini 3.5 Flash Lite | Google | 21 | `3.5` | `google/gemini-3.5-flash-lite` |
| 30 | gpt-oss-safeguard-20b | OpenAI | 21 | DNQ | `openai/gpt-oss-safeguard-20b` |
| 30 | Grok 4.20 Multi-Agent | SpaceXSI | 21 | `4.20` | `x-ai/grok-4.20-multi-agent` |
| 30 | Llama 3.1 8B Instruct | Meta | 21 | `3.1` | `meta-llama/llama-3.1-8b-instruct` |
| 30 | Llama 3.2 3B Instruct | Meta | 21 | `3.2` | `meta-llama/llama-3.2-3b-instruct` |
| 30 | Mistral Small 3.1 24B | Mistral | 21 | `3.1` | `mistralai/mistral-small-3.1-24b-instruct` |
| 30 | Mistral Small 3.2 24B | Mistral | 21 | `3.2` | `mistralai/mistral-small-3.2-24b-instruct` |
| 30 | Nemotron 3.5 Super VL | NVIDIA | 21 | `3.5` | `nvidia/nemotron-3.5-super-vl` |
| 30 | Qwen3 Coder 480B A35B | Qwen | 21 | `3` | `qwen/qwen3-coder` |
| 43 | Command R+ (08-2024) | Cohere | 20 | DNQ | `cohere/command-r-plus-08-2024` |
| 43 | DeepSeek V4 Pro 0423 | DeepSeek | 20 | `4` | `deepseek/deepseek-v4-pro` |
| 43 | DeepSeek V4 Pro 0813 | DeepSeek | 20 | `4` | `deepseek/deepseek-v4-pro-0813` |
| 43 | GLM 5.3 FlashX Legal | Z.ai | 20 | `5.3` | `z-ai/glm-5.3-flashx-legal` |
| 43 | LingSante 3.1 Air VL | inclusionAI | 20 | `3.1` | `inclusionai/lingsante-3.1-air-vl` |
| 43 | MiMo-V2.6-Flash-MOPD | Xiaomi | 20 | `2.6` | `xiaomi/mimo-v2.6-flash-mopd` |
| 43 | Ministral 3 14B 2512 | Mistral | 20 | `3` | `mistralai/ministral-14b-2512` |
| 43 | Mistral Large 3 2512 | Mistral | 20 | `3` | `mistralai/mistral-large-2512` |
| 43 | Nemotron 3 Nano Omni | NVIDIA | 20 | `3` | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` |
| 43 | Qwen2.5 72B Instruct | Qwen | 20 | `2.5` | `qwen/qwen-2.5-72b-instruct` |
| 43 | Qwen3 VL 8B Instruct | Qwen | 20 | `3` | `qwen/qwen3-vl-8b-instruct` |
| 43 | Ternary Bonsai 2 27B | PrismML | 20 | `2` | `prism-ml/ternary-bonsai-2-27b` |
| 55 | Command R (08-2024) | Cohere | 19 | DNQ | `cohere/command-r-08-2024` |
| 55 | DeepSeek V4.1 Flash | DeepSeek | 19 | `4.1` | `deepseek/deepseek-v4.1-flash` |
| 55 | GPT-4o (2024-05-13) | OpenAI | 19 | `4` | `openai/gpt-4o-2024-05-13` |
| 55 | GPT-4o (2024-08-06) | OpenAI | 19 | `4` | `openai/gpt-4o-2024-08-06` |
| 55 | GPT-4o (2024-11-20) | OpenAI | 19 | `4` | `openai/gpt-4o-2024-11-20` |
| 55 | Ministral 3 3B 2512 | Mistral | 19 | `3` | `mistralai/ministral-3b-2512` |
| 55 | Ministral 3 8B 2512 | Mistral | 19 | `3` | `mistralai/ministral-8b-2512` |
| 55 | Schematron V2 Small | Inference.net | 19 | `2` | `inference-net/schematron-v2-small` |
| 55 | Schematron V2 Turbo | Inference.net | 19 | `2` | `inference-net/schematron-v2-turbo` |
| 55 | Sonar Deep Research | Perplexity | 19 | DNQ | `perplexity/sonar-deep-research` |
| 55 | Sonar Reasoning Pro | Perplexity | 19 | DNQ | `perplexity/sonar-reasoning-pro` |
| 55 | Ternary Bonsai 2 9B | PrismML | 19 | `2` | `prism-ml/ternary-bonsai-2-9b` |
| 67 | Beam 1.0 501B A23B | Reflection | 18 | `1.0` | `reflection/beam-1.0-501b-a23b` |
| 67 | ERNIE-Light-DT-1.0 | Baidu | 18 | `1.0` | `baidu/ernie-light-dt-1.0-intl` |
| 67 | GPT-5.1-Codex-Mini | OpenAI | 18 | `5.1` | `openai/gpt-5.1-codex-mini` |
| 67 | Llama 3 8B Lunaris | Sao10K | 18 | `3` | `sao10k/l3-lunaris-8b` |
| 67 | MiniMax M3.1 Flash | MiniMax | 18 | `3.1` | `minimax/minimax-m3.1-flash` |
| 67 | Mistral Medium 3.5 | Mistral | 18 | `3.5` | `mistralai/mistral-medium-3-5` |
| 67 | Pixtral Large 2502 | Mistral | 18 | DNQ | `mistralai/pixtral-large-2502` |
| 67 | Qwen3.8 Max (0902) | Qwen | 18 | `3.8` | `qwen/qwen3.8-max-0902` |
| 67 | Qwen3.8 Omni Flash | Qwen | 18 | `3.8` | `qwen/qwen3.8-omni-flash` |
| 67 | Ripple 65B Preview | Ricursive | 18 | DNQ | `ricursiveai/ripple-65b-preview` |
| 77 | Claude Sonnet 4.5 | Anthropic | 17 | `4.5` | `anthropic/claude-sonnet-4.5` |
| 77 | Claude Sonnet 4.6 | Anthropic | 17 | `4.6` | `anthropic/claude-sonnet-4.6` |
| 77 | Claude Sonnet 5.5 | Anthropic | 17 | `5.5` | `anthropic/claude-sonnet-5.5` |
| 77 | DeepSeek V3.2 Exp | DeepSeek | 17 | `3.2` | `deepseek/deepseek-v3.2-exp` |
| 77 | Gemini 4 Hydrogen | Google | 17 | `4` | `google/gemini-4-hydrogen` |
| 77 | GPT-5.1-Codex-Max | OpenAI | 17 | `5.1` | `openai/gpt-5.1-codex-max` |
| 77 | GPT-5.6 Terra Pro | OpenAI | 17 | `5.6` | `openai/gpt-5.6-terra-pro` |
| 77 | GPT-6.1 Terra Pro | OpenAI | 17 | `6.1` | `openai/gpt-6.1-terra-pro` |
| 77 | GPT-6.2 Astra Pro | OpenAI | 17 | `6.2` | `openai/gpt-6.2-astra-pro` |
| 77 | Llama Guard 4 12B | Meta | 17 | `4` | `meta-llama/llama-guard-4-12b` |
| 77 | Qwen3 Coder Flash | Qwen | 17 | `3` | `qwen/qwen3-coder-flash` |
| 77 | Qwen3.5 397B A17B | Qwen | 17 | `3.5` | `qwen/qwen3.5-397b-a17b` |
| 77 | Qwen3.5-122B-A10B | Qwen | 17 | `3.5` | `qwen/qwen3.5-122b-a10b` |
| 77 | Qwen3.8 2.4T A95B | Qwen | 17 | `3.8` | `qwen/qwen3.8-2.4t-a95b` |
| 77 | Qwen3.8 Max Prime | Qwen | 17 | `3.8` | `qwen/qwen3.8-max-prime` |
| 92 | Aion-RP 1.0 (8B) | AionLabs | 16 | `1.0` | `aion-labs/aion-rp-llama-3.1-8b` |
| 92 | Claude Fable 5.1 | Anthropic | 16 | `5.1` | `anthropic/claude-fable-5.1` |
| 92 | Claude Fable 5.2 | Anthropic | 16 | `5.2` | `anthropic/claude-fable-5.2` |
| 92 | Claude Haiku 4.5 | Anthropic | 16 | `4.5` | `anthropic/claude-haiku-4.5` |
| 92 | Claude Haiku 5.5 | Anthropic | 16 | `5.5` | `anthropic/claude-haiku-5.5` |
| 92 | Cydonia 24B V4.1 | TheDrummer | 16 | `4.1` | `thedrummer/cydonia-24b-v4.1` |
| 92 | DeepSeek V3 0324 | DeepSeek | 16 | `3` | `deepseek/deepseek-chat-v3-0324` |
| 92 | Gemini 3.5 Flash | Google | 16 | `3.5` | `google/gemini-3.5-flash` |
| 92 | Gemini 3.6 Flash | Google | 16 | `3.6` | `google/gemini-3.6-flash` |
| 92 | Gemini 3.7 Flash | Google | 16 | `3.7` | `google/gemini-3.7-flash` |
| 92 | Gemini 3.8 Flash | Google | 16 | `3.8` | `google/gemini-3.8-flash` |
| 92 | GPT-5.6 Luna Pro | OpenAI | 16 | `5.6` | `openai/gpt-5.6-luna-pro` |
| 92 | Llama 4 Maverick | Meta | 16 | `4` | `meta-llama/llama-4-maverick` |
| 92 | Muse Glimmer 30B | Meta | 16 | DNQ | `meta/muse-glimmer-30b` |
| 92 | Nemotron 3 Super | NVIDIA | 16 | `3` | `nvidia/nemotron-3-super-120b-a12b` |
| 92 | Nemotron 3 Ultra | NVIDIA | 16 | `3` | `nvidia/nemotron-3-ultra-550b-a55b` |
| 92 | Perceptron Mk1.5 | Perceptron | 16 | `1.5` | `perceptron/perceptron-mk1.5` |
| 92 | Qwen3 Coder Next | Qwen | 16 | `3` | `qwen/qwen3-coder-next` |
| 92 | Sonar Pro Search | Perplexity | 16 | DNQ | `perplexity/sonar-pro-search` |
| 111 | Claude Opus 4.1 | Anthropic | 15 | `4.1` | `anthropic/claude-opus-4.1` |
| 111 | Claude Opus 4.5 | Anthropic | 15 | `4.5` | `anthropic/claude-opus-4.5` |
| 111 | Claude Opus 4.6 | Anthropic | 15 | `4.6` | `anthropic/claude-opus-4.6` |
| 111 | Claude Opus 4.7 | Anthropic | 15 | `4.7` | `anthropic/claude-opus-4.7` |
| 111 | Claude Opus 4.8 | Anthropic | 15 | `4.8` | `anthropic/claude-opus-4.8` |
| 111 | Claude Opus 5.5 | Anthropic | 15 | `5.5` | `anthropic/claude-opus-5.5` |
| 111 | Claude Sonnet 5 | Anthropic | 15 | `5` | `anthropic/claude-sonnet-5` |
| 111 | Gemini 4 Carbon | Google | 15 | `4` | `google/gemini-4-carbon` |
| 111 | Gemma 4 26B A4B | Google | 15 | `4` | `google/gemma-4-26b-a4b-it` |
| 111 | GPT Chat Latest | OpenAI | 15 | DNQ | `openai/gpt-chat-latest` |
| 111 | GPT-5.6 Sol Pro | OpenAI | 15 | `5.6` | `openai/gpt-5.6-sol-pro` |
| 111 | GPT-6 Astra Pro | OpenAI | 15 | `6` | `openai/gpt-6-astra-pro` |
| 111 | GPT-6.1 Sol Pro | OpenAI | 15 | `6.1` | `openai/gpt-6.1-sol-pro` |
| 111 | GPT-6.2 Sol Pro | OpenAI | 15 | `6.2` | `openai/gpt-6.2-sol-pro` |
| 111 | Inkling 2 Small | Thinking Machines | 15 | `2` | `thinkingmachines/inkling-2-small` |
| 111 | Mi:dm K 3.0 Pro | KT | 15 | `3.0` | `kt/midm-k-3.0-pro` |
| 111 | MiMo-V2.6-Flash | Xiaomi | 15 | `2.6` | `xiaomi/mimo-v2.6-flash` |
| 111 | Mistral 5 Flash | Mistral | 15 | `5` | `mistralai/mistral-5-flash` |
| 111 | Mistral Large 4 | Mistral | 15 | `4` | `mistralai/mistral-large-4-0` |
| 111 | Mistral Small 3 | Mistral | 15 | `3` | `mistralai/mistral-small-24b-instruct-2501` |
| 111 | Mistral Small 4 | Mistral | 15 | `4` | `mistralai/mistral-small-2603` |
| 111 | Muse Spark Open | Meta | 15 | DNQ | `meta/muse-spark-open` |
| 111 | Qwen3.5-35B-A3B | Qwen | 15 | `3.5` | `qwen/qwen3.5-35b-a3b` |
| 111 | Qwen3.6 35B A3B | Qwen | 15 | `3.6` | `qwen/qwen3.6-35b-a3b` |
| 135 | Claude Fable 5 | Anthropic | 14 | `5` | `anthropic/claude-fable-5` |
| 135 | Codestral 2508 | Mistral | 14 | DNQ | `mistralai/codestral-2508` |
| 135 | Gemini 4 Argon | Google | 14 | `4` | `google/gemini-4-argon` |
| 135 | GLM 5.3 FlashX | Z.ai | 14 | `5.3` | `z-ai/glm-5.3-flashx` |
| 135 | GPT-6 Luna Pro | OpenAI | 14 | `6` | `openai/gpt-6-luna-pro` |
| 135 | Granite 4.2 8B | IBM | 14 | `4.2` | `ibm-granite/granite-4.2-8b` |
| 135 | Hy-MT2-30B-A3B | Tencent | 14 | `2` | `tencent/hy-mt2-30b-a3b` |
| 135 | Inkling 2 Mini | Thinking Machines | 14 | `2` | `thinkingmachines/inkling-2-mini` |
| 135 | Kimi K2.7 Code | MoonshotAI | 14 | `2.7` | `moonshotai/kimi-k2.7-code` |
| 135 | LFM2.5-24B-A2B | LiquidAI | 14 | `2.5` | `liquid/lfm-2.5-24b-a2b` |
| 135 | Ling 3.0 Flash | inclusionAI | 14 | `3.0` | `inclusionai/ling-3.0-flash` |
| 135 | Ling 3.1 Flash | inclusionAI | 14 | `3.1` | `inclusionai/ling-3.1-flash` |
| 135 | Ling 3.2 Flash | inclusionAI | 14 | `3.2` | `inclusionai/ling-3.2-flash` |
| 135 | Mistral 5 Nano | Mistral | 14 | `5` | `mistralai/mistral-5-nano` |
| 135 | Morph V3 Large | Morph | 14 | `3` | `morph/morph-v3-large` |
| 135 | Muse Ember 1.1 | Meta | 14 | `1.1` | `meta/muse-ember-1.1` |
| 135 | Muse Spark 1.1 | Meta | 14 | `1.1` | `meta/muse-spark-1.1` |
| 135 | Muse Spark 1.2 | Meta | 14 | `1.2` | `meta/muse-spark-1.2` |
| 135 | Muse Spark 1.3 | Meta | 14 | `1.3` | `meta/muse-spark-1.3` |
| 135 | Nova Micro 1.0 | Amazon | 14 | `1.0` | `amazon/nova-micro-v1` |
| 135 | Perceptron Mk1 | Perceptron | 14 | `1` | `perceptron/perceptron-mk1` |
| 135 | Relace Apply 3 | Relace | 14 | `3` | `relace/relace-apply-3` |
| 135 | Seed 2.1 Turbo | ByteDance Seed | 14 | `2.1` | `bytedance-seed/seed-2-1-turbo` |
| 135 | Skyfall 36B V2 | TheDrummer | 14 | `2` | `thedrummer/skyfall-36b-v2` |
| 135 | Solar Mini 4.5 | Upstage | 14 | `4.5` | `upstage/solar-mini-4-5` |
| 135 | Step 3.7 Flash | StepFun | 14 | `3.7` | `stepfun/step-3.7-flash` |
| 135 | UnslopNemo 12B | TheDrummer | 14 | DNQ | `thedrummer/unslopnemo-12b` |
| 162 | Aion 3.5 Mini | AionLabs | 13 | `3.5` | `aion-labs/aion-3.5-mini` |
| 162 | Aion-3.0-Mini | AionLabs | 13 | `3.0` | `aion-labs/aion-3.0-mini` |
| 162 | Claude Opus 5 | Anthropic | 13 | `5` | `anthropic/claude-opus-5` |
| 162 | DaisyRose 27B | RadixArk | 13 | DNQ | `radixark/daisyrose-27b` |
| 162 | DeepSeek V3.1 | DeepSeek | 13 | `3.1` | `deepseek/deepseek-chat-v3.1` |
| 162 | DeepSeek V3.2 | DeepSeek | 13 | `3.2` | `deepseek/deepseek-v3.2` |
| 162 | Fugu Ultra v2 | Sakana | 13 | `2` | `sakana/fugu-ultra-v2` |
| 162 | Gemini 4 Neon | Google | 13 | `4` | `google/gemini-4-neon` |
| 162 | Gemini Helium | Google | 13 | DNQ | `google/gemini-helium` |
| 162 | GLM 4.7 Flash | Z.ai | 13 | `4.7` | `z-ai/glm-4.7-flash` |
| 162 | GLM 5.3 Flash | Z.ai | 13 | `5.3` | `z-ai/glm-5.3-flash` |
| 162 | GLM 5.3 Prime | Z.ai | 13 | `5.3` | `z-ai/glm-5.3-prime` |
| 162 | GPT-5.1-Codex | OpenAI | 13 | `5.1` | `openai/gpt-5.1-codex` |
| 162 | GPT-5.2-Codex | OpenAI | 13 | `5.2` | `openai/gpt-5.2-codex` |
| 162 | GPT-5.3-Codex | OpenAI | 13 | `5.3` | `openai/gpt-5.3-codex` |
| 162 | GPT-5.6 Terra | OpenAI | 13 | `5.6` | `openai/gpt-5.6-terra` |
| 162 | GPT-6 Sol Pro | OpenAI | 13 | `6` | `openai/gpt-6-sol-pro` |
| 162 | GPT-6.1 Terra | OpenAI | 13 | `6.1` | `openai/gpt-6.1-terra` |
| 162 | GPT-6.2 Astra | OpenAI | 13 | `6.2` | `openai/gpt-6.2-astra` |
| 162 | GPT-6.3 Astra | OpenAI | 13 | `6.3` | `openai/gpt-6.3-astra` |
| 162 | Hermes 4 405B | Nous | 13 | `4` | `nousresearch/hermes-4-405b` |
| 162 | Inkling Small | Thinking Machines | 13 | DNQ | `thinkingmachines/inkling-small` |
| 162 | Kimi K3.1 Pro | MoonshotAI | 13 | `3.1` | `moonshotai/kimi-k3.1-pro` |
| 162 | Llama 4 Scout | Meta | 13 | `4` | `meta-llama/llama-4-scout` |
| 162 | MiMo-V2.6-Pro | Xiaomi | 13 | `2.6` | `xiaomi/mimo-v2.6-pro` |
| 162 | Morph V3 Fast | Morph | 13 | `3` | `morph/morph-v3-fast` |
| 162 | Nova Lite 1.0 | Amazon | 13 | `1.0` | `amazon/nova-lite-v1` |
| 162 | Qwen3 30B A3B | Qwen | 13 | `3` | `qwen/qwen3-30b-a3b` |
| 162 | Qwen3.5-Flash | Qwen | 13 | `3.5` | `qwen/qwen3.5-flash-02-23` |
| 162 | Qwen3.6 Flash | Qwen | 13 | `3.6` | `qwen/qwen3.6-flash` |
| 162 | Qwen3.7 Flash | Qwen | 13 | `3.7` | `qwen/qwen3.7-flash` |
| 162 | Qwen3.8 Flash | Qwen | 13 | `3.8` | `qwen/qwen3.8-flash` |
| 162 | Qwen4 35B A3B | Qwen | 13 | `4` | `qwen/qwen4-35b-a3b` |
| 162 | Relace Search | Relace | 13 | DNQ | `relace/relace-search` |
| 162 | Sakana Namazu | Sakana | 13 | DNQ | `sakana/sakana-namazu` |
| 162 | Seed-2.0-Lite | ByteDance Seed | 13 | `2.0` | `bytedance-seed/seed-2.0-lite` |
| 162 | Seed-2.0-Mini | ByteDance Seed | 13 | `2.0` | `bytedance-seed/seed-2.0-mini` |
| 162 | Toolcall Fast | ScaleDown | 13 | DNQ | `scaledown/toolcall-fast` |
| 200 | GLM 5V Turbo | Z.ai | 12 | `5` | `z-ai/glm-5v-turbo` |
| 200 | GPT-4.1 Mini | OpenAI | 12 | `4.1` | `openai/gpt-4.1-mini` |
| 200 | GPT-4.1 Nano | OpenAI | 12 | `4.1` | `openai/gpt-4.1-nano` |
| 200 | GPT-5.4 Mini | OpenAI | 12 | `5.4` | `openai/gpt-5.4-mini` |
| 200 | GPT-5.4 Nano | OpenAI | 12 | `5.4` | `openai/gpt-5.4-nano` |
| 200 | GPT-5.6 Luna | OpenAI | 12 | `5.6` | `openai/gpt-5.6-luna` |
| 200 | gpt-oss-120b | OpenAI | 12 | DNQ | `openai/gpt-oss-120b` |
| 200 | Ling 3.2 Air | inclusionAI | 12 | `3.2` | `inclusionai/ling-3.2-air` |
| 200 | MiniMax M2.5 | MiniMax | 12 | `2.5` | `minimax/minimax-m2.5` |
| 200 | MiniMax M2.7 | MiniMax | 12 | `2.7` | `minimax/minimax-m2.7` |
| 200 | Mistral Nemo | Mistral | 12 | DNQ | `mistralai/mistral-nemo` |
| 200 | MythoMax 13B | gryphe | 12 | DNQ | `gryphe/mythomax-l2-13b` |
| 200 | Nova Pro 1.0 | Amazon | 12 | `1.0` | `amazon/nova-pro-v1` |
| 200 | Qwen3.6 Plus | Qwen | 12 | `3.6` | `qwen/qwen3.6-plus` |
| 200 | Qwen3.7 Plus | Qwen | 12 | `3.7` | `qwen/qwen3.7-plus` |
| 200 | Reka Flash 3 | rekaai | 12 | `3` | `rekaai/reka-flash-3` |
| 216 | Amazon Ergo | Amazon | 11 | DNQ | `amazon/ergo-1.0` |
| 216 | DeepSeek V3 | DeepSeek | 11 | `3` | `deepseek/deepseek-chat` |
| 216 | Gemma 2 27B | Google | 11 | `2` | `google/gemma-2-27b-it` |
| 216 | Gemma 3 12B | Google | 11 | `3` | `google/gemma-3-12b-it` |
| 216 | Gemma 3 27B | Google | 11 | `3` | `google/gemma-3-27b-it` |
| 216 | Gemma 4 31B | Google | 11 | `4` | `google/gemma-4-31b-it` |
| 216 | GLM 4.5 Air | Z.ai | 11 | `4.5` | `z-ai/glm-4.5-air` |
| 216 | GPT-4o-mini | OpenAI | 11 | `4` | `openai/gpt-4o-mini` |
| 216 | GPT-5.2 Pro | OpenAI | 11 | `5.2` | `openai/gpt-5.2-pro` |
| 216 | GPT-5.4 Pro | OpenAI | 11 | `5.4` | `openai/gpt-5.4-pro` |
| 216 | GPT-5.5 Pro | OpenAI | 11 | `5.5` | `openai/gpt-5.5-pro` |
| 216 | GPT-5.6 Sol | OpenAI | 11 | `5.6` | `openai/gpt-5.6-sol` |
| 216 | GPT-6 Astra | OpenAI | 11 | `6` | `openai/gpt-6-astra` |
| 216 | GPT-6.1 Sol | OpenAI | 11 | `6.1` | `openai/gpt-6.1-sol` |
| 216 | GPT-6.2 Sol | OpenAI | 11 | `6.2` | `openai/gpt-6.2-sol` |
| 216 | gpt-oss-20b | OpenAI | 11 | DNQ | `openai/gpt-oss-20b` |
| 216 | Hy-MT2-1.8B | Tencent | 11 | `2` | `tencent/hy-mt2-1.8b` |
| 216 | INTELLECT-4 | Prime Intellect | 11 | `4` | `prime-intellect/intellect-4` |
| 216 | Muse Wonder | Meta | 11 | DNQ | `meta/muse-wonder` |
| 216 | Nova 2 Lite | Amazon | 11 | `2` | `amazon/nova-2-lite-v1` |
| 216 | Qwen3.5-27B | Qwen | 11 | `3.5` | `qwen/qwen3.5-27b` |
| 216 | Qwen3.6 27B | Qwen | 11 | `3.6` | `qwen/qwen3.6-27b` |
| 216 | Qwen3.7 Max | Qwen | 11 | `3.7` | `qwen/qwen3.7-max` |
| 216 | Qwen3.8 27B | Qwen | 11 | `3.8` | `qwen/qwen3.8-27b` |
| 216 | Solar Pro 4 | Upstage | 11 | `4` | `upstage/solar-pro4` |
| 241 | Command A+ | Cohere | 10 | DNQ | `cohere/command-a-plus` |
| 241 | Fugu Ultra | Sakana | 10 | DNQ | `sakana/fugu-ultra` |
| 241 | Gemma 3 4B | Google | 10 | `3` | `google/gemma-3-4b-it` |
| 241 | GPT-5 Mini | OpenAI | 10 | `5` | `openai/gpt-5-mini` |
| 241 | GPT-5 Nano | OpenAI | 10 | `5` | `openai/gpt-5-nano` |
| 241 | GPT-6 Luna | OpenAI | 10 | `6` | `openai/gpt-6-luna` |
| 241 | MiniMax M3 | MiniMax | 10 | `3` | `minimax/minimax-m3` |
| 241 | MiniMax M4 | MiniMax | 10 | `4` | `minimax/minimax-m4` |
| 241 | Muse Ember | Meta | 10 | DNQ | `meta/muse-ember` |
| 241 | Palmyra X5 | Writer | 10 | `5` | `writer/palmyra-x5` |
| 241 | Particle-1 | Particle AI | 10 | `1` | `particle-ai/particle-1` |
| 241 | Qwen3.5-9B | Qwen | 10 | `3.5` | `qwen/qwen3.5-9b` |
| 241 | UI-TARS 7B | ByteDance | 10 | DNQ | `bytedance/ui-tars-1.5-7b` |
| 241 | Uncensored | Venice | 10 | DNQ | `cognitivecomputations/dolphin-mistral-24b-venice-edition` |
| 255 | Command A | Cohere | 9 | DNQ | `cohere/command-a` |
| 255 | Flint 1.1 | Recursive | 9 | `1.1` | `recursive/flint-v1.1` |
| 255 | GPT-6 Sol | OpenAI | 9 | `6` | `openai/gpt-6-sol` |
| 255 | Grok 4.20 | SpaceXSI | 9 | `4.20` | `x-ai/grok-4.20` |
| 255 | Hy-MT2-7B | Tencent | 9 | `2` | `tencent/hy-mt2-7b` |
| 255 | Hy4 flash | Tencent | 9 | `4` | `tencent/hy4-flash` |
| 255 | Kimi K2.5 | MoonshotAI | 9 | `2.5` | `moonshotai/kimi-k2.5` |
| 255 | Kimi K2.6 | MoonshotAI | 9 | `2.6` | `moonshotai/kimi-k2.6` |
| 255 | LFM3-1.7B | LiquidAI | 9 | `3` | `liquid/lfm-3-1.7b` |
| 255 | Qwen-Plus | Qwen | 9 | DNQ | `qwen/qwen-plus` |
| 255 | Qwen3 14B | Qwen | 9 | `3` | `qwen/qwen3-14b` |
| 255 | Qwen3 32B | Qwen | 9 | `3` | `qwen/qwen3-32b` |
| 255 | Qwen4 Max | Qwen | 9 | `4` | `qwen/qwen4-max` |
| 255 | Reka Edge | rekaai | 9 | DNQ | `rekaai/reka-edge` |
| 255 | Sonar Pro | Perplexity | 9 | DNQ | `perplexity/sonar-pro` |
| 255 | Summarize | ScaleDown | 9 | DNQ | `scaledown/summarize` |
| 271 | Aion 3.5 | AionLabs | 8 | `3.5` | `aion-labs/aion-3.5` |
| 271 | Aion-2.0 | AionLabs | 8 | `2.0` | `aion-labs/aion-2.0` |
| 271 | Aion-3.0 | AionLabs | 8 | `3.0` | `aion-labs/aion-3.0` |
| 271 | Fugu Max | Sakana | 8 | DNQ | `sakana/fugu-max` |
| 271 | GLM 4.6V | Z.ai | 8 | `4.6` | `z-ai/glm-4.6v` |
| 271 | Grok 4.3 | SpaceXSI | 8 | `4.3` | `x-ai/grok-4.3` |
| 271 | Grok 4.5 | SpaceXSI | 8 | `4.5` | `x-ai/grok-4.5` |
| 271 | Grok 4.6 | SpaceXSI | 8 | `4.6` | `x-ai/grok-4.6` |
| 271 | Grok 4.7 | SpaceXSI | 8 | `4.7` | `x-ai/grok-4.7` |
| 271 | Toolcall | ScaleDown | 8 | DNQ | `scaledown/toolcall` |
| 281 | Ember-1 | Fireworks | 7 | `1` | `fireworks/ember-1` |
| 281 | Extract | ScaleDown | 7 | DNQ | `scaledown/extract` |
| 281 | Glimpse | Elorian | 7 | DNQ | `elorian/glimpse` |
| 281 | GLM 4.6 | Z.ai | 7 | `4.6` | `z-ai/glm-4.6` |
| 281 | GLM 4.7 | Z.ai | 7 | `4.7` | `z-ai/glm-4.7` |
| 281 | GLM 5.1 | Z.ai | 7 | `5.1` | `z-ai/glm-5.1` |
| 281 | GLM 5.2 | Z.ai | 7 | `5.2` | `z-ai/glm-5.2` |
| 281 | GLM 5.3 | Z.ai | 7 | `5.3` | `z-ai/glm-5.3` |
| 281 | GLM 5.4 | Z.ai | 7 | `5.4` | `z-ai/glm-5.4` |
| 281 | GPT-4.1 | OpenAI | 7 | `4.1` | `openai/gpt-4.1` |
| 281 | GPT-5.1 | OpenAI | 7 | `5.1` | `openai/gpt-5.1` |
| 281 | GPT-5.2 | OpenAI | 7 | `5.2` | `openai/gpt-5.2` |
| 281 | GPT-5.4 | OpenAI | 7 | `5.4` | `openai/gpt-5.4` |
| 281 | GPT-5.5 | OpenAI | 7 | `5.5` | `openai/gpt-5.5` |
| 281 | Inkling | Thinking Machines | 7 | DNQ | `thinkingmachines/inkling` |
| 281 | Juice 1 | MagicPath | 7 | `1` | `juice/juice-1` |
| 281 | Kimi K3 | MoonshotAI | 7 | `3` | `moonshotai/kimi-k3` |
| 281 | Motif 3 | Motif Technologies | 7 | `3` | `motif-technologies/motif-3` |
| 281 | R1 0528 | DeepSeek | 7 | `1` | `deepseek/deepseek-r1-0528` |
| 300 | GPT-4o | OpenAI | 6 | `4` | `openai/gpt-4o` |
| 300 | Nex-IC | Nex AGI | 6 | DNQ | `nex-agi/nex-ic` |
| 300 | Step 5 | StepFun | 6 | `5` | `stepfun/step-5` |
| 303 | GLM 5 | Z.ai | 5 | `5` | `z-ai/glm-5` |
| 303 | GPT-5 | OpenAI | 5 | `5` | `openai/gpt-5` |
| 303 | Phi 4 | Microsoft | 5 | `4` | `microsoft/phi-4` |
| 303 | Sonar | Perplexity | 5 | DNQ | `perplexity/sonar` |
| 307 | Hy4 | Tencent | 3 | `4` | `tencent/hy4` |

### 2.1 Brevity Prize (shortest names)

| Model | Vendor | NL |
| :-- | :-- | --: |
| Hy4 | Tencent | 3 |
| GLM 5 | Z.ai | 5 |
| GPT-5 | OpenAI | 5 |
| Phi 4 | Microsoft | 5 |
| Sonar | Perplexity | 5 |
| GPT-4o | OpenAI | 6 |
| Nex-IC | Nex AGI | 6 |
| Step 5 | StepFun | 6 |
| Ember-1 | Fireworks | 7 |
| Extract | ScaleDown | 7 |

## 3. Auxiliary Track: Nomenclatural Efficiency (NE = GI / NL) ↑

Generations delivered per character of name. All 263 GI-qualified models.

| Rank | Model | Vendor | GI | NL | NE |
| --: | :-- | :-- | --: | --: | --: |
| 🥇 1 | Hy4 | Tencent | `4` | 3 | 1.3333 |
| 🥈 2 | GLM 5 | Z.ai | `5` | 5 | 1.0000 |
| 🥈 2 | GPT-5 | OpenAI | `5` | 5 | 1.0000 |
| 4 | Step 5 | StepFun | `5` | 6 | 0.8333 |
| 5 | Phi 4 | Microsoft | `4` | 5 | 0.8000 |
| 6 | GPT-5.5 | OpenAI | `5.5` | 7 | 0.7857 |
| 7 | GLM 5.4 | Z.ai | `5.4` | 7 | 0.7714 |
| 7 | GPT-5.4 | OpenAI | `5.4` | 7 | 0.7714 |
| 9 | GLM 5.3 | Z.ai | `5.3` | 7 | 0.7571 |
| 10 | GLM 5.2 | Z.ai | `5.2` | 7 | 0.7429 |
| 10 | GPT-5.2 | OpenAI | `5.2` | 7 | 0.7429 |
| 12 | GLM 5.1 | Z.ai | `5.1` | 7 | 0.7286 |
| 12 | GPT-5.1 | OpenAI | `5.1` | 7 | 0.7286 |
| 14 | GLM 4.7 | Z.ai | `4.7` | 7 | 0.6714 |
| 15 | GPT-4o | OpenAI | `4` | 6 | 0.6667 |
| 15 | GPT-6 Sol | OpenAI | `6` | 9 | 0.6667 |
| 17 | GLM 4.6 | Z.ai | `4.6` | 7 | 0.6571 |
| 18 | GPT-6 Luna | OpenAI | `6` | 10 | 0.6000 |
| 19 | Grok 4.7 | SpaceXSI | `4.7` | 8 | 0.5875 |
| 20 | GPT-4.1 | OpenAI | `4.1` | 7 | 0.5857 |
| 21 | GLM 4.6V | Z.ai | `4.6` | 8 | 0.5750 |
| 21 | Grok 4.6 | SpaceXSI | `4.6` | 8 | 0.5750 |
| 23 | GPT-6.2 Sol | OpenAI | `6.2` | 11 | 0.5636 |
| 24 | Grok 4.5 | SpaceXSI | `4.5` | 8 | 0.5625 |
| 25 | GPT-6.1 Sol | OpenAI | `6.1` | 11 | 0.5545 |
| 26 | GPT-6 Astra | OpenAI | `6` | 11 | 0.5455 |
| 27 | Grok 4.3 | SpaceXSI | `4.3` | 8 | 0.5375 |
| 28 | GPT-5.6 Sol | OpenAI | `5.6` | 11 | 0.5091 |
| 29 | GPT-5 Mini | OpenAI | `5` | 10 | 0.5000 |
| 29 | GPT-5 Nano | OpenAI | `5` | 10 | 0.5000 |
| 29 | GPT-5.5 Pro | OpenAI | `5.5` | 11 | 0.5000 |
| 29 | Palmyra X5 | Writer | `5` | 10 | 0.5000 |
| 33 | GPT-5.4 Pro | OpenAI | `5.4` | 11 | 0.4909 |
| 34 | GPT-6.3 Astra | OpenAI | `6.3` | 13 | 0.4846 |
| 35 | GPT-6.2 Astra | OpenAI | `6.2` | 13 | 0.4769 |
| 36 | GPT-5.2 Pro | OpenAI | `5.2` | 11 | 0.4727 |
| 37 | GPT-6.1 Terra | OpenAI | `6.1` | 13 | 0.4692 |
| 38 | GPT-5.6 Luna | OpenAI | `5.6` | 12 | 0.4667 |
| 38 | Grok 4.20 | SpaceXSI | `4.20` | 9 | 0.4667 |
| 40 | GPT-6 Sol Pro | OpenAI | `6` | 13 | 0.4615 |
| 41 | GPT-5.4 Mini | OpenAI | `5.4` | 12 | 0.4500 |
| 41 | GPT-5.4 Nano | OpenAI | `5.4` | 12 | 0.4500 |
| 43 | Hy4 flash | Tencent | `4` | 9 | 0.4444 |
| 43 | Qwen4 Max | Qwen | `4` | 9 | 0.4444 |
| 45 | Aion 3.5 | AionLabs | `3.5` | 8 | 0.4375 |
| 46 | GPT-5.6 Terra | OpenAI | `5.6` | 13 | 0.4308 |
| 47 | GPT-6 Luna Pro | OpenAI | `6` | 14 | 0.4286 |
| 47 | Kimi K3 | MoonshotAI | `3` | 7 | 0.4286 |
| 47 | Motif 3 | Motif Technologies | `3` | 7 | 0.4286 |
| 50 | GLM 5V Turbo | Z.ai | `5` | 12 | 0.4167 |
| 51 | GPT-6.2 Sol Pro | OpenAI | `6.2` | 15 | 0.4133 |
| 52 | GLM 4.5 Air | Z.ai | `4.5` | 11 | 0.4091 |
| 53 | GLM 5.3 Flash | Z.ai | `5.3` | 13 | 0.4077 |
| 53 | GLM 5.3 Prime | Z.ai | `5.3` | 13 | 0.4077 |
| 53 | GPT-5.3-Codex | OpenAI | `5.3` | 13 | 0.4077 |
| 56 | GPT-6.1 Sol Pro | OpenAI | `6.1` | 15 | 0.4067 |
| 57 | GPT-5.2-Codex | OpenAI | `5.2` | 13 | 0.4000 |
| 57 | GPT-6 Astra Pro | OpenAI | `6` | 15 | 0.4000 |
| 57 | MiniMax M4 | MiniMax | `4` | 10 | 0.4000 |
| 60 | GPT-5.1-Codex | OpenAI | `5.1` | 13 | 0.3923 |
| 61 | Claude Opus 5 | Anthropic | `5` | 13 | 0.3846 |
| 62 | GLM 5.3 FlashX | Z.ai | `5.3` | 14 | 0.3786 |
| 63 | Aion-3.0 | AionLabs | `3.0` | 8 | 0.3750 |
| 64 | GPT-5.6 Sol Pro | OpenAI | `5.6` | 15 | 0.3733 |
| 65 | Claude Opus 5.5 | Anthropic | `5.5` | 15 | 0.3667 |
| 66 | GPT-6.2 Astra Pro | OpenAI | `6.2` | 17 | 0.3647 |
| 67 | Gemma 4 31B | Google | `4` | 11 | 0.3636 |
| 67 | GPT-4o-mini | OpenAI | `4` | 11 | 0.3636 |
| 67 | INTELLECT-4 | Prime Intellect | `4` | 11 | 0.3636 |
| 67 | Solar Pro 4 | Upstage | `4` | 11 | 0.3636 |
| 71 | GLM 4.7 Flash | Z.ai | `4.7` | 13 | 0.3615 |
| 72 | GPT-6.1 Terra Pro | OpenAI | `6.1` | 17 | 0.3588 |
| 73 | Claude Fable 5 | Anthropic | `5` | 14 | 0.3571 |
| 73 | Mistral 5 Nano | Mistral | `5` | 14 | 0.3571 |
| 75 | GPT-5.6 Luna Pro | OpenAI | `5.6` | 16 | 0.3500 |
| 75 | Qwen3.5-9B | Qwen | `3.5` | 10 | 0.3500 |
| 77 | Qwen3.8 27B | Qwen | `3.8` | 11 | 0.3455 |
| 78 | Claude Haiku 5.5 | Anthropic | `5.5` | 16 | 0.3438 |
| 79 | GPT-4.1 Mini | OpenAI | `4.1` | 12 | 0.3417 |
| 79 | GPT-4.1 Nano | OpenAI | `4.1` | 12 | 0.3417 |
| 81 | Qwen3.7 Max | Qwen | `3.7` | 11 | 0.3364 |
| 82 | Claude Sonnet 5 | Anthropic | `5` | 15 | 0.3333 |
| 82 | LFM3-1.7B | LiquidAI | `3` | 9 | 0.3333 |
| 82 | Mistral 5 Flash | Mistral | `5` | 15 | 0.3333 |
| 82 | Qwen3 14B | Qwen | `3` | 9 | 0.3333 |
| 82 | Qwen3 32B | Qwen | `3` | 9 | 0.3333 |
| 87 | GPT-5.6 Terra Pro | OpenAI | `5.6` | 17 | 0.3294 |
| 88 | Qwen3.6 27B | Qwen | `3.6` | 11 | 0.3273 |
| 89 | Claude Fable 5.2 | Anthropic | `5.2` | 16 | 0.3250 |
| 90 | Claude Sonnet 5.5 | Anthropic | `5.5` | 17 | 0.3235 |
| 91 | Solar Mini 4.5 | Upstage | `4.5` | 14 | 0.3214 |
| 92 | Claude Opus 4.8 | Anthropic | `4.8` | 15 | 0.3200 |
| 93 | Claude Fable 5.1 | Anthropic | `5.1` | 16 | 0.3187 |
| 94 | Qwen3.5-27B | Qwen | `3.5` | 11 | 0.3182 |
| 95 | Claude Opus 4.7 | Anthropic | `4.7` | 15 | 0.3133 |
| 96 | Qwen3.7 Plus | Qwen | `3.7` | 12 | 0.3083 |
| 97 | Gemini 4 Neon | Google | `4` | 13 | 0.3077 |
| 97 | Hermes 4 405B | Nous | `4` | 13 | 0.3077 |
| 97 | Llama 4 Scout | Meta | `4` | 13 | 0.3077 |
| 97 | Qwen4 35B A3B | Qwen | `4` | 13 | 0.3077 |
| 101 | Claude Opus 4.6 | Anthropic | `4.6` | 15 | 0.3067 |
| 102 | Claude Opus 4.5 | Anthropic | `4.5` | 15 | 0.3000 |
| 102 | Gemma 3 4B | Google | `3` | 10 | 0.3000 |
| 102 | GPT-5.1-Codex-Max | OpenAI | `5.1` | 17 | 0.3000 |
| 102 | Granite 4.2 8B | IBM | `4.2` | 14 | 0.3000 |
| 102 | MiniMax M3 | MiniMax | `3` | 10 | 0.3000 |
| 102 | Qwen3.6 Plus | Qwen | `3.6` | 12 | 0.3000 |
| 108 | Qwen3.8 Flash | Qwen | `3.8` | 13 | 0.2923 |
| 109 | Kimi K2.6 | MoonshotAI | `2.6` | 9 | 0.2889 |
| 110 | Gemini 4 Argon | Google | `4` | 14 | 0.2857 |
| 111 | Qwen3.7 Flash | Qwen | `3.7` | 13 | 0.2846 |
| 112 | GPT-5.1-Codex-Mini | OpenAI | `5.1` | 18 | 0.2833 |
| 113 | Claude Haiku 4.5 | Anthropic | `4.5` | 16 | 0.2812 |
| 114 | Kimi K2.5 | MoonshotAI | `2.5` | 9 | 0.2778 |
| 115 | Qwen3.6 Flash | Qwen | `3.6` | 13 | 0.2769 |
| 116 | Claude Opus 4.1 | Anthropic | `4.1` | 15 | 0.2733 |
| 117 | DeepSeek V3 | DeepSeek | `3` | 11 | 0.2727 |
| 117 | Gemma 3 12B | Google | `3` | 11 | 0.2727 |
| 117 | Gemma 3 27B | Google | `3` | 11 | 0.2727 |
| 120 | Claude Sonnet 4.6 | Anthropic | `4.6` | 17 | 0.2706 |
| 121 | Aion 3.5 Mini | AionLabs | `3.5` | 13 | 0.2692 |
| 121 | Qwen3.5-Flash | Qwen | `3.5` | 13 | 0.2692 |
| 123 | Gemini 4 Carbon | Google | `4` | 15 | 0.2667 |
| 123 | Gemma 4 26B A4B | Google | `4` | 15 | 0.2667 |
| 123 | Ling 3.2 Air | inclusionAI | `3.2` | 12 | 0.2667 |
| 123 | Mistral Large 4 | Mistral | `4` | 15 | 0.2667 |
| 123 | Mistral Small 4 | Mistral | `4` | 15 | 0.2667 |
| 128 | GLM 5.3 FlashX Legal | Z.ai | `5.3` | 20 | 0.2650 |
| 129 | Claude Sonnet 4.5 | Anthropic | `4.5` | 17 | 0.2647 |
| 130 | Step 3.7 Flash | StepFun | `3.7` | 14 | 0.2643 |
| 131 | Cydonia 24B V4.1 | TheDrummer | `4.1` | 16 | 0.2562 |
| 132 | Aion-2.0 | AionLabs | `2.0` | 8 | 0.2500 |
| 132 | Llama 4 Maverick | Meta | `4` | 16 | 0.2500 |
| 132 | Reka Flash 3 | rekaai | `3` | 12 | 0.2500 |
| 135 | DeepSeek V3.2 | DeepSeek | `3.2` | 13 | 0.2462 |
| 136 | Qwen3.6 35B A3B | Qwen | `3.6` | 15 | 0.2400 |
| 137 | ERNIE-5.5-Flash-Preview | Baidu | `5.5` | 23 | 0.2391 |
| 138 | DeepSeek V3.1 | DeepSeek | `3.1` | 13 | 0.2385 |
| 138 | Kimi K3.1 Pro | MoonshotAI | `3.1` | 13 | 0.2385 |
| 140 | Gemini 3.8 Flash | Google | `3.8` | 16 | 0.2375 |
| 141 | Gemini 4 Hydrogen | Google | `4` | 17 | 0.2353 |
| 141 | Llama Guard 4 12B | Meta | `4` | 17 | 0.2353 |
| 143 | Qwen3.5-35B-A3B | Qwen | `3.5` | 15 | 0.2333 |
| 144 | Gemini 3.7 Flash | Google | `3.7` | 16 | 0.2313 |
| 145 | Aion-3.0-Mini | AionLabs | `3.0` | 13 | 0.2308 |
| 145 | Morph V3 Fast | Morph | `3` | 13 | 0.2308 |
| 145 | Qwen3 30B A3B | Qwen | `3` | 13 | 0.2308 |
| 148 | Ling 3.2 Flash | inclusionAI | `3.2` | 14 | 0.2286 |
| 149 | Gemini 3.6 Flash | Google | `3.6` | 16 | 0.2250 |
| 149 | MiniMax M2.7 | MiniMax | `2.7` | 12 | 0.2250 |
| 151 | Qwen3.8 2.4T A95B | Qwen | `3.8` | 17 | 0.2235 |
| 151 | Qwen3.8 Max Prime | Qwen | `3.8` | 17 | 0.2235 |
| 153 | Hy-MT2-7B | Tencent | `2` | 9 | 0.2222 |
| 154 | Ling 3.1 Flash | inclusionAI | `3.1` | 14 | 0.2214 |
| 155 | Gemini 3.5 Flash | Google | `3.5` | 16 | 0.2188 |
| 156 | DeepSeek V4.1 Flash | DeepSeek | `4.1` | 19 | 0.2158 |
| 157 | Ling 3.0 Flash | inclusionAI | `3.0` | 14 | 0.2143 |
| 157 | Morph V3 Large | Morph | `3` | 14 | 0.2143 |
| 157 | Relace Apply 3 | Relace | `3` | 14 | 0.2143 |
| 160 | Qwen3.8 Max (0902) | Qwen | `3.8` | 18 | 0.2111 |
| 160 | Qwen3.8 Omni Flash | Qwen | `3.8` | 18 | 0.2111 |
| 162 | GPT-4o (2024-05-13) | OpenAI | `4` | 19 | 0.2105 |
| 162 | GPT-4o (2024-08-06) | OpenAI | `4` | 19 | 0.2105 |
| 162 | GPT-4o (2024-11-20) | OpenAI | `4` | 19 | 0.2105 |
| 165 | MiniMax M2.5 | MiniMax | `2.5` | 12 | 0.2083 |
| 166 | Qwen3.5 397B A17B | Qwen | `3.5` | 17 | 0.2059 |
| 166 | Qwen3.5-122B-A10B | Qwen | `3.5` | 17 | 0.2059 |
| 168 | DeepSeek V4 Pro 0423 | DeepSeek | `4` | 20 | 0.2000 |
| 168 | DeepSeek V4 Pro 0813 | DeepSeek | `4` | 20 | 0.2000 |
| 168 | Grok 4.20 Multi-Agent | SpaceXSI | `4.20` | 21 | 0.2000 |
| 168 | Mi:dm K 3.0 Pro | KT | `3.0` | 15 | 0.2000 |
| 168 | MiMo-V2.6-Pro | Xiaomi | `2.6` | 13 | 0.2000 |
| 168 | Mistral Small 3 | Mistral | `3` | 15 | 0.2000 |
| 174 | Mistral Medium 3.5 | Mistral | `3.5` | 18 | 0.1944 |
| 175 | Kimi K2.7 Code | MoonshotAI | `2.7` | 14 | 0.1929 |
| 176 | DeepSeek V3.2 Exp | DeepSeek | `3.2` | 17 | 0.1882 |
| 177 | DeepSeek V3 0324 | DeepSeek | `3` | 16 | 0.1875 |
| 177 | Nemotron 3 Super | NVIDIA | `3` | 16 | 0.1875 |
| 177 | Nemotron 3 Ultra | NVIDIA | `3` | 16 | 0.1875 |
| 177 | Qwen3 Coder Next | Qwen | `3` | 16 | 0.1875 |
| 181 | DeepSeek V4 Flash 0423 | DeepSeek | `4` | 22 | 0.1818 |
| 181 | DeepSeek V4 Flash 0731 | DeepSeek | `4` | 22 | 0.1818 |
| 181 | Gemma 2 27B | Google | `2` | 11 | 0.1818 |
| 181 | Hy-MT2-1.8B | Tencent | `2` | 11 | 0.1818 |
| 181 | Nova 2 Lite | Amazon | `2` | 11 | 0.1818 |
| 186 | LFM2.5-24B-A2B | LiquidAI | `2.5` | 14 | 0.1786 |
| 187 | Qwen3 Coder Flash | Qwen | `3` | 17 | 0.1765 |
| 188 | Solar Pro 4 Contributor | Upstage | `4` | 23 | 0.1739 |
| 189 | MiMo-V2.6-Flash | Xiaomi | `2.6` | 15 | 0.1733 |
| 190 | MiniMax M3.1 Flash | MiniMax | `3.1` | 18 | 0.1722 |
| 191 | DeepSeek V4.1 Flash 1017 | DeepSeek | `4.1` | 24 | 0.1708 |
| 191 | DeepSeek V4.1 Flash 1214 | DeepSeek | `4.1` | 24 | 0.1708 |
| 193 | Gemini 3.5 Flash Lite | Google | `3.5` | 21 | 0.1667 |
| 193 | GPT-4o-mini (2024-07-18) | OpenAI | `4` | 24 | 0.1667 |
| 193 | Llama 3 8B Lunaris | Sao10K | `3` | 18 | 0.1667 |
| 193 | Nemotron 3.5 Super VL | NVIDIA | `3.5` | 21 | 0.1667 |
| 197 | Nemotron 3.5 Lightning | NVIDIA | `3.5` | 22 | 0.1591 |
| 198 | Ministral 3 3B 2512 | Mistral | `3` | 19 | 0.1579 |
| 198 | Ministral 3 8B 2512 | Mistral | `3` | 19 | 0.1579 |
| 200 | LingSante 3.1 Air VL | inclusionAI | `3.1` | 20 | 0.1550 |
| 201 | Fugu Ultra v2 | Sakana | `2` | 13 | 0.1538 |
| 201 | Seed-2.0-Lite | ByteDance Seed | `2.0` | 13 | 0.1538 |
| 201 | Seed-2.0-Mini | ByteDance Seed | `2.0` | 13 | 0.1538 |
| 204 | Llama 3.2 3B Instruct | Meta | `3.2` | 21 | 0.1524 |
| 204 | Mistral Small 3.2 24B | Mistral | `3.2` | 21 | 0.1524 |
| 206 | Qwen3.5 Plus 2026-02-15 | Qwen | `3.5` | 23 | 0.1522 |
| 206 | Qwen3.5 Plus 2026-04-20 | Qwen | `3.5` | 23 | 0.1522 |
| 208 | Llama 3.3 70B Instruct | Meta | `3.3` | 22 | 0.1500 |
| 208 | Ministral 3 14B 2512 | Mistral | `3` | 20 | 0.1500 |
| 208 | Mistral Large 3 2512 | Mistral | `3` | 20 | 0.1500 |
| 208 | Nemotron 3 Nano Omni | NVIDIA | `3` | 20 | 0.1500 |
| 208 | Qwen3 VL 8B Instruct | Qwen | `3` | 20 | 0.1500 |
| 208 | Seed 2.1 Turbo | ByteDance Seed | `2.1` | 14 | 0.1500 |
| 214 | Gemini 3.1 Flash Lite | Google | `3.1` | 21 | 0.1476 |
| 214 | Llama 3.1 8B Instruct | Meta | `3.1` | 21 | 0.1476 |
| 214 | Mistral Small 3.1 24B | Mistral | `3.1` | 21 | 0.1476 |
| 217 | DeepSeek V4 Flash Vision Exp | DeepSeek | `4` | 28 | 0.1429 |
| 217 | Ember-1 | Fireworks | `1` | 7 | 0.1429 |
| 217 | Hy-MT2-30B-A3B | Tencent | `2` | 14 | 0.1429 |
| 217 | Inkling 2 Mini | Thinking Machines | `2` | 14 | 0.1429 |
| 217 | Juice 1 | MagicPath | `1` | 7 | 0.1429 |
| 217 | Qwen3 Coder 480B A35B | Qwen | `3` | 21 | 0.1429 |
| 217 | R1 0528 | DeepSeek | `1` | 7 | 0.1429 |
| 217 | Skyfall 36B V2 | TheDrummer | `2` | 14 | 0.1429 |
| 225 | DeepSeek V3.1 Terminus | DeepSeek | `3.1` | 22 | 0.1409 |
| 225 | Gemini 3.1 Pro Preview | Google | `3.1` | 22 | 0.1409 |
| 225 | Llama 3.1 70B Instruct | Meta | `3.1` | 22 | 0.1409 |
| 228 | Gemini 3 Flash Preview | Google | `3` | 22 | 0.1364 |
| 229 | Inkling 2 Small | Thinking Machines | `2` | 15 | 0.1333 |
| 230 | Nemotron 3 Nano 30B A3B | NVIDIA | `3` | 23 | 0.1304 |
| 231 | MiMo-V2.6-Flash-MOPD | Xiaomi | `2.6` | 20 | 0.1300 |
| 232 | Qwen2.5 72B Instruct | Qwen | `2.5` | 20 | 0.1250 |
| 233 | Flint 1.1 | Recursive | `1.1` | 9 | 0.1222 |
| 234 | Qwen3 VL 30B A3B Instruct | Qwen | `3` | 25 | 0.1200 |
| 235 | Gemini 2.5 Flash Lite | Google | `2.5` | 21 | 0.1190 |
| 236 | Qwen3 30B A3B Instruct 2507 | Qwen | `3` | 27 | 0.1111 |
| 236 | Qwen3 Next 80B A3B Instruct | Qwen | `3` | 27 | 0.1111 |
| 236 | Qwen3 VL 235B A22B Instruct | Qwen | `3` | 27 | 0.1111 |
| 239 | Qwen2.5 VL 72B Instruct | Qwen | `2.5` | 23 | 0.1087 |
| 240 | MiMo-V2.6-Pro-UltraSpeed | Xiaomi | `2.6` | 24 | 0.1083 |
| 241 | Qwen3 Coder 30B A3B Instruct | Qwen | `3` | 28 | 0.1071 |
| 242 | Gemini 3.1 Flash Lite Preview | Google | `3.1` | 29 | 0.1069 |
| 243 | Schematron V2 Small | Inference.net | `2` | 19 | 0.1053 |
| 243 | Schematron V2 Turbo | Inference.net | `2` | 19 | 0.1053 |
| 243 | Ternary Bonsai 2 9B | PrismML | `2` | 19 | 0.1053 |
| 246 | Qwen3 235B A22B Instruct 2507 | Qwen | `3` | 29 | 0.1034 |
| 247 | Particle-1 | Particle AI | `1` | 10 | 0.1000 |
| 247 | Ternary Bonsai 2 27B | PrismML | `2` | 20 | 0.1000 |
| 249 | Qwen2.5 Coder 32B Instruct | Qwen | `2.5` | 26 | 0.0962 |
| 250 | DeepSeek R1T2 Chimera | TNG | `2` | 21 | 0.0952 |
| 251 | Perceptron Mk1.5 | Perceptron | `1.5` | 16 | 0.0938 |
| 252 | Muse Spark 1.3 | Meta | `1.3` | 14 | 0.0929 |
| 253 | Gemini 3.1 Pro Preview Custom Tools | Google | `3.1` | 35 | 0.0886 |
| 254 | Muse Spark 1.2 | Meta | `1.2` | 14 | 0.0857 |
| 255 | Nova Pro 1.0 | Amazon | `1.0` | 12 | 0.0833 |
| 256 | Muse Ember 1.1 | Meta | `1.1` | 14 | 0.0786 |
| 256 | Muse Spark 1.1 | Meta | `1.1` | 14 | 0.0786 |
| 258 | Nova Lite 1.0 | Amazon | `1.0` | 13 | 0.0769 |
| 259 | Nova Micro 1.0 | Amazon | `1.0` | 14 | 0.0714 |
| 259 | Perceptron Mk1 | Perceptron | `1` | 14 | 0.0714 |
| 261 | Aion-RP 1.0 (8B) | AionLabs | `1.0` | 16 | 0.0625 |
| 262 | Beam 1.0 501B A23B | Reflection | `1.0` | 18 | 0.0556 |
| 262 | ERNIE-Light-DT-1.0 | Baidu | `1.0` | 18 | 0.0556 |

## 4. Vendor Analysis

Vendors with at least 3 evaluated models. *Velocity* is the OLS slope of GI against listing date (generations per year).

| Vendor | Models | GI coverage | Max GI | Median GI | Mean NL | Velocity |
| :-- | --: | --: | --: | --: | --: | --: |
| OpenAI | 51 | 92% | 6.3 | 5.4 | 12.8 | +0.96 |
| Anthropic | 16 | 100% | 5.5 | 4.9 | 15.4 | +0.96 |
| Z.ai | 15 | 100% | 5.4 | 5.1 | 10.1 | +0.73 |
| Mistral | 16 | 75% | 5 | 3.15 | 17.4 | +1.02 |
| SpaceXSI | 6 | 100% | 4.7 | 4.4 | 10.3 | +1.06 |
| Upstage | 3 | 100% | 4.5 | 4 | 16.0 | +0.86 |
| DeepSeek | 15 | 100% | 4.1 | 4 | 18.5 | +1.01 |
| TheDrummer | 3 | 67% | 4.1 | 3.05 | 14.7 | — |
| Qwen | 40 | 98% | 4 | 3.5 | 16.9 | +0.72 |
| Google | 22 | 96% | 4 | 3.5 | 17.1 | +0.72 |
| Meta | 15 | 73% | 4 | 3.1 | 16.0 | -1.13 |
| MiniMax | 5 | 100% | 4 | 3 | 12.4 | +1.45 |
| Tencent | 5 | 100% | 4 | 2 | 9.2 | +8.79 |
| NVIDIA | 6 | 100% | 3.5 | 3 | 19.7 | +0.72 |
| AionLabs | 6 | 100% | 3.5 | 3 | 11.0 | +1.53 |
| inclusionAI | 5 | 100% | 3.2 | 3.1 | 14.8 | +0.48 |
| MoonshotAI | 5 | 100% | 3.1 | 2.7 | 10.4 | +0.89 |
| Xiaomi | 4 | 100% | 2.6 | 2.6 | 18.0 | +0.00 |
| ByteDance Seed | 3 | 100% | 2.1 | 2 | 13.3 | +0.23 |
| Amazon | 5 | 80% | 2 | 1 | 12.2 | +1.01 |
| Thinking Machines | 4 | 50% | 2 | 2 | 12.2 | — |
| Sakana | 4 | 25% | 2 | 2 | 11.0 | — |
| Cohere | 5 | 0% | — | — | 15.8 | — |
| Perplexity | 5 | 0% | — | — | 13.6 | — |
| ScaleDown | 4 | 0% | — | — | 9.2 | — |

## 5. Did Not Qualify (DNQ) for Track A

These models are served on OpenRouter but carry no generation number in their name. They are still scored on Track B.

Amazon Ergo (`amazon/ergo-1.0`), Codestral 2508 (`mistralai/codestral-2508`), Command A (`cohere/command-a`), Command A+ (`cohere/command-a-plus`), Command R (08-2024) (`cohere/command-r-08-2024`), Command R+ (08-2024) (`cohere/command-r-plus-08-2024`), Command R7B (12-2024) (`cohere/command-r7b-12-2024`), DaisyRose 27B (`radixark/daisyrose-27b`), Extract (`scaledown/extract`), Fugu Max (`sakana/fugu-max`), Fugu Ultra (`sakana/fugu-ultra`), Gemini Helium (`google/gemini-helium`), Glimpse (`elorian/glimpse`), GPT Chat Latest (`openai/gpt-chat-latest`), gpt-oss-120b (`openai/gpt-oss-120b`), gpt-oss-20b (`openai/gpt-oss-20b`), gpt-oss-safeguard-20b (`openai/gpt-oss-safeguard-20b`), Inkling (`thinkingmachines/inkling`), Inkling Small (`thinkingmachines/inkling-small`), Mistral Nemo (`mistralai/mistral-nemo`), Muse Ember (`meta/muse-ember`), Muse Glimmer 30B (`meta/muse-glimmer-30b`), Muse Spark Open (`meta/muse-spark-open`), Muse Wonder (`meta/muse-wonder`), MythoMax 13B (`gryphe/mythomax-l2-13b`), Nex-IC (`nex-agi/nex-ic`), Pixtral Large 2502 (`mistralai/pixtral-large-2502`), Qwen-Plus (`qwen/qwen-plus`), Reka Edge (`rekaai/reka-edge`), Relace Search (`relace/relace-search`), Ripple 65B Preview (`ricursiveai/ripple-65b-preview`), Sakana Namazu (`sakana/sakana-namazu`), Sonar (`perplexity/sonar`), Sonar Deep Research (`perplexity/sonar-deep-research`), Sonar Pro (`perplexity/sonar-pro`), Sonar Pro Search (`perplexity/sonar-pro-search`), Sonar Reasoning Pro (`perplexity/sonar-reasoning-pro`), Summarize (`scaledown/summarize`), Toolcall (`scaledown/toolcall`), Toolcall Fast (`scaledown/toolcall-fast`), UI-TARS 7B (`bytedance/ui-tars-1.5-7b`), Uncensored (`cognitivecomputations/dolphin-mistral-24b-venice-edition`), UnslopNemo 12B (`thedrummer/unslopnemo-12b`), Voxtral Small 24B 2507 (`mistralai/voxtral-small-24b-2507`)

## 6. Figures

![Vendor champions](figures/vendor_champions.svg)

Complete per-model bar charts: [Track A (GI)](figures/full_gi.svg) · [Track B (NL)](figures/full_nl.svg)

![Figure 1](figures/gi_over_time.svg)

![Figure 2](figures/gi_vs_nl.svg)

---

Full per-model data: [`latest.csv`](latest.csv) · [`latest.json`](latest.json)
