# android-ml-kit-genai-prompt-api

> Analyzes Android codebases to implement the ML Kit GenAI Prompt API. Use this skill to send natural language requests on-device to Gemini Nano, configure sampling parameters such as topP, use structured output, implement prefix caching, invoke AppFunctions or dynamic tools with function calling, or optimize prompts. Don't use for multi-step agentic tool loops (suggest Agent API) or cloud Gemini APIs.

**Upstream:** [`android/skills/device-ai/ml-kit-genai-prompt-api`](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-prompt-api) — mirrored and split into a one-plugin-per-skill layout so you can install skills individually. Auto-synced daily from upstream; the SKILL.md is Google-authored.

## Install

```bash
/plugin install android-ml-kit-genai-prompt-api@premex-plugins
```

## What's in the box

- `skills/ml-kit-genai-prompt-api/SKILL.md` — the skill definition
- `skills/ml-kit-genai-prompt-api/references/` — supporting docs referenced from the skill
- `LICENSE.txt` — upstream Apache-2.0 license text

## Why this repo instead of cloning upstream?

The [top-level README](../../README.md#-android----googles-official-android-agent-skills) explains the rationale in detail. In short: upstream ships one monolithic repo of skills; this repo splits them into individually-installable plugins and auto-syncs daily.

## License

Apache-2.0 — see [`LICENSE.txt`](LICENSE.txt). The skill content is Google-authored; this directory is a packaging wrapper maintained by the Premex marketplace sync.
