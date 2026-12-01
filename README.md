# bevy_transform 0.20.1, patched for ExtractMeMaybe

The `bevy_transform` 0.20.1 package as published on crates.io (upstream
[bevyengine/bevy](https://github.com/bevyengine/bevy) commit
`a0577b5c6a7b208719dd761c5c6a7a539e472a97`, path `crates/bevy_transform`; see `.cargo_vcs_info.json`),
with this README added, as the first commit, so that a `[patch.crates-io]` entry takes its
dependencies from crates.io as the published crate does. The commits after it are the changes,
each marked `emm:` in the source. Licensed as upstream: MIT or Apache-2.0 (`LICENSE-MIT`,
`LICENSE-APACHE`).

## Changes

- `FrozenTransform`, a marker that `mark_dirty_trees` and `sync_simple_transforms` leave out of
  their `Changed<Transform>` scans (`Without<FrozenTransform>`, which skips whole archetypes).
  It is a promise that the entity's `Transform`, `ChildOf` and `GlobalTransform` stay as they
  are; a frozen entity still follows a moving ancestor. Those scans read the change ticks of
  every transform entity each time they run, and ExtractMeMaybe runs them once a frame and once
  more each physics step (avian propagates before its step): a map has 200,000 to 1,050,000
  such entities that never move. `mark_dirty_trees` took 0.5 to 0.7 ms a run on Streets of Tarkov.
  Freezing a map's still entities alone gave Customs +5.0 to +6.4% FPS.
  `frozen_transforms_are_left_out_of_the_change_scans` checks both scans and that a frozen child
  follows its parent. Run the tests with `cargo test --lib --features multi_threaded`: the
  serial propagation, without that feature, walks every tree whatever `mark_dirty_trees` marked.
  [ExtractMeMaybe#919](https://github.com/smashedbanan/ExtractMeMaybe/issues/919) has the
  measurements.
