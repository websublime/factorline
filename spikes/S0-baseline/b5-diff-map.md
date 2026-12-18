# b5: map of the diff

A map for the owner's review, not a verdict. Made on 2026-12-18 from `git diff --stat`
and the full diff of the b5 pull request, both sent by the owner. The diff itself is
not in this repository.

Total: 76 files, 2,306 lines added, 214 removed.

## By kind

| Kind | Files | Added | Removed |
| --- | --- | --- | --- |
| Source | 19 | 1,157 | 56 |
| Tests and benches | 19 | 652 | 64 |
| Snapshots | 8 | 232 | 9 |
| Docs and process files | 12 | 127 | 38 |
| Run report and wiki index | 2 | 86 | 0 |
| Claims scripts | 14 | 44 | 44 |
| Build files | 2 | 8 | 3 |

## Reading order

Eighteen files carry about 1,850 of the 2,306 added lines. The other 58 files are
mechanical consequences.

### 1. The decision (3 files, about 85 lines)

Read these first. If the decision is wrong, the code does not need reading.

- `docs/PRD.md`: the new D60 row and the FR-19 line.
- `docs/plans/01-design-spine.md`: +45.
- `README.md`: +37, the user-facing description of `policy.toml`.

### 2. The core logic (4 files, about 930 lines)

- `crates/unblock-policy/src/gates.rs`: new, 570 lines. The evaluator.
- `crates/unblock-policy/src/error.rs`: +163. The blocked-gate error and its context.
- `crates/unblock-engine/src/session/gates.rs`: new, 120 lines. Where the engine applies gates.
- `crates/unblock-config/src/policy_file.rs`: new, 73 lines. Reading the file.

### 3. The wiring (8 files, about 200 lines)

- `crates/unblock-engine/src/session/write.rs` +58 and `organization.rs` +31.
- `crates/unblock-mcp/src/tools/dto.rs` +35, `issue.rs` +35, `claim.rs` +9.
- `crates/unblock-mcp/src/options.rs` +18: the contract version, v1.13 to v1.14.
- `crates/unblock-error/src/code.rs` +11.
- `crates/unblock-policy/src/lib.rs` +15.

### 4. The new tests (2 files, 477 lines)

- `crates/unblock-engine/tests/gates.rs`: new, 282 lines.
- `crates/unblock-mcp/tests/gates.rs`: new, 195 lines.

The test names say which behaviour is covered.

### 5. The public contract (1 file, 169 lines)

- `crates/unblock-mcp/tests/snapshots/contract_suite__schema_bundle.snap`. The schema
  that MCP clients see.

## Mechanical, 58 files

| Group | Files | What changed |
| --- | --- | --- |
| Existing tests and one bench | 17 | Calls updated for the new `gates` argument of the engine's update, claim and close. +175, -64 |
| Claims scripts | 14 | The decision range `D1..D59` became `D1..D60` and the contract id v1.13 became v1.14, in each script |
| Small snapshots | 7 | Regenerated |
| Docs | 7 | One to four lines each, range and version updates |
| `AGENTS.md`, `CLAUDE.md` | 2 | Regenerated block, range update |
| Other source | 7 | One to six lines each: module declarations and exports |
| Build files | 2 | Two dependencies moved into `unblock-policy` |
| Run report and wiki index | 2 | The agent's own account of the run |

## Points to look at

These are questions the map raises. None is a finding.

1. **Who vouches for a gate.** Evidence is sent by the caller on the call and is not
   stored. The caller that wants to close an issue is the one that says `ci_green` is
   `pass`. The agent named this cost in its question ("the caller attests to the results
   itself") and the owner picked this option of two.
2. **No separate read.** The owner's written expectation was a separate read. The
   result has none. The owner answered "use your judgement" when asked.
3. **No bypass.** Decided by the agent. The way out is editing `policy.toml`.
4. **A malformed `policy.toml` blocks every status change.** Chosen by the agent as a default.
5. **The contract version moved to v1.14.** The owner wrote no expectation on this.
6. **One check was rewritten to fit the code.** In `scripts/checks/d57-config-layers-claims.sh`
   the row Q45 pins a different line of `unblock-error/src/code.rs` than before, because
   formatting moved it. The other 13 scripts only follow the range and version change.
7. **The engine's public functions changed signature.** `update`, `claim` and
   `close_with_suggestions` take a new argument. Every caller was updated.
