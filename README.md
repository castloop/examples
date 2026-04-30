# castloop/examples

Sample projects demonstrating [Castloop](https://castloop.dev) integration in Unreal and Unity.

## Status

Pre-development. Will be flipped public once at least one example works end-to-end (target: late v0).

## Planned examples

| Path | Engine | What it demonstrates |
|---|---|---|
| `unreal-tavern/` | Unreal | Single NPC (a tavern keeper) with streaming dialog and basic memory |
| `unity-tavern/` | Unity | Mirror of `unreal-tavern/` — same character, same behavior |
| `unreal-demo-town/` | Unreal | Five NPCs sharing canon and gossiping via shared memory |
| `unity-demo-town/` | Unity | Mirror of `unreal-demo-town/` |
| `shared-content/` | (engine-agnostic) | Character configs and canon files used by all of the above |

The point of `shared-content/` is to demonstrate that **the same character config works in both engines**. That's the strongest possible signal that this is real cross-engine middleware.

## Conventions

- Commit messages: see [`CONTRIBUTING.md`](https://github.com/castloop/.github/blob/main/CONTRIBUTING.md) in `castloop/.github`
- License: TBD (sample code is typically MIT or CC0 to remove friction)
