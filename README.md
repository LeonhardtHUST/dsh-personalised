# dsh-personalised

English · [中文](README.zh-CN.md)

A personalisation plugin for DeepSeek Harness (DSH). Write your instructions once, import your memories once, and every session follows your habits.

The plugin splits "how the AI should treat you" into separate dimensions:

| Dimension | What it covers |
|---|---|
| Instructions | Custom system instructions, global, byte-stable while unchanged so prefix caching keeps working |
| Profile | Identity, skills, environment, goals, preferences and corrections, stored as structured entries and injected by relevance to the current question |
| Projects | Memory that applies to one workspace only and never leaks into others |
| Migration | Import memories from ChatGPT, Claude, Gemini and similar platforms, and export them back out |
| Boundaries | What subagents can see, set by policy; sensitive-data filtering is inherited |
| Rhythm | Auto-consolidation, greetings, unattended mode (from the dsh-auto-memory engine) |
| Appearance | Skins, font size, theme (same source) |

## Quick start

1. Install. Open the Plugins page in DSH and click Add plugin. Enter a local directory of this repo, or the package name `dsh-personalised`. You can also run `pnpm add dsh-personalised` in the profile directory (`~/.dsh/profiles/desktop` for the desktop app, `~/.dsh/profiles/web` for the web build) and add the package name to `dsh.profile.bundles` in its `package.json`. Restart DSH afterwards.
2. Open Settings → Personalisation. It has five tabs: Instructions, Memory, Import, Export, Layers.
3. On the Instructions tab, write your custom instructions: reply language, code style, things to avoid. They apply to new sessions as soon as you save.
4. On the Import tab, click "Copy export prompt", paste it into the AI platform you used before, then paste the archive it returns. Pick a model to process it (or local parsing), review the preview, tick the entries to keep, and commit.
5. If an import went wrong, click "Undo this import". The plugin backs up the whole profile before every commit and keeps the latest 20 backups.

Local parsing needs no model: it splits entries by the archive format only, with no network call and no tokens spent.

## Layered context

Injected content is split into three layers with fixed rules:

- Global instructions stay stable. Custom instructions and global instruction entries from the profile go into the system prompt. They change only when you edit or import, and identical content renders byte for byte the same.
- Personal memory is injected by relevance. Fact entries are scored against your latest message and only the top K are injected (default 8 entries, 1600-character budget), on the user-message side. Pinned entries skip the relevance threshold but still count against the budget.
- Project memory stays in its workspace. Only sessions in that workspace see it.

Pending entries are never injected. Subagents receive only the global instructions by default, with no personal or project memory. The Layers tab can change that to none or all.

## Migrating from dsh-auto-memory

Back up your config and memory directories, disable the old plugin, install the new one, and fully restart DSH. Never enable both plugins together. See the [migration guide](docs/MIGRATION.md#english) for verification, moving machines and rollback.

This source update uses `$DSH_HOME/dsh-personalised.json` and `/api/dsh-personalised`. The old config is copied only when the new file is absent; old files and API aliases remain available. Memory directories, Workspace keys and custom storage paths are unchanged. npm `1.0.0` does not include this path migration; install this checkout or a release containing the update.

## Compatibility

| Item | Requirement |
|---|---|
| DSH | `>=0.2.2-rc.3 <0.3.0` |
| Node | `>=24.9` |

## Documentation

- [User guide](docs/USER-GUIDE.en.md): the five tabs, import and export flow, every setting, the original memory features
- [Docs index](docs/README.md)
- [Design contract](docs/personalised/DESIGN.md): layer architecture, data model, API
- [Changelog](CHANGELOG.md)

## Development

```powershell
vp install                                    # install dependencies and the commit-msg hook
vp run test                                   # full smoke suite
node tools/run-smoke.mjs --filter=personal    # personalisation suites only
```

Use vp for package management. Commit messages follow the Angular convention and the subject must contain Chinese characters, for example `feat(导入): 支持用模型处理外部记忆档案`. Directory rules, upstream sync and the release flow are in [AGENTS.md](AGENTS.md).

## Credits and license

The memory engine comes from [Aik358/dsh-auto-memory](https://github.com/Aik358/dsh-auto-memory). This repository is a fork that adds the personalisation layer on top. Thanks to the upstream author and contributors.

Original, copyrightable additions and changes owned by LeonhardtHUST are licensed under [LyPL-NA v1](LICENSE-LyPL.md); see [NOTICE-LyPL.md](NOTICE-LyPL.md) for the exact scope. Upstream and other contributors' material remains under the [original licence](LICENSE) and any applicable separate licences. Earlier valid grants remain effective.
