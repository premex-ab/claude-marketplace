# android-compose-m2-to-m3-migration

> Migrates Android Jetpack Compose code, themes, tokens, and UI components from Material 2 (androidx.compose.material) to Material 3 (androidx.compose.material3) in an Android project, adopting Material 3 styling defaults while preserving explicit developer overrides. Use this skill when migrating Compose UI from Material 2 to Material 3, removing legacy androidx.compose.material imports or Gradle dependencies, resolving M2 and M3 theme mismatches, or updating M2 components such as Surface, Card, Scaffold, ModalBottomSheetLayout, PullRefresh, ContentAlpha, Typography, and Colors. Don't use for migrating Android XML Views to Jetpack Compose, Wear OS, TV, Android XR, or Glance surfaces.

**Upstream:** [`android/skills/jetpack-compose/migration/compose-m2-to-m3-migration`](https://github.com/android/skills/tree/main/jetpack-compose/migration/compose-m2-to-m3-migration) — mirrored and split into a one-plugin-per-skill layout so you can install skills individually. Auto-synced daily from upstream; the SKILL.md is Google-authored.

## Install

```bash
/plugin install android-compose-m2-to-m3-migration@premex-plugins
```

## What's in the box

- `skills/compose-m2-to-m3-migration/SKILL.md` — the skill definition
- `skills/compose-m2-to-m3-migration/references/` — supporting docs referenced from the skill
- `LICENSE.txt` — upstream Apache-2.0 license text

## Why this repo instead of cloning upstream?

The [top-level README](../../README.md#-android----googles-official-android-agent-skills) explains the rationale in detail. In short: upstream ships one monolithic repo of skills; this repo splits them into individually-installable plugins and auto-syncs daily.

## License

Apache-2.0 — see [`LICENSE.txt`](LICENSE.txt). The skill content is Google-authored; this directory is a packaging wrapper maintained by the Premex marketplace sync.
