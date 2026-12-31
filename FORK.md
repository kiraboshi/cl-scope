# Fork notes (`cl-scope`)

This is the local/GitHub fork (`kiraboshi/cl-scope`) of [`nohzafk/cl-scope`](https://github.com/nohzafk/cl-scope), MIT license unchanged. It is the required sibling dependency of the companion `cl-cordis` fork (`kiraboshi/cl-cordis`, local `/home/kirakira/code/cl-cordis`); see `cl-cordis/FORK.md` for the full fork layout, test runner (`scripts/check-fork.sh`), and sync workflow.

## Branches

- `main`: clean upstream mirror, pinned to `14e9cd899bbe13de988ec4fd9c1bb2c2abc59d60` (2026-12-17, upstream `.asd` `0.1.0`). Never commit directly on it.
- `fix/sbcl-condition-wait-timeout`: clean upstream-PR candidate (`dfcbda7`) with no fork-only version changes.
- `fork/main`: integration branch carrying `fix/sbcl-condition-wait-timeout` plus this file. Must be used with `cl-cordis` `fork/main` (`82055cd`+).

## Fix on `fork/main`

Re-acquire the mutex with `sb-thread:grab-mutex` when any timed `sb-thread:condition-wait` returns `NIL` (3 sites: `wait-on` and two `join` waits). On SBCL 2.6.9, timed-out `condition-wait` returns `NIL` without re-acquiring the mutex; unpatched code calls `wait-on` predicates and exits `with-mutex` with the mutex unheld.

- Regression test `S26` fails on unpatched `main` (`held = (NIL T)`) and passes with the fix.
- Verified on SBCL 2.6.9 with `./check.sh` (default limits): **45 passed, 0 failed**, no leaked threads, exit 0.
- Mutation testing on SBCL 2.6.9 with `./mutants.sh` (default `LIMIT=60`): **`every mutant caught`** (21/21).

## Running tests on this fork

`./check.sh` uses ASDF and writes FASLs to `XDG_CACHE_HOME`. In DSH sandboxed shells (`~/.cache` read-only, ambient `XDG_CACHE_HOME=/home/kirakira/.cache`), run with a writable cache, e.g.:

```sh
XDG_CACHE_HOME=/home/kirakira/code/.cache/lisp-fasl \
SBCL=/nix/store/7agrxqk1w53m5z63jfqclvkilbj7xnaw-sbcl-2.6.9/bin/sbcl \
./check.sh
```

Or run the unified script from the sibling `cl-cordis` checkout: `/home/kirakira/code/cl-cordis/scripts/check-fork.sh`.

Note: `mutants.sh` loads `scope.lisp` directly (no FASLs) and copies `scope.lisp` and `test.lisp` on each run; do not edit those two files while it runs. `check.sh` may write to `~/.cache` when run standalone — pass `XDG_CACHE_HOME` as above.
