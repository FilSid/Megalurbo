# Changelog

## 0.3.1

- Prepare the standalone source distribution, example project and offline
  tests for macOS arm64 with official Lean 4.36.0.
- Support Megaloogle 0.1.0 queries across project namespaces and custom client
  source directories. Keep recognition of the earlier query script.
- Reopen the declaration worker when changing script versions, even for the
  same imported module.

## 0.3.0 — Development baseline

- Provide a foreground session for saved drafts and declaration queries,
  incremental Beam feedback, strict verification and build coordination.
