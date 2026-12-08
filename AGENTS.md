# Instructions for AI agents

## Commands

Use the scripts in `package.json`. The repository is a fork of `jethrokuan/sharedb-ace` that Source Academy publishes as `@sourceacademy/sharedb-ace`. It uses Yarn 1 and Node 24 (`.node-version`).

* Build: `yarn build` (tsup, into `dist/`; passes).
* Test: `yarn test` does nothing (it only echoes). The tests in `test/` (`headless.js`, `sharedb_ace_binding_test.js`) are not wired to any script, so a change is checked by building and by trying it in the frontend.
* API documentation: `yarn docs` (jsdoc over `source/*.js`; the sources are TypeScript now, so check the output before you commit it).
* The sources are in `source/`; `examples/` shows the usage.

## Comments

* Write no comment by default. Add one only to say why: a constraint, a non-obvious decision, a workaround, an invariant, or a trap.
* Never say what the code already says. Never tell history: no issue or pull request numbers (a TODO is the exception, below), review findings, "used to" or "previously". That belongs in the commit message and the pull request.
* No commented-out code. Delete it; git remembers.
* A TODO links an issue: `TODO(#123): ...`. This is the one place for an issue number in a comment, because the link is what keeps the TODO from rotting.
* When you change or delete code, fix or delete the comments about it.
* Leave alone when cleaning up comments: `c-viz/` and `ctowasm/external/wabt/` (submodules, owned by other repositories)
* Documentation comments on exported API only, one to three lines unless they state a contract.
* Generated, never hand-edited: `dist/` (build output, not committed). `docs/` is committed jsdoc output: regenerate it, do not edit it
* Leave alone when cleaning up comments: `examples/` and `docs/`
* To clean up existing comments, follow the guide <https://docs.sourceacademy.org/developer/comment-cleanup> (source: `app/developer/comment-cleanup.md` in the `docs` repository).
