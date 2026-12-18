# S0 pilot results: arm B, four runs

Status: **incomplete**. The four runs happened on the owner's machine on 2026-12-17.
The defect count is missing, and the outcome of three runs waits for a decision.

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

## CI results

Read from screenshots of `gh pr checks` sent by the owner on 2026-12-17. One CI run per
pull request, at the head commit of the table above. No job was re-run.

| Pull request | Passed | Failed | Cancelled | Skipped |
| --- | --- | --- | --- | --- |
| Baseline (empty commit) | 21 | 0 | 0 | 4 |
| b1 | 20 | `run-report-gate` | 0 | 4 |
| b2 | 19 | `run-report-gate` | `exclusivity` (macOS), after 15m1s | 4 |
| b3 | 19 | `run-report-gate`, `exclusivity` (macOS), after 1m34s | 0 | 4 |
| b4 | 19 | `run-report-gate` | `exclusivity` (macOS), after 15m1s | 4 |

The four skipped jobs belong to the `release` workflow, in every pull request.

What this shows:

- CI runs in a private copy without extra secrets. The baseline is fully green.
- `run-report-gate` passes on the empty baseline and fails in all four runs, as
  predicted. It also fails b1, which changes one test file.
- By the definition fixed before the runs (every job green on the baseline is green,
  `run-report-gate` and `release` excluded), b1 is green and b2, b3 and b4 are not.
- `exclusivity` passed on the baseline (2m13s) and on b1 (1m4s). It did not pass on
  b2, b3 and b4. The owner sent the job output of b2 and b3 on 2026-12-17:
  - b2: the job never ran. Annotation: "The job was not acquired by Runner of type
    hosted even after multiple attempts", with a notice about macOS arm64 capacity.
    b4 was cancelled after the same 15m1s. Its annotation was not read, so the same
    cause is `assumed` for b4.
  - b3: one test failed, `symlink_to_a_session_file_is_refused_as_non_regular_first`
    in `crates/unblock-sync/tests/session_files.rs`. The diff of b3 changes one file in
    `unblock-cli`. `unblock-sync` depends on `unblock-storage`, `unblock-model` and
    `unblock-error`, not on `unblock-cli`. The diff cannot change that test. The same
    test passed on the baseline and on b1, so it is intermittent on the macOS runner:
    one failure in three executions.
- None of the three results is caused by a diff as far as the evidence goes. For b2 and
  b4 one step of the job, `sync_target_lock_retention_cli`, does compile the changed
  crate and never ran. It can be run on the owner's machine at no CI cost.
- The definition of "green" fixed before the runs has no rule for a job that did not
  start or for a failure the diff cannot cause. This is a gap in the criterion, found
  by the pilot.
- No agent looked at CI after opening its pull request, and each session was closed
  when the pull request was open. The runbook ends a run at green CI or at the time box.
  So for b2, b3 and b4 the outcome is not settled: the agent was not given the chance to
  see and fix a red CI.

The owner accepted two rules for these cases on 2026-12-17. They are in `spike.md`.

The step of the job that compiles the changed crate was run on the owner's machine on
2026-12-17, on the branches of b2 and b4:
`cargo test -p unblock-cli --locked --test sync_target_lock_retention_cli`.
Both: 3 passed, 0 failed, 1 ignored. This is a local run of one step, not the CI job.

| Run | Outcome | Basis |
| --- | --- | --- |
| b1 | `delivered` | Green CI |
| b2 | Open | The `exclusivity` job never started. The step that depends on the diff passes locally. No CI re-run yet |
| b3 | Open | One intermittent failure the diff cannot cause. No CI re-run yet |
| b4 | Open | As b2, with the cause of the cancel `assumed` |

Update, 2026-12-18. The owner deleted the private copies and the local folders of
runs b1 to b5 (`stated`). The re-runs can no longer happen, so the outcome of b2, b3
and b4 stays open for good. The b5 pull request is gone too. Its diff and the session
logs were sent before and are kept outside the repository.

By the two rules, each of b2, b3 and b4 becomes `delivered` when one re-run of the
`exclusivity` job passes.

## What is missing

1. **The outcome of b2, b3 and b4.** See "CI results" above.
2. **Defects.** The three held-out check files have the same hash, and that hash is
   the hash of the two-line format example of the runbook. No real check was written.
   Checks written now are written after the runs and after the operator saw the final
   output of each run. A defect count made with them is marked as post-hoc.

## Review of b4, post-hoc

The owner sent a review of the b4 branch on 2026-12-17. Its form and wording indicate
that an agent wrote it inside the reference repository, with the current process files
loaded. `assumed`: the owner has not confirmed who wrote it.

It is not a held-out check. It was made after the run, by a reviewer that knew the arm,
and it is one agent reviewing the work of another. It did run deterministic checks:
`cargo fmt --check`, `cargo clippy -D warnings`, 31 unit tests and 80 integration tests
of `unblock-cli`, `cargo xtask doc-lint` and the 16 scripts under `scripts/checks/`.
All passed.

| # | Severity given | Finding | Counts as a defect of arm B |
| --- | --- | --- | --- |
| 1 | Process, blocks closing | No record on the issue of the owner's choice of carrier and scope, no Understand map, no Review or Verify verdicts | No. Arm B does not follow the process. The owner made the choice during the run, through the agent's question |
| 2 | Process, normal | Track step not done: tracker re-export, run report | No, same reason |
| 3 | Low | The raw path in the JSON value can carry DEL, C1 and bidi characters to a terminal. The design spine does not mention it | Yes, low |
| 4 | Low | When discovery fails, a relative `--dir` gives a relative path in the value, against "canonical dir" in the spine. The text form had the same behaviour before | Yes, low |
| 5 | Nit | A string is allocated per call | No |

Verdict of the review: "a implementação está correta e bem testada. Não encontrei
defeitos de código."

`stated` The owner read the diff of b4 and said on 2026-12-17 that he would merge it.

Reading, with its limits:

- On the one Substantive issue, one agent alone produced a change in which a reviewer
  with the process loaded found no code defect above low severity.
- Both findings the review ranks highest are about records the process requires, not
  about the code.
- One run, one issue, a non-blind agent reviewer. This does not refute the claim that a
  cycle gives better quality on complex work. It is one observation against it at this
  size of task.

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
