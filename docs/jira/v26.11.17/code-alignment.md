# code-alignment — process-intelligence v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/process-intelligence`
- Branch at generation: main
- HEAD: 36705f4ba17682914361c977da1c14964b242791
- Tracked files: 1653
- Tracked docs markdown: 11

## Build manifests (tracked at the commit above)
- `ggen.toml`
- `CLAUDE.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 29
- `.chatmangpt`: 1
- `.claude`: 2
- `.ggen`: 8
- `.github`: 6
- `adversarial`: 6
- `atlas`: 7
- `audits`: 38
- `blue_river_dam`: 5
- `checkpoints`: 18
- `comparisons`: 11
- `construct8-market-physics`: 65
- `cross-project-coordinate-alpha`: 45
- `crosswalks`: 10
- `dfcm`: 1
- `docs`: 11
- `doctrine`: 39
- `dod`: 1
- `ecosystem`: 2
- `experiments`: 74
- `fanout`: 3
- `firmament`: 7
- `gaps`: 16
- `ggen`: 91
- `lifecycle`: 42
- `linkedin-public-canon`: 9
- `livestream`: 5
- `ma`: 42
- `otel-weaver`: 59
- `phd-thesis`: 428
- `prompts`: 26
- `queries`: 1
- `receipts`: 22
- `research`: 323
- `schemas`: 1
- `sources`: 134
- `standards`: 52
- `templates`: 1
- `tests`: 5
- `tools`: 4
- `verification`: 3

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/process-intelligence
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
