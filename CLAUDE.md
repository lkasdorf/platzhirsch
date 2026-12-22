# Platzhirsch

Fast disk space analyzer for Windows, written in Rust with egui. It reads the NTFS Master File Table directly and falls back to a parallel folder walk. The repository is public: no private paths, names or scan results in code, tests, docs or commits.

## Commands

```
cargo fmt --all --check
cargo test --locked
cargo test --test anti_goals      # one test file
cargo build --release --locked    # target\release\platzhirsch.exe
```

Windows only: MSVC target, Windows SDK (`rc.exe`), Rust as in `rust-version` in `Cargo.toml`. CI fails if `cargo fmt` would change a file, and it also checks the minimum Rust version. Tests need no administrator rights. The fast scan itself does; measure it with `src/bin/bench.rs`.

## Structure

- `src/scan/mft.rs` and `src/scan/ntfs/`: fast scan. `src/scan/walk.rs`: fallback. Both fill the flat tree in `src/model.rs`.
- `src/treemap.rs`: layout. `src/ui/`: egui interface. `src/win.rs`: Windows calls. `src/format.rs`: every number, size and date that is shown.

## Rules

- Never write to a scanned drive, never open file contents, no network access. `tests/anti_goals.rs` guards this. If a change trips the guard, stop and say so; do not weaken the guard or extend its allowlist without asking.
- No silent wrong numbers: what cannot be read is marked and counted, never shown as 0 bytes.
- Code that parses bytes from disk never panics, never reads out of bounds and never loops forever. Test it with the builders in `src/scan/ntfs/testkit.rs`.
- The tree can hold 2 million entries: no recursion over tree depth, and nothing proportional to the entry count per frame on the UI thread.
- Keep `unsafe` blocks small, each with a `// SAFETY:` line, and close handles on all paths.
- Check the APIs of `windows`, `egui` and `eframe` in the crate source under `~/.cargo/registry`, not from memory; they change between versions.
- The app is English only: UI texts, comments and test names.
- A user-visible change gets an entry under `[Unreleased]` in `CHANGELOG.md` in the same commit, and `README.md` is corrected where it no longer holds.

## Release

A pushed tag `vX.Y.Z` builds the program and publishes a GitHub release, so tag only when the maintainer asks for a release. The tag must be on `main`, match the version in `Cargo.toml` and have its own section in `CHANGELOG.md`.

## Background

Design and plans are in `docs/superpowers/`; the design document explains the scan paths and the goals.
