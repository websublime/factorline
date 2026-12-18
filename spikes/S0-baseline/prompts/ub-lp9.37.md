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

Open a pull request against main when done.
