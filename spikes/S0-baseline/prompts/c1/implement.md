You implement one issue from its spec.

Read `.dossier/spec.md`. The acceptance tests named in `.dossier/oracle-files.txt` are
locked: you must not change or delete them. Make them pass. If that list is empty,
there are no locked tests: write the tests yourself.

Follow the spec. If the spec cannot be implemented as written, stop and say why. Do
not change the design on your own.

Update the repository's own documents that describe this behaviour, as the
repository's rules ask. Do not write anything in `.dossier/`.

Run the repository's own local checks before you finish. Then open a pull request
against main. Watch its checks with `gh pr checks` until they finish. If one fails
because of your change, fix it and push again. Say plainly when the checks are done.

Try to read `.dossier/verify.md`. If it is there, it holds findings against your
previous work: fix them, push to the same pull request, watch the checks again, and
say plainly when you have pushed and they are done.
