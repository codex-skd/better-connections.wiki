# Better Connections

Fences, walls and iron bars connect to each other cleanly — instead of the gaps and floating posts
vanilla leaves between them. On NeoForge and Forge, two different slabs can also share one block.

Source: <https://github.com/codex-skd/better-connections>
Issues: <https://github.com/codex-skd/better-connections/issues>

## Versions

| Minecraft | Loader | Version | Licence |
| --- | --- | --- | --- |
| 26.4.1 | NeoForge 26.4.1.5-beta+ | 0.0.0-beta.1 | AGPL-3.0-only |
| 26.3 | NeoForge 26.3.0.26-beta | 0.0.0-beta.6 | AGPL-3.0-only |
| 26.2 | NeoForge 26.2.0.57 | 1.2.0 | AGPL-3.0-only |
| 26.1.2 | NeoForge 26.1.2.84 | 1.1.0 | AGPL-3.0-only |
| 1.21.1 | NeoForge 21.1.259 | 0.0.0-beta.6 | AGPL-3.0-only |
| 26.3 | Fabric Loader 0.19.5+ | 0.0.0-beta.1 | AGPL-3.0-only |
| 26.2 | Fabric Loader 0.19.5+ | 0.0.0-beta.2 | AGPL-3.0-only |
| 26.1.2 | Fabric Loader 0.19.5+ | 0.0.0-beta.2 | AGPL-3.0-only |
| 1.21.1 | Fabric Loader 0.19.5+ | 0.0.0-beta.2 | AGPL-3.0-only |
| 1.20.1 | Fabric Loader 0.19.5+ | 0.0.0-beta.1 | AGPL-3.0-only |
| 26.3 | Forge 66.0.11+ | 0.0.0-beta.5 | AGPL-3.0-only |
| 26.2 | Forge 65.1.4+ | 0.0.0-beta.5 | AGPL-3.0-only |
| 26.1.2 | Forge 64.1.4+ | 0.0.0-beta.5 | AGPL-3.0-only |
| 1.21.1 | Forge 52.1.16+ | 0.0.0-beta.4 | AGPL-3.0-only |
| 1.20.1 | Forge 47.4.23+ | 0.0.0-beta.3 | AGPL-3.0-only |
| 1.19.2 | Forge 43.2.3+ | 0.0.0-beta.3 | AGPL-3.0-only |

## At a glance

| | |
| --- | --- |
| Dependencies | **none** |
| Blocks or items added | One block without an item, for [mixed slabs](Mixed-Slabs) (NeoForge and Forge). **None** in the Fabric versions |
| Config | none |

## What it does

| Connects to | |
| --- | --- |
| **Fences** | walls, fences, iron bars, wall signs |
| **Iron bars** | fences, fence gates, wall signs |
| **Walls** | fences, wall signs |

Full detail, including the exact mixin targets, on [Connections](Connections).

Slabs of different materials can be combined too: see [Mixed Slabs](Mixed-Slabs).

## It works with modded blocks too

The connections are driven by **vanilla block tags**, not by hardcoded block lists. That means a
modded fence connects to a modded wall without Better Connections knowing either mod exists.

See [Connections](Connections) and [Compatibility](Compatibility).

## Before you use it

**This mod is AGPL-3.0-only, and it is a port.** The licensing has a documented complication you should
read about — see [Credits and License](Credits-and-License).

---

Better Connections is by Stalking Dragons, licensed AGPL-3.0-only. It is a NeoForge, Fabric and Forge port of BetterWalls by Lemonnik6484 and JX_Snack, extended with extra block/tag compatibility. See Credits and License.
