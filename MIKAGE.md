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
| A mesh-transform layer without the shape-sync bit (`meshSyncChildMask & 8`) passes no mesh to its children. Otherwise a part under such a layer (きまぐれテンプテーション2's crown under the front hair) took the hair's mesh in its own frame and bent and bobbed with the sway. | `emote.rs` |

## Testing

```sh
cargo test
```

Two upstream tests already fail on `main` and still fail here:
`runtime::reverse_parity_tests::timeline_hold_markers_do_not_pollute_authored_ranges`
and `vertex::tests::builds_single_cell_strip`.
