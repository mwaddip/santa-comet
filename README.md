# Comet

The **Fleet SDK** wire-tier runner for the [SANTA](https://github.com/mwaddip/santa)
Ergo consensus conformance suite. Comet round-trips SANTA's committed
`santa-wire/v1` vectors through `@fleet-sdk/serializer` — parse the JVM-canonical
bytes, reserialize, report `{ bytes_hex, error }` per entry (the runner half of
`run(vector) → actuals`, per SANTA's `docs/contract/runner-contract-wire.md`).
The JVM reference is canonical; where Fleet diverges, that divergence is a
**finding surfaced**, never a bug hidden. The goal is an accurate view of what
Fleet supports — not an all-green scoreboard.

Reindeer naming: Rudolph = the JVM reference, Dasher = ergots, Blitzen =
sigma-rust, **Comet = Fleet SDK** (*fleet*, adj.: swift; and fleets steer by
celestial bodies).

## How it consumes Fleet

Fleet is a pnpm monorepo with `workspace:^` inter-deps, which don't resolve from
outside the workspace — so Comet **joins it**: `santa-run` rsyncs [`package/`](package/)
into the checkout as `packages/santa-comet/` (fleet's workspace globs `packages/*`),
then `pnpm install` + a filtered build resolve everything natively. The
implementation under test is whatever checkout SANTA provides (`runner.json`'s
`impl`: `fleet-sdk/fleet#master`).

## Scope

Comet is graded on Fleet's **public API, at full depth**: anything Fleet exports
and a user could call. A failure there on bytes the node produces is coal (e.g.
`deserializeTransaction` refusing a `Tuple` node in a register), a gap to fix in Fleet.
What Fleet's API does not offer at all is declared out of scope in `runner.json`
(SANTA runner-integration §2), each with its reason:

| `runner.json` | declares | why |
|---|---|---|
| `tiers: ["wire"]`, `version: "v6"`, `cost: false` | serialization only, up to v6 | Fleet is a serialization / transaction-building SDK: it evaluates no script (its compiler and mock chain delegate to sigmastate-js). v6 is in scope because boxes, transactions and constants from v6 blocks go through the same entry points as earlier ones. Fleet does not implement the new data types yet (`UnsignedBigInt`, `Header` and `Option` constants): a row where it has to read one is coal, as `not-implemented`. |
| `kinds: ["Constant", "Box", "Transaction"]` | the wire kinds graded | Fleet's serializer covers constants (`SConstant`), boxes and transactions. It parses no ErgoTree body (its `ErgoTree` class reads the header, constants and template, never the body; a tree without the size flag is only walked to find its end), and has no bare `SigmaBoolean`, `Header` or block-transactions entry point. |
| `activation: false` | no rule tied to the activated script version | Fleet has no notion of the activated version: it does not validate consensus, so refusing a box whose tree is above it is the node's job. |
| `scripts: false` | no refusal for a script inside an object | Fleet holds a box's script as bytes and writes the same bytes back: refusing the box for what its script says is the node's job. What is decided outside the script stays in scope, and so does a script the node takes and writes back as other bytes, since the transaction's id is the hash of those. |

Kinds `Constant`, `Box`, `Transaction` dispatch to fleet's serializers.

## Build / run

```bash
# dev loop (ambient node >= 22.18 and pnpm >= 12, which fleet asks for; mise only lives in santa-run):
SANTA_DIR=~/projects/santa FLEET_IMPL=~/projects/fleet ./dev test   # sync → install → build → vitest
./dev run <santa-dir> <out-dir>            # exercise the real santa-run path

# what SANTA's conform calls (runner-integration §3):
./santa-run <impl-path> <santa-dir> <out-dir>
```

## A self-contained runner

Comet runs as a self-contained runner (SANTA's `docs/contract/runner-integration.md` §3): given a SANTA checkout, it
checks its own grader and selection against the checkout's `oracle/`, selects the vector files its `runner.json` declares,
runs each through Fleet, grades every entry by `vectors/grading.json` and writes `results.json` and `actuals/<rel>`.
SANTA's conform reads those, re-grades the actuals with its own grader (the canary) and puts the row on the board.

The machinery is in [`package/src/harness/`](package/src/harness/), and it is meant to be copied: it uses Node's
standard library only, nothing from Fleet. A TypeScript runner for another implementation takes the directory as it is
and supplies one function, its per-file function: a vector file's path and parsed document → its actuals by entry name.

| file | what it does |
|---|---|
| `grading.ts` | the grading language (`santa-grading/v1`): a strict parser and the interpreter |
| `selection.ts` | `runner.json`'s scope (refused as conform refuses it) and selection |
| `oracle.ts` | the self-checks against `oracle/` (every verdict case, every selection case) |
| `bounds.ts` | the bounded-file watchdog (§3a): a child per `limits` file in its own process group, killed past `memory_mb` or `wall_s`; an interrupted runner (SIGINT, SIGTERM, SIGHUP) kills the child's group first, then dies of the signal; Linux only |
| `results.ts` | `results.json` (`santa-runner-results/v1`) |
| `run.ts` | the verbs: `mainRun` (`run <runner.json> <santa-dir> <out-dir>`; it first removes the out-dir's `results.json` and `actuals/`, so a failed run leaves no earlier results) and `mainOne` (`one <santa-dir> <relpath> <out-file>`, a bounded file's child, which writes its own peak to `<out-file>.peak`) |

[`package/src/runner.ts`](package/src/runner.ts) shows the wiring: the per-file function, the child's command (this
same script under the same Node flags, as `one`), and the two verbs. The tests in
[`package/test/harness/`](package/test/harness/) come along with it (the whole directory: `santa.ts` and
`results-shape.ts` are helpers the specs import); they need only vitest and a SANTA checkout (`SANTA_DIR`), not Fleet,
and `npm run typecheck` checks them with the source (`tsconfig.test.json`). `oracle.spec.ts` and `run.spec.ts`
read the SANTA checkout when they load and fail without one, by design (a skipped oracle check would pass silently): a
host whose plain `npm test` must not need a checkout leaves those two out of it unless `SANTA_DIR` is set, and runs
them in a step of its own.

One limit of the port: `JSON.parse` reads every number as a double, so two integers beyond 2^53 that differ can compare
equal here where SANTA's santa-check (exact 64-bit integers) tells them apart. SANTA's vectors keep such values in
strings, so no comparison in the corpus reaches it; the canary would show it if one did.

## SANTA integration

SANTA carries this repo as the submodule `runners/comet`; its `./conform` finds it there (presence-as-state:
`runner.json` + an executable `santa-run`) and calls `santa-run` with Fleet's checkout, the SANTA checkout and an
output directory.

## Status

Full run of 2026-12-23, over SANTA `d619a5e` and Fleet `f93ecb1` (the
[scoreboard](https://mwaddip.github.io/santa/) has the current grades). The cells count,
as conform does, the rows where Fleet does what the JVM does: writes the same bytes, or
refuses the input. `not-implemented` rows have their own column; they are red too. The
285 rows the JVM refuses for a script are out of scope (`scripts: false`) and not counted.

| slice | kind | round-trip | reject | not-impl |
|---|---|---|---|---|
| `wire/v5/vendored` | Constant | 178/178 | | |
| | Box | 11/11 | | |
| | Transaction | 17/17 | | |
| `wire/v5/authored` | Constant | | | 5 |
| | Box | 5/5 | 4/4 | |
| | Transaction | 4/8 | 2/2 | 6 |
| `wire/v6/authored` | Constant | 4/7 | 1/3 | 8 |
| | Box | 196/233 | 9/13 | 1 |
| | Transaction | 216/286 | 18/28 | 3 |

Zero `panicked`. The 153 red rows, by cause:

| rows | cause |
|---|---|
| 42 | Fleet refuses a register or a context extension that holds a value other than a constant (such as `TrueLeaf`, `GroupGenerator`, a collection or `Tuple` node): "Unexpected type code". |
| 36 | Fleet writes other bytes. In 32 of them the JVM writes a box's script back from its parsed form (a `TrueLeaf` opcode becomes the constant `true`, a declared size is recomputed) and Fleet copies it. In 2 a script's declared size is too small: Fleet cuts the script there and reads the next bytes as the creation height. In 2 the entries of a context extension come out in another order. |
| 36 | Fleet refuses what the JVM reads: counts, lengths and indices that the JVM wraps to a signed 32-bit integer (18), boxes over 4096 bytes (16), a script whose declared size is too large (2). |
| 23 | `not-implemented`: `String` (11), `Header` (7), `UnsignedBigInt` (2) and function (2) constants, and one invalid ProveDlog key. |
| 16 | Fleet accepts bytes the JVM refuses for a field, a register or a constant, for example the creation height range, the type depth or v6 types in a context extension. |
