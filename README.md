# Megalurbo

Incremental proof feedback, persistent Lean environments, and resource-aware scheduling for AI-assisted Lean 4 development.

[简体中文](README.zh-CN.md) · [Command guide](docs/commands.md) · [Contributing](CONTRIBUTING.md)

Ask what a tactic did, inspect the first error after an edit, then check the
saved proof in a fresh Lean process. Megalurbo uses the official Lean compiler
and Beam server. Its CLI works locally, with no model or API key required.

## Try a proof

This release targets **macOS on Apple Silicon**. Install Rust 1.89+ with Cargo,
Python 3.11+ as `python3`, and the official `leanprover/lean4:v4.36.0` toolchain
through Elan. The Rust binary embeds the Python adapter and uses the standard
library. The [example](examples/Proof.lean) needs only Lean's `Std`.

If needed, run `elan toolchain install leanprover/lean4:v4.36.0` once.
Then run these commands in one terminal from the repository root.

```sh
cargo build --release --locked --offline
export MEGA="$PWD/target/release/megalurbo"
export MEGALURBO_HOME="$PWD/.lab/demo-state"
cd examples
unset LEAN_PATH LEAN_SRC_PATH
"$MEGA" check Proof.lean
"$MEGA" serve &
```

This proof passes `check` silently. Wait for `ready`, then run the following
in the same terminal.

```sh
"$MEGA" goal Proof.lean:4:3
"$MEGA" hover Proof.lean:4:14
```

At `exact`, the first JSON reply shows the target `n ≤ n + m` in `before`
and an empty `after` list. The second shows the type of `Nat.le_add_right`.
Line and column numbers start at 1 and count Unicode code points.

Try swapping the final `n m` to `m n` in `Proof.lean`. Save it and run
`"$MEGA" errors Proof.lean`. Look for `"status":"errors"` and a type mismatch
in `leSum`. Restore the original line and save, then finish the session.

```sh
"$MEGA" verify Proof.lean
"$MEGA" identity Proof.lean
"$MEGA" stop
```

**Check the result.** A successful preview command can report Lean errors.
Read `status` and `counts`. A fresh `verify` should exit successfully with
`strict_exit` equal to 0. The `identity` response reports the last strict
check for this live revision, or `null` if none is available.

## Use your own project

Work in a trusted, private copy with the same toolchain pin. Prepare its
dependencies and build the imports first. Keep `MEGA` set to the absolute
binary path. From the project root, resolve the search path once before
starting the foreground session.

```sh
unset LEAN_PATH LEAN_SRC_PATH MEGALURBO_HOME
export LEAN_PATH="$(lake --no-cache env printenv LEAN_PATH)"
"$MEGA" serve
```

Run client commands, including `"$MEGA" stop`, from another terminal with
the same directory, toolchain, search paths and private state directory. Stop the session before rebuilding or changing dependencies.
Lean code, Lake configurations and plugins run with your permissions.

| Task | Command |
| --- | --- |
| Inspect a saved draft | `errors FILE`, `preview FILE`, `goal FILE:LINE:COLUMN`, `hover FILE:LINE:COLUMN` |
| Inspect a declaration | `type MODULE NAME` |
| Run strict checks | `verify FILE` in a session, `check FILE` standalone |
| Stream edits from a controller | `watch [DOCS]`, `scratch DIR`, `pool DOCS` |
| Coordinate jobs | `slots N`, `build [--mixed] TARGET...`, `audit FILE [ARGS...]` |

See the [command guide](docs/commands.md) for session limits, shared queues,
optional Megaloogle queries and recovery after an interrupted build.
Keep the project's full build, axiom policy and mathematical review in place.

[MIT License](LICENSE) · [Citation](CITATION.cff)
