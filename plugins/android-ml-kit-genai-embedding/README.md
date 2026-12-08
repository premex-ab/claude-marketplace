# android-ml-kit-genai-embedding

> Implements on-device text and multimodal vector embeddings and AppSearch semantic search in Android apps with ML Kit GenAI Embeddings (com.google.mlkit:genai-embedding:1.0.0-alpha2, EmbeddingGemma). Use this skill when configuring EmbeddingGeneration.getEmbeddingModels(), EmbeddingModel lifecycles, TaskConfig retrieval or similarity tasks, Matryoshka Representation Learning (MRL) outputDimension truncation, countTokens() or REQUEST_TOO_LARGE input budgeting, modelSignature or deprecationDate reindexing, or WorkManager and quota handling for embeddings. Don't use for free-form text generation or @Generable JSON (suggest the ML Kit GenAI Prompt API), typed boolean, choice, or score decisions (suggest the ML Kit GenAI Decisions API), multi-turn tool-calling agents (suggest the ML Kit GenAI Agent API), or cloud Vertex AI embeddings.

**Upstream:** [`android/skills/device-ai/ml-kit-genai-embedding`](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-embedding) — mirrored and split into a one-plugin-per-skill layout so you can install skills individually. Auto-synced daily from upstream; the SKILL.md is Google-authored.

## Install

```bash
/plugin install android-ml-kit-genai-embedding@premex-plugins
```

## What's in the box

- `skills/ml-kit-genai-embedding/SKILL.md` — the skill definition
- `skills/ml-kit-genai-embedding/references/` — supporting docs referenced from the skill
- `LICENSE.txt` — upstream Apache-2.0 license text

## Why this repo instead of cloning upstream?

The [top-level README](../../README.md#-android----googles-official-android-agent-skills) explains the rationale in detail. In short: upstream ships one monolithic repo of skills; this repo splits them into individually-installable plugins and auto-syncs daily.

## License

Apache-2.0 — see [`LICENSE.txt`](LICENSE.txt). The skill content is Google-authored; this directory is a packaging wrapper maintained by the Premex marketplace sync.
