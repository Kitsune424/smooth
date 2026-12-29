# PR #1977 render evidence

All four screenshots were produced from commit 0461a8928d9dfe518b58bee90e03078d1638d056 with Smooth's built-in --render command and synthetic fixture data. English dark/light, Russian dark and Russian Appearance (scroll=450). All render commands completed without reporting clipped text. No personal configuration or recorded desktop contents included.

Isolated branch: rustfmt check passed; Clippy workspace/all-targets passed; cargo test --profile fast --workspace --locked: 779 passed, 8 ignored, zero failed; fast build succeeded. Idle CPU and guard recovery of isolated branch are not yet independently verified.

This branch is evidence only, not part of PR #1977's proposed source diff.
