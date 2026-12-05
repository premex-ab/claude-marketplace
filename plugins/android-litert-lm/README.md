# android-litert-lm

> Builds an Android app running an open text LLM on-device (CPU or GPU) with the LiteRT-LM Kotlin API (com.google.ai.edge.litertlm:litertlm-android). Use it for a chat, summarization, or extraction feature with a .litertlm model from Hugging Face litert-community (Gemma, Qwen, Llama, Phi), including the Gradle dependency, GPU manifest entries, getting the model onto the device, Engine initialization off the main thread, streamed multi-turn Conversation (sendMessageAsync), and the AndroidViewModel and Compose screen. Also fixes chat apps that create a new Engine and Conversation per message (slow-starting replies, growing memory, forgotten earlier messages). Don't use for .tflite vision, audio, or embedding models (CompiledModel API), image or audio input, tool calling, NPU backends, or converting models.

**Upstream:** [`android/skills/device-ai/litert/litert-lm`](https://github.com/android/skills/tree/main/device-ai/litert/litert-lm) — mirrored and split into a one-plugin-per-skill layout so you can install skills individually. Auto-synced daily from upstream; the SKILL.md is Google-authored.

## Install

```bash
/plugin install android-litert-lm@premex-plugins
```

## What's in the box

- `skills/litert-lm/SKILL.md` — the skill definition
- `skills/litert-lm/references/` — supporting docs referenced from the skill
- `LICENSE.txt` — upstream Apache-2.0 license text

## Why this repo instead of cloning upstream?

The [top-level README](../../README.md#-android----googles-official-android-agent-skills) explains the rationale in detail. In short: upstream ships one monolithic repo of skills; this repo splits them into individually-installable plugins and auto-syncs daily.

## License

Apache-2.0 — see [`LICENSE.txt`](LICENSE.txt). The skill content is Google-authored; this directory is a packaging wrapper maintained by the Premex marketplace sync.
