# Status

This file replaces the earlier status documents on this branch, which overstated
what had been verified.

## Verified on Linux only

- The workspace builds and `cargo test --workspace` passes (499 passed, 8 ignored,
  2026-12-06).
- The profiler pipeline (frame ring buffer, JSON-newline IPC over Unix sockets,
  session save/load, bottleneck classification) is covered by those tests.
- The game simulation tests in `crates/victory-gpu/tests/game_simulation.rs`
  use synthetic frames, not a running title.

## Not verified

- Nothing on this branch has been run on Windows. The code behind
  `#[cfg(windows)]` (named-pipe IPC, Windows metrics, the D3D12 overlay in
  `crates/victory-gpu/src/d3d12_overlay.rs`) has not been compiled into a
  running title or drawn on a real GPU.
- No frame-rate measurement was taken on this branch. The figures in
  `README.md` come from the upstream fork's own test machine.

## Next

1. Build on Windows and run `validate_windows.ps1` and
   `WINDOWS_VALIDATION_CHECKLIST.md` against a real title.
2. Measure the submission thread, which `README.md` names as the frame-time
   limit (about 40 ms a frame).
