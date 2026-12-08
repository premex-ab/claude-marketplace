# android-ml-kit-genai-decision

> Implements fast (under 50ms incremental per batched question), calibrated on-device structured decisions in Android apps using the ML Kit GenAI Decisions API (com.google.mlkit:genai-decision:1.0.0-alpha1) backed by AICore and Gemini Nano. Use this skill when adding DecisionMaking.getClient(), DecisionMaker, BooleanQuestion, ChoiceQuestion, ScoreQuestion, decisionRequest batching over shared text or multimodal ImagePart(Bitmap) state, calibrated probability thresholds, out-of-domain intent routing, ordered rubric scoring, warmup(), or GenAiException retry and fallback logic. Don't use for free-form text generation or @Generable JSON extraction (suggest the ML Kit GenAI Prompt API), multi-turn autonomous tool-calling loops or AppFunctions orchestration (suggest the ML Kit GenAI Agent API), or custom .tflite or .litertlm model weights (suggest LiteRT or LiteRT-LM).

**Upstream:** [`android/skills/device-ai/ml-kit-genai-decision`](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-decision) — mirrored and split into a one-plugin-per-skill layout so you can install skills individually. Auto-synced daily from upstream; the SKILL.md is Google-authored.

## Install

```bash
/plugin install android-ml-kit-genai-decision@premex-plugins
```

## What's in the box

- `skills/ml-kit-genai-decision/SKILL.md` — the skill definition
- `skills/ml-kit-genai-decision/references/` — supporting docs referenced from the skill
- `LICENSE.txt` — upstream Apache-2.0 license text

## Why this repo instead of cloning upstream?

The [top-level README](../../README.md#-android----googles-official-android-agent-skills) explains the rationale in detail. In short: upstream ships one monolithic repo of skills; this repo splits them into individually-installable plugins and auto-syncs daily.

## License

Apache-2.0 — see [`LICENSE.txt`](LICENSE.txt). The skill content is Google-authored; this directory is a packaging wrapper maintained by the Premex marketplace sync.
