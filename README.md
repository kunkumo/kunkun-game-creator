<div align="center">

<img src="assets/hero.png" alt="Game Creator — plan, generate, score and playtest many games from one Go binary" width="100%" />

[![Projects](https://img.shields.io/badge/game_projects-14-ffb224?style=flat-square&labelColor=0d1118)](#by-the-numbers)
[![Assets](https://img.shields.io/badge/ledgered_asset_IDs-763-34d399?style=flat-square&labelColor=0d1118)](#one-asset-pipeline-every-game)
[![Audio](https://img.shields.io/badge/real_instruments-29_SFZ-3cc8f2?style=flat-square&labelColor=0d1118)](#real-instrument-audio)
[![Studio](https://img.shields.io/badge/studio-single_Go_binary-a78bfa?style=flat-square&labelColor=0d1118)](#architecture)

</div>

**Game Creator** is the workbench behind a one-person mobile game studio. It couples everything a small game needs — design cards, AI-generated art, real-instrument music, local sound-effect models, device playtests and platform rules — into **one Go binary**, and runs **14 game projects** through the same pipeline.

Every file that enters a game gets an ID and a license light in one ledger. Nothing ships without knowing where it came from.

> Showcase repository. All art on this page is real output from the project's pipeline. The workbench UI is shown recreated in English; a live screenshot of the original is [below](#live-screenshot). Source is private.

---

## By the numbers

| | |
| :--- | :--- |
| **14** game projects | 7 WeChat mini-games + 7 web-community games, including fusion prototypes |
| **763** asset IDs | **203** green-light (commercial-safe) ledger rows, **12** yellow = concept-only, **0** red |
| **29** real SFZ instruments | 13 amp models · 6 cabinet IRs · 2 reverbs, each with a license field |
| **17** platforms mapped | WeChat, Douyin, QQ, Kuaishou, TapTap, CrazyGames, Poki, Steam… |
| **1,400** official docs mirrored | plus a 170-title hit-game database and 132 field-tested lessons |
| **26K** lines Go studio | 71 commits · one port serves UI, APIs and an MCP endpoint for agents |

---

## The workbench

<div align="center"><img src="assets/workbench.gif" alt="Workbench cycling through Plan, Assets, Playtest and Audio for the Midnight Rails project" width="100%" /></div>

One window, four desks, every project in the sidebar:

- **Plan** — prototype cards (YAML) rendered as priority lanes: benchmark and budget, core loop, monetization, ship targets.
- **Assets** — every sprite, track and effect with its ledger ID and license light. Filter by enemies, turrets, chassis, UI.
- **Playtest** — the game's web build inside real device frames: notch, WeChat capsule button, safe areas, one-thumb zone.
- **Audio** — multitrack stems, frequency balance per band, and a local SFX generator.

---

## One asset pipeline, every game

<div align="center"><img src="assets/asset-pipeline.gif" alt="Generators feed a license ledger; parts assemble into a war rig; the same pipeline serves five more games" width="100%" /></div>

- **Generate** with GPT Image (driven through Codex CLI, style-locked to an approved reference), MOSS-SoundEffect and Qwen3-TTS running locally, real SFZ instruments, and an OFL font subset to the glyphs actually used.
- **Ledger** every file: ID, source model, license light, project. Concept art made on non-commercial models stays yellow until it's remade on a green one.
- **Assemble** part-based sprites. The *Midnight Rails* war rig is a chassis plus swappable turrets and bumpers, so upgrades are new parts, not new art.
- **Reuse** across projects. Runtime formats are locked to PNG · JPG · MP3 · TTF so every platform adapter can load them.

---

## Real-instrument audio

<div align="center"><img src="assets/audio-pipeline.gif" alt="Score to SFZ sampler to amp model to cabinet IR to stems to QC to ledger" width="100%" /></div>

Music is rendered offline from open sample libraries — DI guitars, a 16-mic drum kit, bass — through neural amp captures and cabinet impulse responses, then split into stems. A Go QC stage checks peaks, spectrum bands and loudness before a master gets an asset ID. Sound effects come from a local MOSS model: one physical source per layer, layered and faded in milliseconds.

---

## Architecture

- **One Go binary.** `go:embed` UI, project-map parser, audio engine (MIDI, sfizz rendering, FFT QC), and an `/mcp` endpoint so coding agents can drive the studio. A tray app opens it in the browser; a CLI mode runs it headless.
- **GPU work stays outside.** A GPU DSP worker talks JSON-lines over stdio and the SFX model runs through a small CLI shim, so the Go core never imports a model. A gate caps them at two scripts.
- **Cross-platform engine template.** Cocos Creator 3.8.8 + TypeScript core with zero platform imports; each store plugs in through a `PlatformRegistry` adapter.
- **Guard rails as code.** `verify-lock` fails the build on banned legacy tokens, stray nested repos, audio-bus drift, and any registered track whose stems don't sum to the master within 0.5 dB LUFS — then runs `go vet` and `go test`.

---

## Live screenshot

<div align="center"><img src="assets/live-assets-screenshot.png" alt="Original Chinese workbench, Assets desk showing wasteland mech enemies with ledger IDs" width="100%" /></div>

<sub>The original workbench (Chinese UI), Assets desk, with enemy sprites and their ledger IDs.</sub>

---

Part of a larger stack: [Kunkun PVE Suite](https://github.com/kunkumo/kunkun-pve-suite) · [Kunkun Bot](https://github.com/kunkumo/kunkun-bot) · built by **[@kunkumoAI](https://x.com/kunkumoAI)**

<sub>All game art © kunkumo. Not licensed for reuse.</sub>
