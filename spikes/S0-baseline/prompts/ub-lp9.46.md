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

Open a pull request against main when done.
