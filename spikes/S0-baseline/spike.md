# S0: baseline

Status: **draft, not started**. The exit criterion is not set.
Source: "factorline: product concept v0", sections "Spikes first", "Spike plan" and
"Findings from two independent reviews", read on 2026-12-17.

Provenance marks:

- `stated`: taken from the concept doc.
- `assumed`: proposed by the author of this file. Not confirmed by the owner.
- `open`: nobody has answered. Blocks the first run.

A section heading with a mark applies it to everything in the section.

`assumed` The criteria in this file are frozen when the first run starts. After that,
this file changes only by adding results.

`assumed` The doc says each spike is one unblock issue in Explore mode, with its result
stored as a dossier. The dossier record types are not specified yet, so this file stands
in for both until they are.

## Question

`stated` Does the factorline cycle beat the current process and one agent behind CI?
S0 is in wave 0 and runs before every other spike.

## Decision that depends on it

- `stated` The doc asks for "the numbers that would stop the project" before the first run.
- `stated` The review finding "Delegation is mandatory and the four roles are fixed"
  proposes that S0 decides whether delegation becomes a policy value per size class.
  The finding is open, not a decision.

## Method

`stated` Run three real issues, one Trivial, one Standard and one Substantive, three ways.
Record time, cost and defects for each.

The arm names are `stated`. The definitions are `assumed`.

| Arm | Name in the doc | Definition |
| --- | --- | --- |
| A | The current process files | The process files of the reference repository, unchanged |
| B | One agent behind CI | One agent session, no process files, no sub agents. CI is the only gate |
| C | The factorline cycle by hand | The phase table of the doc, followed by hand. No CLI exists, so the operator checks each phase exit condition against the table |

### Controls (`assumed`)

| Control | Confound it removes |
| --- | --- |
| Every run starts from the same base commit, in a fresh checkout, a fresh session and its own private copy of the repository. The process files stay on disk in every arm, and arms B and C launch the harness without loading them | Leftover state, one run reading the result of another, and process files that load by themselves in arm B |
| The same harness, harness version and main-session model in every run. Arm C may give its scout a cheaper model, as the doc describes. All are recorded | A difference caused by the tool and not by the process |
| The issue text, with its acceptance criteria, is written once before any run and used verbatim in all arms | The operator wording the request better the second time |
| An answer sheet per issue is written before any run. It holds what the user would answer when asked. The operator answers from it in every arm, and records each question it did not cover | Arm C getting user input in Classify and Decide that the other arms never get |
| Held-out checks per issue are written before any run and kept outside the repository. Only their hash is committed before the runs. The content is committed after the last run | Defects judged after seeing the result, and agents reading the checks |
| The order of arms rotates per issue (A B C, B C A, C A B) | The operator learning the issue. This reduces the effect and does not remove it |
| The judge sees the production code diff only, without specs, tests, dossier files or commit messages, and is not told the arm | The judge recognising the arm |

### Measures (`assumed`)

| Measure | Definition |
| --- | --- |
| Time | Wall clock from the opening prompt to the first pull request with green CI. Time spent on manual phase checks in arm C is logged separately |
| Operator load | Number of operator messages after the opening prompt |
| Cost | Tokens for the whole run, sub agents included. Whether the harness reports sub agent tokens is unverified and is checked before the first run |
| Defects | Number of held-out checks that fail on the diff of the first pull request with green CI, before any later fix. Judge findings are recorded and do not enter the criterion |
| Outcome | `delivered`, or `abandoned` when no pull request has green CI inside the time box |

`open` The time box per run.

## Fixture

### Reference repository

`stated` The owner proposed `websublime/unblock` on 2026-12-17.

Checked on 2026-12-17 at commit `0502ba0` (a shallow clone of the default branch):

| Condition | Result | Evidence |
| --- | --- | --- |
| Holds the current process files | Yes | `CLAUDE.md`, `AGENTS.md`, `docs/PROCESS.md`, `docs/STYLE.md`, `.claude/agents/` (12 agent files), `.claude/settings.json` with hooks |
| Issues without a public fix | Yes, for open issues | `.unblock/issues.jsonl`: 150 issues, 80 not closed. Not checked: whether a branch or an open pull request already holds a fix for any of them |
| CI runs on pull requests | Yes | `.github/workflows/ci.yml` has a `pull_request` trigger |
| A stack the owner knows | `assumed` | Rust workspace, the owner's own repository |

Arm B and arm C cannot simply delete the process files. The `doc-lint` job and the
scripts under `scripts/checks/` read `CLAUDE.md` and `docs/PROCESS.md`, so CI is expected
to fail without them. Not run.

`stated` The harness of the pilot is omp (owner, 2026-12-17).

The source of the npm package `@oh-my-pi/pi-coding-agent` 19.7.1, read on 2026-12-17,
has the launch flag `--no-context-files`, described as "Disable context files (AGENTS.md,
CLAUDE.md, ...)" (`src/commands/launch-help.ts`). With it, context file discovery is
skipped (`src/sdk.ts`, `pinnedContextFiles`). The flags `--no-rules`, `--no-skills` and
`--no-extensions` also exist (`src/cli/flag-tables.ts`). Read in source only. No live run.

`assumed` Arm B and arm C keep the process files on disk and launch omp with
`--no-context-files --no-rules --no-skills --no-extensions`.

Read in the same source: the provider for Claude-style project folders registers MCP
servers, context files, skills and slash commands only (`src/discovery/claude.ts`), and
agent files under `.claude/agents` are skipped on purpose (`src/task/discovery.ts`).
No loader for the hooks of `.claude/settings.json` was found in that provider. Other
providers were not read, so this is `unproven`, not `refuted`.

The launch flag `--only-mcp` loads only the named MCP servers. A name that matches no
server loads none (`src/mcp/config.ts`). Read in source. No live run.

The CI of the reference repository enforces part of the current process. Its
`run-report-gate` job fails a substantive pull request that has no run-report under
`.knowledge/`. `stated` The owner accepted on 2026-12-17 that "green" means every job that is green on a
baseline pull request, with `run-report-gate` and the `release` workflow excluded in
every run. The list is in `pilot-runbook.md`.

`stated` Two rules were added after the pilot and accepted by the owner on 2026-12-17.
They apply to arms A, B and C from now on.

- A job that did not start is not a result. It is run again.
- A failure in a crate that the diff neither changes nor causes to recompile gets one
  re-run. If the re-run passes, the job counts as green. The claim that the diff cannot
  cause the failure needs evidence from the dependency graph, recorded with the result.

The agent can still open the process files with its tools, so each run records whether
it read `CLAUDE.md`, `AGENTS.md` or `docs/PROCESS.md`.

`assumed` Many issue texts name steps of the current process and end with a choice
left to the owner. The issue texts for the spike are rewritten without process terms,
and each such choice goes into the answer sheet.

`stated` The three issues, their texts and their answer sheets are in `fixture.md`,
accepted by the owner on 2026-12-17.

### Still `open`

- omp version and models.
- Held-out checks, written by the owner and not by an agent.
- Who operates and who judges. `assumed` Not the same person.

`assumed` The fixture is committed here once the runs are over.

## Pilot

`stated` Accepted by the owner on 2026-12-17. The owner has no stop number yet, and no
measurement exists to base one on.

Before the exit criterion is frozen, arm B alone runs on the three issues, with the
Standard issue run twice. Four runs. The pilot uses the controls and measures above.

| The pilot gives | It settles |
| --- | --- |
| Time and tokens of the baseline | K, the cost ceiling |
| The difference between two runs of the same cell | M, the defect margin, and the number of runs |
| Defects of the baseline | Whether the issues discriminate. `assumed` If arm B has zero defects on all three, the issues are replaced before any other run |

The exit criterion, K, M and the stop number are written after the pilot and before any
run of arm A or arm C. They do not move after that.

`assumed` Known cost: the owner sees the result of arm B before setting the numbers,
which can bias K.

`assumed` Pilot runs count as arm B results only if the issues are kept.

## Exit criterion

`open` **Not set.** The owner writes the numbers after the pilot. Arms A and C do not start without them.

Everything below in this section is a proposal, `assumed`, to accept, change or replace.
It follows the open review proposal to write the number of runs, the threshold and the
consequence of a fail before each spike.

Per issue, arm C is compared with each other arm X:

- C **beats** X when C is `delivered` and either X is `abandoned` or C has at least
  M fewer defects than X.
- C **loses** to X when C is `abandoned` and X is not, or C has at least M more defects
  than X, or the defect counts are within M and C used more than K times the tokens of X.
- Otherwise the comparison is a **tie**.

| Field | Proposal |
| --- | --- |
| Pass | C beats both A and B on the Standard and on the Substantive issue |
| Fail | C loses to B on the Standard and on the Substantive issue |
| Inconclusive | Anything else |
| M, defect margin | `open`. It depends on how much two runs of the same cell differ, which nobody has measured. Proposal: run arm B on the Standard issue twice first. If the two defect counts are equal, M is 1 and each cell runs once (9 runs). If they differ, each Standard and Substantive cell runs three times and the median is compared (21 runs) |
| K, cost ceiling | `open`. The owner's number. No basis exists to propose one |
| Consequence of a fail | Mandatory delegation and the phase list are reopened per size class before any other spike |
| Consequence of inconclusive | The tied cells are run once more under the same criteria. A second inconclusive is treated as a fail |
| Trivial issue | Reported, not part of pass or fail. The Trivial path of the cycle is close to arm B, so the comparison is weak |
| Stop number | `open`. The proposal above reopens the design. It does not say what result ends the project |

## Known limits (`assumed`)

- Three issues from one repository and one stack. The result does not transfer.
- The operator knows which arm is running, and learns each issue across arms.
- Arm C is run by hand. It measures the cycle as a procedure, not the CLI, the adapters
  or the hooks.
- With defect counts near zero in every arm, the criterion is decided by cost alone.

## Where it runs

`assumed` S0 needs a coding harness and runs on a developer machine.
`stated` Transcripts stay local. Only structured results are committed.

## Results

Nothing has run.

| Issue | Arm | Run | Order | Time | Manual check time | Operator messages | Tokens | Defects | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Result (`pass`, `fail` or `inconclusive`): none.
