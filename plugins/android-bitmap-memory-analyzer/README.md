# android-bitmap-memory-analyzer

> Measures and diagnoses Android bitmap memory (Bitmap Memory Analyzer), producing a four-section audit report and before-and-after verification covering native heap, bitmap allocations, GPU Graphics, background onTrimMemory (TRIM_MEMORY_UI_HIDDEN) memory eviction, oversized decodes, and duplicate, empty, or trimmable bitmaps across physical devices and emulators. Use this skill when analyzing Android bitmap or image memory, benchmarking TRIM_MEMORY_UI_HIDDEN memory eviction, attributing retained bitmaps to Glide, Coil, Fresco, Lottie, or Compose from heap dumps, checking Google Play Android vitals bitmap memory thresholds, or recommending fixes across RAM tiers. Don't use for non-bitmap heap profiling (suggest the android-profiler skill), AppWidget RemoteViews limits (suggest the glance-appwidget-updates-and-memory skill), startup/jank profiling, or CPU/battery analysis.

**Upstream:** [`android/skills/performance/bitmap-memory-analyzer`](https://github.com/android/skills/tree/main/performance/bitmap-memory-analyzer) — mirrored and split into a one-plugin-per-skill layout so you can install skills individually. Auto-synced daily from upstream; the SKILL.md is Google-authored.

## Install

```bash
/plugin install android-bitmap-memory-analyzer@premex-plugins
```

## What's in the box

- `skills/bitmap-memory-analyzer/SKILL.md` — the skill definition
- `skills/bitmap-memory-analyzer/references/` — supporting docs referenced from the skill
- `LICENSE.txt` — upstream Apache-2.0 license text

## Why this repo instead of cloning upstream?

The [top-level README](../../README.md#-android----googles-official-android-agent-skills) explains the rationale in detail. In short: upstream ships one monolithic repo of skills; this repo splits them into individually-installable plugins and auto-syncs daily.

## License

Apache-2.0 — see [`LICENSE.txt`](LICENSE.txt). The skill content is Google-authored; this directory is a packaging wrapper maintained by the Premex marketplace sync.
