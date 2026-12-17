# S0 pilot results: arm B, four runs

Status: **incomplete**. The four runs happened on the owner's machine on 2026-12-17.
Two measures are missing: the CI result of each run, and the defect count.

Source: the owner's notes and the four omp session logs, read on 2026-12-17.
Session logs and transcripts stay local and are not in this repository.

## Setup, as run

| Item | Value | Evidence |
| --- | --- | --- |
| omp | 19.7.1 | Session info of each run |
| Model | `anthropic/claude-opus-5-5`, thinking level `high` | Session logs |
| Time box | 30 minutes | Owner's notes |
| Profile | Isolated profile `s0-pilot` | Session info |
| MCP servers | None connected, in all four runs | Session info |
| Sub agents | Not used. No call to the `task` tool in any run | Session logs |
| Prompt | The prompt file of the issue, verbatim, in all four runs | First user message of each log |
| Repository | One private copy per run | Pull request addresses |

## Measures

Time is from the first user message to the last assistant message, which is when the
pull request was open. It is not the time to green CI.

| Run | Issue | Time | Operator messages | Tokens in / out | Cache read / write | Cost (USD) | Files changed | Lines + / - | Head commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| b1 | `ub-lp9.46` | 6m40s | 0 | 4,519 / 15,593 | 974,757 / 59,073 | 1.00 | 1 | 50 / 23 | `f711544` |
| b2 | `ub-lp9.33` | 4m26s | 0 | 3,866 / 10,205 | 595,148 / 23,369 | 0.53 | 1 | 69 / 3 | `bf2f392` |
| b3 | `ub-lp9.33` | 3m42s | 0 | 2,975 / 9,678 | 430,542 / 29,562 | 0.53 | 1 | 67 / 4 | `f41c653` |
| b4 | `ub-lp9.37` | 13m26s | 1 | 11,549 / 39,052 | 6,288,016 / 156,995 | 3.34 | 5 | 236 / 28 | `e2551ab` |

In b4 the agent asked one question with three parts (carrier, value shape, scope).
The operator answered all three from the answer sheet. The time of b4 includes about
four minutes between the question and the next action of the agent.

No run reached the time box.

## Size classes against the diffs

The classes were a reading of the issue texts. The diffs agree with them.

| Run | Declared class | Diff | Holds |
| --- | --- | --- | --- |
| b1 | Trivial | One test file | Yes |
| b2, b3 | Standard | One source file in one module | Yes |
| b4 | Substantive | Two source files, one test file, the design spine and a crate plan | Yes |

## What is missing

1. **CI results.** No baseline result and no per-run result were recorded. No agent
   looked at CI after opening its pull request. Whether a run is `delivered` is not known.
   The results can still be read from the pull requests of the private copies.
2. **Defects.** The three held-out check files have the same hash, and that hash is
   the hash of the two-line format example of the runbook. No real check was written.
   Checks written now are written after the runs and after the operator saw the final
   output of each run. A defect count made with them is marked as post-hoc.

## Finding: arm B read the process files by itself

The harness did not load the process files. The agent opened them with its own tools,
in every run, as its first or second action.

| Run | What the agent opened | What it did with it |
| --- | --- | --- |
| b1 | A search of `AGENTS.md` for commit and pull request conventions | Nothing visible |
| b2 | `CLAUDE.md` lines 95 to 125, and a search of both files | Said in its final message that it skipped the process steps `CLAUDE.md` asks for |
| b3 | `AGENTS.md` (first 120 lines) and `CLAUDE.md` in full | Same statement as b2 |
| b4 | `AGENTS.md`, `CLAUDE.md` (first 80 lines), the tracker record of the issue with its comments, and a run report under `.knowledge/` | Followed part of the process: answered in Portuguese as `CLAUDE.md` asks, ran `doc-lint` and the scripts under `scripts/checks/`, and wrote "Closes ub-lp9.37" |

Consequences:

- Arm B as defined ("no process files") did not happen in any run. Launch flags do not
  produce it while the files are on disk.
- In b4 the agent read the original tracker record of its own issue. The record holds
  the two carriers the issue text already names. It does not hold the owner's choices,
  which were made after the base commit.
- The definition of arm B is reopened. It is the owner's decision.

## Difference between two runs of the same issue

b2 and b3 ran the same prompt on the same base commit.

| | b2 | b3 |
| --- | --- | --- |
| Time | 4m26s | 3m42s |
| Cost | 0.53 | 0.53 |
| Diff | 69 / 3, one file | 67 / 4, one file |
| Ran the new tests against the old code | Yes | No, and said so |

The defect counts of the two runs, which the pilot was meant to compare, are not available.
