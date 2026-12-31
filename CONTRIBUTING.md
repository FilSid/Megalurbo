# Contributing to Megalurbo

Please include a small public reproducer, your tool versions, command,
exit status and the relevant diagnostic. Omit private paths and proof
sources. Use the [example](examples/Proof.lean) as a starting point.

## Local checks

Use the [README prerequisites](README.md) and a clean shell without
project-specific Lean paths. Run the following from the repository root.

```sh
cargo fmt --all -- --check
cargo clippy --offline --locked --all-targets -- -D warnings
cargo build --release --offline --locked
cargo test --offline --locked -- --include-ignored --test-threads=1
python3 -B -m unittest discover -s tests -v
```

The full suite starts real Lean, Beam and Lake processes. Build the release
binary again after editing the embedded Python or Lean files. Python
tests use the standard library.

Preserve the distinction between incremental diagnostics and fresh
strict checks. For scheduling changes, exercise busy queues and interrupted
builds. For session changes, check dependency invalidation and version
mismatches. An unrecognized query script should still run through official
Lean. When changing the Megaloogle adapter, also run the optional paired
test documented in Megaloogle's CONTRIBUTING.md.

Contributions are licensed under the [MIT License](LICENSE).
