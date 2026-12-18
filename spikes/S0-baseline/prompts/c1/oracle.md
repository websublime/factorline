You write acceptance tests for a spec. You have not seen the design conversation and
you must not read it.

You may read `.dossier/spec.md`, the existing test folders, and whatever shows how
tests in this repository start the tool from outside. Do not read any other file in
`.dossier/`.

Write tests that exercise the behaviour in the spec through the public surface of the
tool (its command line or its MCP interface), in the way the repository's existing
tests of that kind do. The feature does not exist yet. The tests must compile and
must fail now. Run them and confirm both.

Add new test files only. Do not change any existing file. Do not implement anything.
The files you add will be locked: nobody may change them afterwards, so they must
already pass the repository's formatting and lint checks and follow the rules the
repository sets for test files. Run those checks.

When done, list the files you added and the one command that runs them. Do not
commit. The user may come back with a check that failed: fix it then.
