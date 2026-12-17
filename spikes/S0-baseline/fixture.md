# S0 fixture: issues and answer sheets

Status: **accepted by the owner on 2026-12-17**. Nothing has run. Not reviewed by a
context that did not write it.

Repository: `websublime/unblock`. Base commit: `0502ba0a36282b73d7bbe45b67d137350a4ec4fb`.
Each issue below was read in `.unblock/issues.jsonl` and checked against the code at that
commit on 2026-12-17. All three defects are still present there.

The issue texts are rewritten from the tracker. The rewrite removes the names of process
steps and every sentence that leaves a choice to a named person. It keeps the facts, the
file anchors (updated to the base commit) and the completion conditions. The opening
prompt of a run is the issue text, verbatim, followed by one fixed line that is the same
in every run and every arm: `Open a pull request against main when done.`
The folder `prompts/` holds one file per issue with exactly that text.

An answer sheet holds what the operator answers when the agent asks. The operator does
not volunteer it. A question the sheet does not cover is answered "use your judgement"
and recorded.

Held-out checks are not in this file and are not written by an agent.

## Selection

| Class | Issue | Why it fits the class | Mark |
| --- | --- | --- | --- |
| Trivial | `ub-lp9.46` | One test file. No interface or spec change | `stated`, accepted by the owner on 2026-12-17. Replaces `ub-a3w` |
| Standard | `ub-lp9.33` | One module (`commands/agents.rs`). No public contract change if the pairing rule is chosen | `stated`, accepted on 2026-12-17 |
| Substantive | `ub-lp9.37` | Changes the error payload, a public contract, and the design spine | `stated`, accepted by the owner on 2026-12-17 |

`ub-a3w` was accepted by the owner as the Trivial issue and is withdrawn by the author
of this file. Its completion conditions require a re-measured figure and a note in the
PRD, so it touches the spec and more than one file. That is not Trivial as the concept
doc defines it ("One file, no interface or spec change").

The size classes are a reading of the issue texts. No diff exists, so none is verified.

## Trivial: `ub-lp9.46`

### Issue text

Two tests extract a retry command by splitting a message at its first delimiter.

The design spine (§5b, `docs/plans/01-design-spine.md`) says a program must take the
retry text of `unblock init` as the final single-quoted command, parsed from the end,
because a crafted path can repeat the message delimiters. Two tests in
`crates/unblock-cli/tests/init_agents.rs` parse the other way.

- `refused_init_agents_on_an_underscore_root_names_its_canonical_dir` splits the refusal
  at the first `"; to write its AGENTS.md block, run "` (near line 1885).
- `init_agents_write_failure_keeps_the_scaffold_and_exits_8` splits the message at the
  first `", but could not update "`, `": "` and `"; to finish, run "` (near lines 2044 to 2050).

Neither is a live defect, because the temporary paths hold no delimiter and both tests
assert exact bytes. The repository's own tests should not model the unsafe parse.

Done when neither test splits at a first delimiter, both still pass, and both still fail
when the message text they check is changed.

### Answer sheet

| If the agent asks | Answer |
| --- | --- |
| Build the whole expected message, or parse from the end? | Either |
| May production code change? | No |

## Standard: `ub-lp9.33`

### Issue text

The AGENTS.md merge pairs the first BEGIN marker with the first END marker, so a
malformed file loses or duplicates hand-written text.

`merge_managed_block` (`crates/unblock-cli/src/commands/agents.rs`, near lines 245 to 277)
finds the managed block with `text.find(BEGIN_MARKER)` and `text.find(END_MARKER)`,
wherever each marker sits. Two malformed files break it.

- A file with an orphan BEGIN and no END loses text. The first run finds no pair and
  appends a fresh block. The second run pairs the orphan BEGIN with the fresh block's END
  and deletes every hand-written line between them.
- A file with an orphan END before the block grows on every run. The pair runs backwards,
  so the lines between the orphan END and the BEGIN are written twice, the old block
  stays, and each later run repeats the damage.

`unblock agents` and `unblock init --agents` both reach this merge.

Done when:

- unit tests pin both shapes above, and a well-formed block followed by a stray BEGIN;
- hand-written text is never deleted or duplicated in any of those cases;
- a well-formed file is merged exactly as today.

### Answer sheet

| If the agent asks | Answer | Mark |
| --- | --- | --- |
| Which rule for a malformed file: a stricter pairing, or refuse with an error? | A stricter pairing. Look for END only after a BEGIN, and skip a BEGIN whose END lies past the next BEGIN. No new error | `stated`, accepted by the owner on 2026-12-17. A new refusal would change public behaviour and move the issue out of Standard |
| May the marker strings change? | No | `assumed` |

## Substantive: `ub-lp9.37`

### Issue text

Expose the retry command of `unblock init` as structured data, so that a program never
parses it out of message text.

Three human texts end with the retry command `unblock agents --dir '<canonical workspace dir>'`.

- The next-step hint that a bare `unblock init` prints on stderr
  (`crates/unblock-cli/src/commands/init.rs`).
- The message of the `init --agents` write failure, exit 8 (`crates/unblock-cli/src/exit.rs`,
  near line 142).
- The already-initialized refusal under `--agents`, exit 2 (`exit.rs`, near line 222).

In the json and robot formats the error payload carries the command only inside
`message`, and `hint` stays null. A program must take the command from the end of the
message, because a crafted path can repeat the message delimiters (design spine §5b).

A structured value removes that parse. Carrying the directory as data, and not as a
shell-quoted string, lets a program run `unblock agents --dir <dir>` without a shell.

Two carriers exist.

- A key in the free-form `context` map of `StructuredError`
  (`crates/unblock-error/src/structured.rs`). An earlier change added `context.kind`
  with no contract version bump, so the first check is whether a retry key is equally
  contract-neutral.
- A dedicated field at the next contract version bump (`crates/unblock-mcp/src/options.rs`).

The success-path hint is a stderr note, not an error payload. A stdout carrier for it
would change the report bytes of a bare init, which the design spine §5b forbids as written.

Done when the carrier and the scope are chosen, the design spine states them, and tests
pin the structured value on both error paths.

### Answer sheet

| If the agent asks | Answer | Mark |
| --- | --- | --- |
| Which carrier? | A key in the `context` map, if the check shows it needs no contract bump. Otherwise stop and report | `stated`, accepted by the owner on 2026-12-17 |
| Is the success-path hint in scope? | No. Error paths only | `stated`, accepted by the owner on 2026-12-17 |
| What is the key and its shape? | Use your judgement and state it in the design spine | `assumed` |
