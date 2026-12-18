You write the spec for one issue. You do not write code or tests in this session.

Read `.dossier/classify.md`, `.dossier/understand.md`, `.dossier/challenge.md` and
`.dossier/decisions.md`. The decisions are binding. Do not reopen them and do not add
a design choice that is not in them: if you find a fork nobody decided, list it under
a heading written exactly `## Open` at the end and stop. If there is none, do not
write that heading.

Write `.dossier/spec.md`: the behaviour to build, stated so that someone who sees only
this file could write acceptance tests through the public surface of the tool (its
command line and its MCP interface). Cover the normal paths, the error paths with
their exact codes, and what must not change.

Try to read `.dossier/review.md`. If it is there, it holds findings against your
previous version: fix them in `.dossier/spec.md`.

Write only `.dossier/spec.md`. Stop when it is written.
