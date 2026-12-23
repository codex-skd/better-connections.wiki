# Compatibility

> Applies to Better Connections across all supported versions.

## Loaders

| Loader | Minecraft | Supported |
| --- | --- | --- |
| NeoForge | 1.21.1 | Yes — 21.1.259+ |
| NeoForge | 26.1.2 | Yes — 26.1.2.84 |
| NeoForge | 26.2 | Yes — 26.2.0.57 |
| NeoForge | 26.3 | Yes — 26.3.0.26-beta (beta) |
| NeoForge | 26.4.1 | Yes — 26.4.1.5-beta+ (beta) |
| Fabric | 1.21.1 | Yes — Loader 0.19.5+ (beta) |
| Fabric | 1.20.1 | Yes — Loader 0.19.5+ (beta) |
| Fabric | 26.1.2 | Yes — Loader 0.19.5+ (beta) |
| Fabric | 26.2 | Yes — Loader 0.19.5+ (beta) |
| Fabric | 26.3 | Yes — Loader 0.19.5+ (beta) |
| Forge | 1.21.1 | Yes — 52.1.16+ (beta) |
| Forge | 1.20.1 | Yes — 47.4.23+ (beta) |
| Forge | 1.19.2 | Yes — 43.2.3+ (beta) |
| Forge | 26.1.2 | Yes — 64.1.4+ (beta) |
| Forge | 26.2 | Yes — 65.1.4+ (beta) |
| Forge | 26.3 | Yes — 66.0.11+ (beta) |

## Dependencies

**None.** Better Connections declares only `minecraft` and the loader. Nothing else is required — the Fabric builds do **not** need Fabric API either.

## Modded blocks work automatically

The connections are driven by **vanilla block tags**:

| Tag | Used for |
| --- | --- |
| `minecraft:fences` | blocks treated as fences |
| `minecraft:fence_gates` | blocks treated as fence gates |
| `minecraft:walls` | blocks treated as walls |
| `minecraft:wall_signs` | blocks treated as wall signs |

Because the rule is "connect
anything in these tags", a modded fence connects to a modded wall without Better Connections knowing
either mod exists, and without anyone maintaining a hardcoded list.

If a modded fence does not connect, the usual reason is that its blocks are **not registered in
`minecraft:fences`** — check the tag before assuming a bug.

## Exclusion is by tag, not by config

There is no way to exclude a specific block from Better Connections' rules, because the mod has no
configuration at all — `Config.java` is an empty leftover class.

The only lever is the tags themselves: if a block is not in the relevant vanilla tag, the mod will not
treat it as that block type.

## Version status

| Branch | Version | Note |
| --- | --- | --- |
| 26.4.1 (NeoForge) | 0.0.0-beta.1 | **Beta** — first 26.4.1 build, includes [mixed slabs](Mixed-Slabs) |
| 26.3 (NeoForge) | 0.0.0-beta.6 | **Beta** — adds [mixed slabs](Mixed-Slabs) |
| 26.2 (NeoForge) | 1.2.0 | Released — adds [mixed slabs](Mixed-Slabs) |
| 26.1.2 (NeoForge) | 1.1.0 | Released — adds [mixed slabs](Mixed-Slabs) |
| 1.21.1 (NeoForge) | 0.0.0-beta.6 | **Beta** — adds [mixed slabs](Mixed-Slabs) |
| 26.1.2, 26.2, 26.3 (Forge) | 0.0.0-beta.5 | **Beta** — adds [mixed slabs](Mixed-Slabs) |
| 1.21.1 (Forge) | 0.0.0-beta.4 | **Beta** — adds [mixed slabs](Mixed-Slabs) |
| 1.20.1, 1.19.2 (Forge) | 0.0.0-beta.3 | **Beta** — adds [mixed slabs](Mixed-Slabs) |
| 1.21.1, 26.1.2, 26.2 (Fabric) | 0.0.0-beta.2 | **Beta** — connections only |
| 1.20.1, 26.3 (Fabric) | 0.0.0-beta.1 | **Beta** — connections only |

## Performance

Negligible. The connection mixins only alter block connection state — work done when a block is placed or when
neighbours change, not per frame.

## Content added

No items or recipes. The NeoForge and Forge builds with mixed slabs register one block, `better_connections:mixed_slab`, so
they must be installed on both the client and the server, and **removing the JAR deletes the
mixed slabs already placed**. See [Mixed Slabs](Mixed-Slabs).

The Fabric versions add no content: removing the JAR leaves saves untouched and only restores vanilla's
connection gaps.

## A note on mixins

The mod works by **mixing into vanilla's fence, pane and wall classes**. That is what changes the
connection rules, and it means a mod that also mixins those same methods could conflict. In practice
this has not been reported an issue, but it is the kind of thing to check if connections behave oddly
after adding another mod.
