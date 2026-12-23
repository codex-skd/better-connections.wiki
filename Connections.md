# Connections

> Applies to all versions.

Better Connections only **adds** connections: everything that connects in vanilla still connects, and nothing is disconnected. The checks use vanilla **block tags**, so blocks from other mods that are in those tags are covered too.

## Rules

| Block | Also connects to (added by the mod) |
|---|---|
| **Fences** (`FenceBlock`) | Walls (`#minecraft:walls`), other fences (`#minecraft:fences`), iron bars and glass panes (`IronBarsBlock`), wall signs (`#minecraft:wall_signs`) |
| **Iron bars and glass panes** (`IronBarsBlock`) | Fences (`#minecraft:fences`), fence gates (`#minecraft:fence_gates`), wall signs (`#minecraft:wall_signs`) |
| **Walls** (`WallBlock`) | Fences (`#minecraft:fences`), wall signs (`#minecraft:wall_signs`) |

Notes:

- In vanilla Minecraft glass panes (including stained glass panes) are the same kind of block as iron bars, so every rule for iron bars applies to them.
- Wooden and nether brick fences are all in `#minecraft:fences`, so they now also connect to fences of other materials.
- A connection is only drawn on the block that has the rule. For example a wall connects towards a fence, and the fence connects back to the wall because fences have their own rule for walls.

## Adding blocks from other mods

Add a block to the matching vanilla tag with a datapack (or in the other mod) to include it:

| To make a block… | Add it to |
|---|---|
| connect like a wall | `#minecraft:walls` |
| connect like a fence | `#minecraft:fences` |
| be joined by fences, iron bars, panes and walls | `#minecraft:wall_signs` |
| be joined by iron bars and panes | `#minecraft:fence_gates` |

Only add blocks that really are walls, fences, fence gates or wall signs: those tags are also used by vanilla for other behaviour.

## How it works

Three mixins extend the vanilla connection checks: `FenceBlock#connectsTo`, `IronBarsBlock#attachsTo` and `WallBlock#connectsTo`. When the vanilla check says "no", the mod checks the rules above and returns "yes" if one matches. The connections store nothing in the world, so removing the mod simply returns to the vanilla connections the next time the blocks update.
