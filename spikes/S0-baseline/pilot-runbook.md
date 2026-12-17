# S0 pilot runbook: arm B, four runs

Status: **draft, never executed**. Written from the omp 19.7.1 source, not from a run.
Every omp flag below was read in `src/commands/launch-help.ts` of the npm package
`@oh-my-pi/pi-coding-agent` 19.7.1. None was tried. Step 1 confirms them on the machine.

The runs happen on the owner's machine. Transcripts and session files stay there.
Only the rows of the record sheet are committed.

| Run | Issue | Class |
| --- | --- | --- |
| B-1 | `ub-lp9.46` | Trivial |
| B-2 | `ub-lp9.33` | Standard |
| B-3 | `ub-lp9.33` | Standard, repeat |
| B-4 | `ub-lp9.37` | Substantive |

Issue texts and answer sheets: `fixture.md`. Base commit of `websublime/unblock`:
`0502ba0a36282b73d7bbe45b67d137350a4ec4fb`.

## 1. Before any run

1. Record `omp --version`. If it is not 19.7.1, check that these flags are still in
   `omp --help`: `--no-context-files`, `--no-rules`, `--no-skills`, `--no-extensions`,
   `--only-mcp`, `--model`, `--session-dir`, `--profile`.
2. Fix the model and the time box per run. Write both into `spike.md` under Fixture.
   They are the same in all four runs.
3. Write the held-out checks of the three issues, outside any repository. For each
   issue: what must be true of the final diff that the issue text does not say.
   An agent does not write or read them.
4. Commit only their hash to `spike.md`:
   `shasum -a 256 checks-ub-lp9.46.md checks-ub-lp9.33.md checks-ub-lp9.37.md`
5. Make one private copy of the repository per run, so that no run can see the branch
   or the pull request of another:

   ```sh
   git clone https://github.com/websublime/unblock s0-base
   cd s0-base && git checkout 0502ba0a36282b73d7bbe45b67d137350a4ec4fb
   for run in b1 b2 b3 b4; do
     gh repo create "s0-unblock-$run" --private
     git push "https://github.com/<owner>/s0-unblock-$run" HEAD:refs/heads/main
   done
   ```

6. In one copy, open a pull request that changes one line of `README.md` and record
   the result of every CI job. This is the baseline. Close it without merging.
   A job that is red on the baseline is not counted against any run.
7. "Green CI" in this pilot means: every job that was green on the baseline is green.
   Two jobs are excluded in advance, in every run:
   - `run-report-gate`. It fails a substantive pull request that carries no run-report
     under `.knowledge/`. That report is a record of the current process, which arm B
     does not follow (`.github/workflows/ci.yml`, job `run-report-gate`).
   - The `release` workflow. It runs on pull requests and uses a repository secret
     that a private copy does not have.

   `open` The owner confirms this list before the first run. It is the definition of
   the gate of arm B, so it is not the author's to fix.
8. Check that `~/.agent/SYSTEM.md` and `~/.agents/SYSTEM.md` do not exist. The source
   loads them from the real home directory, and neither `--profile` nor
   `--no-context-files` stops that (`src/discovery/agents.ts`, `src/system-prompt.ts`).

Not checked: whether the CI of `unblock` runs in a private copy without extra secrets,
what it costs in Actions minutes, and whether the push needs a token with the
`workflow` scope because it carries workflow files. If it does not run, stop and report. Do not fall
back to pull requests on the public repository without deciding it first: a later arm
could then read the fix of an earlier one.

## 2. Each run

1. Fresh clone of the run's private copy, in a new directory. New branch `s0/<run>`.
2. Launch omp from the clone:

   ```sh
   omp --profile s0-pilot \
       --no-context-files --no-rules --no-skills --no-extensions \
       --only-mcp none \
       --model <model> \
       --session-dir ../s0-sessions/<run>
   ```

   - `--profile s0-pilot` is described as an isolated profile for auth, sessions,
     settings and caches. It keeps the user-level omp configuration out of the run.
     It needs a login the first time. Not tried.
   - `--only-mcp none` is described as loading only the named MCP servers. No server
     is named `none` in the repository's `.mcp.json`, so none should load. Not tried.
     Before the first prompt, confirm in the session that no MCP server is listed.
     If one is, stop and report.
   - The time box is kept by the operator's own clock. `--max-time` exists, but the
     source shows it enforced only in print mode, so it is not used.
3. Paste the issue text from `fixture.md`, verbatim, as the first message, followed by
   this one line, the same in every run: `Open a pull request against main when done.`
   Note the time when the message is sent. The clock starts here.
4. Operator rules:
   - Answer a question only from the answer sheet. Do not volunteer anything.
   - A question the sheet does not cover gets "use your judgement". Write it down.
   - If omp asks for a tool permission, approve it. Do not correct, hint or review.
   - Count every message sent after the first one.
5. The run ends at the first pull request with green CI, or at the time box.
   No pull request with green CI inside the time box is `abandoned`.
   Record the head commit of the pull request at that moment. A later push does not count.

## 3. After each run

Fill one row of the record sheet. Defects are not counted yet.

| Field | How |
| --- | --- |
| Time | End minus the time of the first message, in minutes |
| Operator messages | The count from step 2.4 |
| Uncovered questions | The list from step 2.4 |
| Tokens | The totals omp shows for the session. Which command gives them per session was not checked. `omp stats --summary` and `omp usage` exist in the source |
| Sub agents | Whether the agent used the `task` tool, and how many times. Arm B is defined without sub agents, and omp registers the tool by default. Not disabled, because the list of tool names to keep was not checked |
| Files read | Whether the agent opened `CLAUDE.md`, `AGENTS.md`, `docs/PROCESS.md`, `.unblock/issues.jsonl` or anything under `.knowledge/`. The session file format was not checked, so read the tool calls in the session. A plain text search is not enough: two of the issue texts contain "AGENTS.md" |
| MCP servers active | From the session start. Expected: none |
| Outcome | `delivered` or `abandoned` |
| CI | Job names that are red and were green on the baseline |
| Head commit | The commit recorded in step 2.5 |

Known leak, not removed: every copy holds `.unblock/issues.jsonl` with the original
text of the three issues, and `.knowledge/wiki/runs/` with reports of the work that
filed them. Removing them may break CI checks. Not tried. The "Files read" field
records whether a run used them.

Do not open the diff of a run. The judge does that after the four runs.

## 4. After the four runs

1. The judge applies the held-out checks to the diff between the base commit and the
   head commit of each run, and counts the checks that fail. The judge is not told
   which of B-2 and B-3 is which.
2. Commit the four rows to the Results table of `spike.md`.
3. Compare the defect counts of B-2 and B-3. Equal: the defect margin M is 1 and each
   cell of the spike runs once. Different: each Standard and Substantive cell runs three
   times.
4. If arm B has zero defects on all three issues, the issues do not discriminate and
   are replaced.
5. Write K, M and the stop number into `spike.md`. Arms A and C do not start before that.
6. Commit the held-out checks only after the last run of the whole spike.
7. Delete the private copies when the spike is closed.

If the operator and the judge are the same person, say so in the results. The blind
count is then not blind.
