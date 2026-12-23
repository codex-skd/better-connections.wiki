# Mixed Slabs

> Available on NeoForge and Forge. The Fabric builds do not have this feature yet.

| Loader | Minecraft | From version |
| --- | --- | --- |
| NeoForge | 26.4.1 | 0.0.0-beta.1 |
| NeoForge | 26.3 | 0.0.0-beta.6 |
| NeoForge | 26.2 | 1.2.0 |
| NeoForge | 26.1.2 | 1.1.0 |
| NeoForge | 1.21.1 | 0.0.0-beta.6 |
| Forge | 26.1.2, 26.2, 26.3 | 0.0.0-beta.5 |
| Forge | 1.21.1 | 0.0.0-beta.4 |
| Forge | 1.20.1, 1.19.2 | 0.0.0-beta.3 |

In vanilla, only two identical slabs can share a block. With Better Connections, the free half of a slab
accepts a slab of any other material.

## Placing

Use the same clicks as for a vanilla double slab: the top of a bottom slab, the underside of a top slab,
or a neighbouring block that points at the free half. Two **identical** slabs still become the normal
vanilla double slab.

## Breaking

Only the half you are looking at breaks. The other half stays as a normal slab.

| | Taken from |
| --- | --- |
| Texture, sound, particles | each half |
| Hardness, tool, drops, pick block | the half you are looking at |
| Light | the brighter half |
| Slipperiness | the top half |
| Blast resistance, flammability | the higher of the two |

An explosion destroys both halves.

## Which slabs work

Any vanilla slab, and slabs from other mods when they are based on the vanilla slab class
(`SlabBlock`), can be waterlogged and have no block entity.

## Limits

- Copper halves do not oxidise and cannot be scraped with an axe while they are part of a mixed slab.
- Pistons cannot move mixed slabs.
- A mixed slab cannot be waterlogged, like a vanilla double slab.
- Mining progress is kept if you look at the other half while mining.

## Removing the mod

Mixed slabs are a block added by the mod (`better_connections:mixed_slab`, without an item or a recipe).
If you remove the mod, the ones already placed disappear. Break them first if you want to keep the slabs.
