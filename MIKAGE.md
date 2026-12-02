# Mikage fork notes

This is Mikage's fork of [xmoezzz/eluna](https://github.com/xmoezzz/eluna), shared by Mikage's Rust engine runtimes that play E-mote models. Work happens on branch `mikage`; `main` mirrors upstream (9a00029). Upstream's licence (MPL-2.0) applies unchanged.

## What the fork adds

These changes came from the copy silky-rs vendors, where they were needed for the 2024 Silky Engine models (PSB v4).

| Change | Where |
|---|---|
| `PlayTimeline` without the parallel flag stops the other main timelines but leaves difference timelines (faces) playing. A game sets the face before the pose, and the face must stay. | `runtime.rs` |
| PSB v4: the header encrypts 0x30 bytes and carries the extra chunk tables. `rawMeshList` of a mesh combinator may be an extra resource. | `psb/mod.rs`, `emote.rs` |
| A motion with its own `parameterize` takes its time from that variable; a null or negative `parameterize` on a layer is ignored. | `emote.rs` |
| A type-0 key followed by more keys hides the layer until the next key. | `emote.rs` |
| Root layers of a nested scope take their stencil owner from the enclosing type-3 layer. | `emote.rs` |
| Icons on mesh-transform layers hang from their `originX`/`originY`. | `emote.rs` |
| A stencil source still writes its shape when its own opacity is 0 (`shape_visible`, a `トリミング枠` frame clipping the whole picture). | `emote.rs` |
| Children of a layer at a type-0 gap still draw with the held state (a group whose keys are all type 0 only places its parts). | `emote.rs` |
| Ancestor meshes reach descendants only through the mesh chain, each warping in its own layer's frame (`EmoteStaticSprite::mesh_chain`; a renderer applies it after `world_transform`). The chain entry of a shape-sync layer is its own patch plus the combinator child deltas. Before, patches of different layers were summed into one and sampled in the wrong frame: parts drifted 10 to 50 px in tilted poses, the physics anchors were up to 13 px off, and きまぐれテンプテーション2's crown bobbed with the front-hair sway. | `emote.rs` |
| Mesh coordinate sync (`meshSyncChildMask & 1`) moves a frame without a coordinate from the origin, so the face group follows the head's up/down mesh. | `emote.rs` |
| Pendulum physics: the first segment drives `var_lrm`, the second `var_lr` (they were swapped). | `runtime.rs` |
| The desktop player draws the mesh chain and gives a plain quad under it a grid. | `eluna_player` |

Checked against the original `emotedriver.dll` under Wine on きまぐれテンプテーション2 (per-draw vertices and physics variables, two poses).

## Testing

```sh
cargo test
```

All tests pass. Two upstream tests had stale expectations and were fixed here: `timeline_hold_markers_do_not_pollute_authored_ranges` still expected a timeline's first key as the variable's default (upstream itself later made it 0), and `builds_single_cell_strip` compared reciprocal-scaled UVs (0.099999994) to 0.1 exactly.
