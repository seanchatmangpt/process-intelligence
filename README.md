# process-intelligence

`process-intelligence` is the research program and doctrine foundry for full-lifecycle process intelligence:
the place that studies the wasm4pm execution engine, the wasm4pm-compat type law, PM4Py as a comparative oracle,
and the academic and standards corpus, then issues ALIVE / PARTIAL verdicts that authorize (or refuse) downstream
change. The root `ggen.toml` describes the project as "Manufacturing the operating substrate for the Post-Cyberpunk
process intelligence research program" (`[project] name = "post-cyberpunk-foundry"`, version 30.1.2).
`CLAUDE.md` states the mission plainly: "~/process-intelligence is the research program; wasm4pm is one execution
product of that research." `COVENANT.md` defines what may be claimed and how verdicts are issued.
The repository is mostly Markdown (705 `.md` files), YAML and Turtle evidence plus a Python gate toolchain in
`tools/`, and a Rust crate under `sources/wasm4pm/`.

## Authority Table

| System | Role | Authority Level |
|---|---|---|
| **~/process-intelligence** | Research program: studies all systems, issues verdicts, authorizes downstream change | Research authority |
| **wasm4pm-compat** | Type foundry: paper-complete doorway, process-evidence type law, witness lattices | Type foundry |
| **wasm4pm** | Execution authority: branchless mining, conformance, replay, receipts, benchmarks | Execution authority |
| **ggen** | Manufacturing machinery: papers to source shapes, doctests, negative fixtures, receipt ledgers | Manufacturing machinery |
| **Blue River Dam** | Lifecycle authority: upstream closure layer, governance bounds, autonomic actuation authority | Lifecycle authority |
| **PM4Py** | Comparative oracle: conformance checking, process discovery, fitness/precision evaluation | Comparative oracle |
| **M&A decks** | Board projection surface: highest-value claim surface, buyer reliance proofs | Board projection surface |

## Repository Layout

The directory conventions below follow the table in `CLAUDE.md`, extended with `research/`, `tools/`, `tests/` and
`.github/workflows/`; every path exists at HEAD.

| Directory | Purpose |
|---|---|
| `doctrine/` | Immutable process law; never rebase, only add dated addendums |
| `standards/` | Public standards compliance maps (XES, OCEL, BPMN, ISO, SOC 2, GDPR) |
| `sources/papers/`, `sources/pm4py/`, `sources/wasm4pm/`, `sources/wasm4pm-compat/` | Source authority maps and atlases |
| `lifecycle/` | Process lifecycle state definitions and transition rules |
| `comparisons/`, `crosswalks/` | Cross-system capability matrices and type-law crosswalks |
| `ma/` | M&A claim taxonomy and board projections |
| `gaps/`, `audits/`, `adversarial/` | Structural gap documents, completeness audits, hostile findings |
| `checkpoints/`, `receipts/` | Phase milestone verdicts (ALIVE / PARTIAL / FAILED) and the receipt chain |
| `prompts/`, `experiments/`, `research/` | Downstream implementation prompts, benchmark fixtures, sub-programs |
| `tools/`, `tests/`, `.github/workflows/` | Executable gates, their unit tests, and the workflows that run them |

Other top-level entry points: `PROJECT.md` (architecture and milestone table for the Rust execution core),
`TEST_INFRA.md` (E2E test specification), `TEST_READY.md` (how to run the E2E suite), `FORWARD_DEPLOYMENT.md`,
and `ecosystem/castle-capability-intake.ttl`.

## Executable Gates

The repository's verdicts are checked by Python tools under `tools/`, run from the repository root as
`.github/workflows/alive-002.yml`, `.github/workflows/dfcm.yml` and `.github/workflows/definition-of-done.yml`
run them. They write receipts, so run them in a writable checkout. The alive-002 workflow first verifies the gate
implementation with `python3 -m unittest discover -s tests -v`, then executes the ALIVE_002 gate. The DFCM
compiler is CONSTRUCT_ONLY and is run twice so the two receipts can be compared for determinism.
`tools/dfcm.py` writes its `--output` path without creating the parent directory (`Path(args.output).write_text`),
so the `mkdir -p .dfcm-runtime` line below is required on a fresh checkout; `tools/verify_done.py` creates the
parent of its own output (`out.parent.mkdir`), so `.dod-runtime/` needs no such line.

```bash
mkdir -p receipts/runtime
python3 tools/verify_alive_002.py --receipt receipts/runtime/PROCESS_INTELLIGENCE_ALIVE_002.json
mkdir -p .dfcm-runtime
python3 tools/dfcm.py plan dfcm/process-intelligence.toml --root . --output .dfcm-runtime/receipt-a.json --check
python3 tools/dfcm.py plan dfcm/process-intelligence.toml --root . --output .dfcm-runtime/receipt-b.json --check
cmp .dfcm-runtime/receipt-a.json .dfcm-runtime/receipt-b.json
python3 tools/verify_done.py --root . --output .dod-runtime/done.json --check
```

`tools/verify_alive_002.py` (`build_receipt`) fails closed to `PARTIAL_ALIVE` unless doctrine >= 5, standards >= 10,
papers >= 7, and every open gap carries a resolution path. `tools/dfcm.py` enumerates and scores reversible
candidate designs and refuses any candidate requesting machine-state actuation (`REFUSED_DO_PATH`).
`tools/verify_done.py` does not run those two gates itself: it checks the `dod/process-intelligence.toml` manifest
(`definitions` and `required_files`) and emits a `RELEASE_CANDIDATE_DONE` standing from its own checks.
`.github/workflows/definition-of-done.yml` is what runs the ALIVE_002 and DFCM gates alongside it and composes all
three in its "Composite falsifier gate" step.
Six workflows exist under `.github/workflows/`; `tests/` holds the unit tests for each tool.

## Rust Execution Core (sources/wasm4pm)

`sources/wasm4pm/Cargo.toml` is the `wasm4pm` crate (version 30.1.2, `cdylib` + `rlib`), described as a
"High-performance cryptographically sandboxed WASM execution engine for process intelligence". Its only dependency
is the sibling path crate `../wasm4pm-compat/compat`. `PROJECT.md` maps the crate: `src/evidence.rs` (the
`Evidence<T, State, Witness>` type law and lattices), `src/petri.rs` (token game, soundness, reachability),
`src/safety.rs` and `src/ffi.rs` (sandbox boundary checks and the FFI surface). `TEST_READY.md` gives the runner:
from `sources/wasm4pm`, `cargo test --test e2e_tests` is expected to pass all 10 E2E tests with exit code 0
(`tests/e2e_tests.rs` holds 10 `#[test]` functions).

## CASTLE Capability Intake

`tools/castle_capability_intake.py` (commits `03f6e05` and `6a5d6a2`, both 2026-09-29) is a descriptive,
side-effect-free registry. It binds the `ash_ex4pm` donor (`ASH_PROCESS_PROJECTION`, disposition `WRAP`, runtime
placement `ASH_ADAPTER`) to the `PROCESS_ANALYTICS` owner capability at authority ceiling `CONSTRUCT`;
`process_execution_authority()` always returns `False`. The standing is `CANDIDATE` per
`ecosystem/castle-capability-intake.ttl`. It grants no process-execution authority.

## Research Phases

| Phase | Scope |
|---|---|
| 0 | Foundation and doctrine lock (Blue River Dam, Autonomic Knowledge Actuation, Full-Lifecycle Process) |
| 1 | Source authority mapping and type-law crosswalks (PM4Py atlas, wasm4pm and compat maps) |
| 2 | Paper-to-fixture mapping for every process type claim |
| 3 | PM4Py benchmarking as the comparative oracle |
| 4 | Lifecycle map: the lifecycle states and transition rules |
| 5 | Public standards gravity (XES, OCEL, BPMN, ISO, SOC 2, GDPR) |
| 6 | M&A claim taxonomy and diligence requirements |
| 7 | Downstream prompt manufacturing (wasm4pm refactor, compat gap close, ggen projection) |
| 8 | Experiment and fixture completeness |
| 9 | Source completeness audits |
| 10 | Lifecycle and M&A completeness audits |
| 11 | Final integration and the authoritative checkpoint |

## ALIVE Gate Criteria

`checkpoints/RESEARCH_CRITERIA.md` defines the ALIVE_001 gate: every threshold must hold at once, otherwise the
verdict is PARTIAL ("PARTIAL is not failure; PARTIAL is the bill of materials for the next transition").
The minimums are doctrine 15, standards 10, `sources/papers/` 8, `sources/pm4py/` 5, `sources/wasm4pm/` 3,
`sources/wasm4pm-compat/` 3, lifecycle 8, comparisons 5, crosswalks 4, ma 6, adversarial 3, gaps 2, commits 80.
The sealed verdict is `checkpoints/PROCESS_INTELLIGENCE_ALIVE_001.md`; the later, machine-checked gate is
ALIVE_002, defined in `checkpoints/ALIVE_GATE_ASSESSMENT_ADDENDUM_004.md` with its receipt at
`receipts/PROCESS_INTELLIGENCE_ALIVE_002.json`. `checkpoints/` holds the full verdict series, including the
PARTIAL and DFCM checkpoints.

## Downstream Authorization Law

- No wasm4pm refactor may be authorized until this research program speaks.
- No compat gap may be closed without a research program finding documenting the gap.
- No M&A claim may be projected without research program grounding in process evidence and paper law.

Per `COVENANT.md`, claims such as "wasm4pm supports X", "PM4Py cannot do X" or "board-admissible" are forbidden
without direct evidence, and assumption-based findings are PARTIAL (`COVENANT.md`); `CLAUDE.md` directs that such
findings be documented in `gaps/`, not `doctrine/`.

## See Also

- `COVENANT.md` — Research covenant: what may and may not be claimed
- `CLAUDE.md` — Claude Code instructions, commit types and directory conventions for this repo
- `PROJECT.md` — Architecture, milestones and code layout of the Rust execution core
- `TEST_INFRA.md`, `TEST_READY.md` — E2E test specification and runner command
- `doctrine/` — Immutable process law
- `gaps/` — Documented structural gaps requiring remediation
- `checkpoints/` — Phase milestone verdicts; `receipts/` — receipt chain and registry

## Repository status

| Item | Value | How it was derived |
|---|---|---|
| As-of commit | `4f2b1eaca5` | `git -C /Users/sac/process-intelligence rev-parse HEAD` |
| Branch | `main` | `git -C /Users/sac/process-intelligence branch --show-current` |
| Primary language | YAML (31,930 lines across 180 files), then Rust (25,393) | `git ls-tree -r --name-only HEAD \| grep -E '\.ya?ml$' \| xargs -I{} git show HEAD:{} \| wc -l` |
| Active source lines | 78,897 across `.rs .yaml .py .js .ts .sh .toml .ttl` | per extension: `git ls-tree -r --name-only HEAD \| grep -E "\.<ext>$" \| xargs -I{} git show HEAD:{} \| wc -l`, summed |
| Markdown evidence | 705 files, 130,589 lines | `git ls-tree -r --name-only HEAD \| grep -c '\.md$'` |
| Reachable commits | 1000 | `git rev-list --count HEAD` |
| Last commit | 2026-12-05 (`chore: preserve in-flight work (sweep 2026-12-05)`) | `git log -1 --format='%cI %s'` |
| Status | **active** | Last commit 2026-12-05 is 3 days before the 2026-12-08 as-of date; README last changed 2026-11-16 |
