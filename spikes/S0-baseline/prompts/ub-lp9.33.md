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

Open a pull request against main when done.
