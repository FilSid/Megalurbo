# Megalurbo command guide

[Quick start](../README.md) · [中文入门](../README.zh-CN.md)

Choose a single lifecycle for each working copy. Use `serve` to answer
repeated questions about one draft. Use `watch` for a stream of project
files or `pool` for independent drafts. For a one-off strict check, run
`megalurbo check FILE.lean` directly.

## Inspect a saved proof

Start `megalurbo serve` at the project root and wait for `ready`. It runs
until a client calls `megalurbo stop` in the same directory. The process
loads imports on demand. A private local pipe carries request IDs, and
temporary files in the state directory hold the requests and replies.

Use canonical paths relative to the root, such as `Proof.lean`. Give each
file one writer. Save changes to disk before each request and let the request
finish before saving again. The session serializes clients and keeps one
active draft and one declaration worker. Switching drafts, imports, lookup
modules or query modes can discard incremental state. Separate working copies
are needed for different edits to the same path.

| Command after `megalurbo` | What to read |
| --- | --- |
| `errors FILE` | `first` holds the earliest error and `declaration` the enclosing symbol when available. `additional` counts other errors. |
| `preview FILE` | `diagnostics.items` includes warnings. `delta.added` and `delta.retained` index the current items. `delta.removed` holds the old entries. |
| `goal FILE:LINE:COLUMN` | `before` and `after` list hypotheses and targets. A failed tactic can have an empty after-state. Always check `status`. |
| `hover FILE:LINE:COLUMN` | `contents` and an optional range. Lean may have no hover information at that position. |
| `type MODULE NAME` | The printed signature, including structure fields, for a fully qualified name visible from the import. Try `type Std Prod`. |
| `verify FILE` | A new strict run on the synchronized bytes. Read `stdout`, `stderr` and `strict_exit`. The CLI exits 1 for a failed strict run. |
| `identity FILE` | Compare `path`, `environment_id`, `source_id` and `version`. The last `strict_exit` describes a past check of this exact live revision. |

Positions in commands use one-based lines and Unicode code points. Raw
diagnostic and hover ranges use zero-based lines and UTF-16 code units.
`status` can be `clean`, `warnings` or `errors`. These describe Beam feedback.
In particular, a warning can still fail strict verification.

### Optional Megaloogle queries

In a built project with a current Megaloogle index, run the following from
the same environment as the live session. Set `MEGA` to the absolute path
of the Megalurbo binary and `NAME` to a fully qualified local declaration.

```sh
MEGALOOGLE_LEAN="$MEGA" MEGALURBO_TIMING=1 megaloogle show "$NAME" --full
```

`megalurbo interface=owner` on stderr confirms a resident reply. Megalurbo
recognizes a pinned query script and reruns its lookup for each request.
Unrecognized scripts can fall back to fresh Lean. Megaloogle manages index
freshness. A successful lookup does not record a strict check.

## Stream previews

`watch [DOCS]` holds the working copy exclusively. Send one saved path per
line to stdin. Keep the pipe open between edits and consume one JSON reply
per path. The default document limit is four. For a single request after
stopping the quick-start session, run this from `examples/`.

```sh
printf 'Proof.lean\n' | "$MEGA" watch 1
```

`scratch DIR` creates a new, flat draft directory with a pinned Lake
configuration. `pool DOCS` accepts a tab-separated list of distinct
filenames per line. Try these two independent files in a fresh directory
from `examples/`. The second file deliberately fails.

```sh
"$MEGA" scratch ../.lab/drafts
cd ../.lab/drafts
printf 'import Std\nexample : True := trivial\n' > A.lean
printf 'import Std\nexample : True := 3\n' > B.lean
printf 'A.lean\tB.lean\n' | env -u LEAN_PATH "$MEGA" pool 2
```

Pool replies can arrive out of order. Match them by `path` and keep
`session` and `revision` together. Keep every submitted file stable until
all replies arrive. Discard incomplete batches. Pool directories must have
no subdirectories, local build products, file aliases or changed configuration.
Use only fixed, absolute external import paths. Keep drafts that read each
other, including through macros, in separate project copies.

Both streams accept `!reset` on its own line between requests. This releases
the current Beam workspace without sending a reply. Close stdin to end the
process. Idle sessions can hold substantial memory.

## Coordinate checks and builds

Set the same absolute `MEGALURBO_HOME` for cooperating clients. Its default
is `~/.cache/megalurbo`. The directory must belong to you and be private
(mode 0700). Assign a stable `MEGALURBO_AGENT` per client for scheduling,
using 1–64 ASCII letters, digits, hyphens or underscores. Labels provide
no access control. Use isolated copies and permissions for independent reviews.

- `slots N` sets the shared limit while the queue is idle. The range is
  1–64 and the default is 3. The budget applies to cooperating jobs.
  Lake, native tools, threads and memory use can exceed that count.
- `check FILE` runs official Lean with
  `-j2 -DautoImplicit=false -DwarningAsError=true --stdin FILE`.
  It checks captured bytes and compares against disk before and after.
  Prebuild imported modules. This standalone command leaves no session record.
- `audit FILE [ARGS...]` runs a trusted Lean audit program with the same
  strict flags and `--run`. Only one audit runs at a time.
- `build TARGET...` takes the entire budget and runs
  `lake --no-cache --wfail build` on named modules or libraries. Provide a
  prepared manifest and private outputs. In `examples/`, try `"$MEGA" build Proof`.
- `build --mixed TARGET...` lets other working copies use the queue during
  a build. Each delegated Lean compilation takes one slot. At capacity
  greater than one, at least one slot stays available for other work.

Set `MEGALURBO_TIMING=1` to print queue and execution timings on stderr.
A failed or interrupted build can leave `.lake/megalurbo.incomplete`. Fix
the problem and retry the same ordered targets or use a clean copy.

## Handle changes and failures

| Exit | Action |
| --- | --- |
| 64 | Check arguments, paths, project layout and the toolchain pin. |
| 70 | Inspect stderr for a missing session, busy workspace, tool failure or an abandoned job. |
| 75 | Discard the result. Stop the session, check the source and imports, rebuild affected modules, refresh search paths and restart. |

Lean, Lake and audit programs can also return their own codes. Treat any
nonzero exit as a failure. After an interruption, verify that orphaned
processes have exited and isolate any incomplete outputs before running
`recover`. This command clears abandoned queue records. It cannot repair
build products.

The session watches compiled imports and common source and package paths.
It cannot identify every stale artifact already present at startup, or
track arbitrary plugin code, external files and custom Lake layouts.
Keep these inputs fixed. Do not share mutable build products, point
`.lake/build` at another working copy or run concurrent external writers.
Megalurbo executes trusted code with your permissions. Textual checks for
explicit kernel bypass options cannot validate the behavior of imported code.
Use a clean project build and the project's independent checks for acceptance.
