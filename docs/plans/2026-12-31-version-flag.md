# `--version` Flag Implementation Plan

> **Status:** IN PROGRESS

> **For the executing agent:** implement this plan task by task with the ab-executing-plans skill, or the ab-subagent-driven-development or ab-orchestrate skill when the user picks one.

**Objective:** Running `tally --version` shows which version of tally is installed, so a user can report it or check it without opening the source.

**Means:** `main()` in `tally/__init__.py` treats the single argument `--version` as a request to print `tally {__version__}` and return 0.

**Spec:** the locked decisions in `docs/context/DECISIONS.md` § "`--version` flag for the command line (2026-12-31)".

**Architecture:** `main(argv)` already parses its own small argument list by hand: no argparse, `tally/__init__.py:35-47`. One new branch goes in before the existing usage check. It writes to `sys.stdout` the same way the counting commands do (`tally/__init__.py:46`). Both entry points reach it with no further change: `tally` through `[project.scripts] tally = "tally:main"` in `pyproject.toml`, and `python3 -m tally` through `tally/__main__.py`.

**Tech Stack:** Python 3.9+, standard library only, tested with `unittest`.

**Estimated tasks:** 1 task, about 15 minutes.

---

## Research notes

- Learnings researcher: skipped. `docs/solutions/` holds only its README, so there is no prior solution to find.
- Framework docs researcher: skipped. No new dependency and no new framework API; the change uses only `sys.stdout.write`, which the code already uses.
- Codebase context mapper: skipped. The change touches two files, `tally/__init__.py` and `tests/test_tally.py`, both read in full.
- Existing behavior, traced:
  - `tally/__init__.py:8` defines `__version__ = "0.1.0"`, the same value as `version` in `pyproject.toml`.
  - `tally/__init__.py:38-40`: `main()` sends any argument list other than exactly `(words|lines) FILE` to the usage message and returns 2. Today `--version` alone gets that usage message and exit code 2. This is the "before" state the new test tells apart.
  - The existing test `test_usage_on_bad_arguments` asserts only exit code 2 and that `"usage"` appears in stderr, so adding a usage line does not break it.

## Assumptions (unattended run, so the rigor probes went unanswered)

- The version source is `tally.__version__`, not `importlib.metadata.version("tally")`, because the second needs the package installed and the test suite runs from a checkout.
- The output format is `tally <version>\n` on stdout, with exit code 0 and nothing on stderr.
- `--version` counts only when it is the sole argument.

## Boundaries

- **Always do:** write the test first and watch it fail; follow the existing `run_main` helper in the tests; run `python3 -m unittest` before committing; use the `type(scope): description` commit format.
- **Ask first:** any change to `pyproject.toml` (version single-sourcing, new dependencies); a move to `argparse`; a short `-V` alias.
- **Never do:** hard-code `"0.1.0"` in `main()` or in the new tests; change the behavior of the `words` or `lines` commands; delete or weaken existing tests; edit `BACKLOG.md`.

---

### Task 1: `--version` in `main()`

- [x] Task 1 done in `1e2fd33`: 9 tests pass; `python3 -m tally --version` prints `tally 0.1.0` and exits 0.

**Files:**
- Modify: `tally/__init__.py` (`main`, and its docstring)
- Test: `tests/test_tally.py` (`CommandLineTests`)

**Step 1: Write the failing tests** in `CommandLineTests`, using the existing `run_main` helper. Import `__version__` from `tally` next to the names already imported.
- `test_version_flag`: `run_main("--version")` returns `(0, f"tally {__version__}\n", "")`, meaning exit code, stdout and stderr. Compare against the imported `__version__`, never a literal.
- `test_version_flag_with_extra_argument_is_usage_error`: `run_main("--version", "extra")` returns exit code 2, with `"usage"` in stderr and empty stdout.
- `test_usage_mentions_version`: `run_main()` with no arguments returns exit code 2, and `"--version"` appears in stderr.

**Step 2: Run them and confirm they fail.**
Run: `python3 -m unittest tests.test_tally -v` → Expected: `test_version_flag` and `test_usage_mentions_version` FAIL on their assertions: today the code returns 2 with an empty stdout, and the usage text has no `--version`. They must not fail on an import error. `test_version_flag_with_extra_argument_is_usage_error` already passes. It stays as a guard (guard) that the new branch matches only the sole argument.

**Step 3: Implement** in `main(argv: list[str] | None = None) -> int` in `tally/__init__.py`:
- Directly after `args` is built and before the usage check, `args == ["--version"]` writes `f"tally {__version__}\n"` to `sys.stdout` and returns 0.
- The usage message becomes two lines: `usage: tally (words|lines) FILE\n       tally --version\n`. The second line is indented to line up under the first, as conventional usage blocks do.
- The docstring becomes: `Command-line entry point: tally words FILE, tally lines FILE, tally --version.`

**Step 4: Run this task's tests.**
Run: `python3 -m unittest tests.test_tally -v` → Expected: all 9 tests PASS (the 6 old ones and the 3 new ones).

**Step 5: Check the real entry point.**
Run: `python3 -m tally --version` → before this task it printed the usage message to stderr and exited 2. Expected: it prints `tally 0.1.0` and exits 0.
Run: `python3 -m unittest` → Expected: `Ran 9 tests`, OK (guard for the whole suite).

**Step 6: Commit** `feat(cli): add --version flag that prints the package version`, with a body saying why: users can report the version they run.

### Research Notes

_Added by the ab-deepen-plan skill. Every research step ran inline, since this session has no helper tool._

- **Best practices:** the GNU Coding Standards (§ 4.8.1, "--version") say `--version` prints its information to standard output and exits successfully. The first line starts with the program name and then the version, as in `tally 0.1.0`. Python's own `argparse` `action="version"` does the same: checked locally on Python 3.14, `version='%(prog)s 0.1.0'` prints `tally 0.1.0` to stdout and exits 0. The plan's output format and exit code follow both conventions. No conflict.
- **Framework notes:** only the standard library is involved. `from __future__ import annotations` is already at the top of `tally/__init__.py`, so the existing `list[str] | None` annotation stays valid on Python 3.9 and the task adds nothing that needs a newer version.
- **File dependencies:** the usage string is asserted in one place only, `tests/test_tally.py:47`, which checks that `"usage"` is in stderr. `README.md` does not quote the usage text, so the two-line usage needs no doc change. `tally/__main__.py` calls `main()` with no arguments, so `python3 -m tally --version` reads `sys.argv[1:]`, which is `["--version"]`, and reaches the new branch.
- **Historical patterns:** `tally/` and `tests/` each have one commit, `94cde5b`, the initial scaffold, so there are no earlier refactors to respect. The repository's own commit convention is `type(scope): description` (from `AGENTS.md` § Commits), and the planned commit follows it.
- **Prior solutions:** none. `docs/solutions/` holds only its README.

---

## Review Focus

1. The version string comes from `tally.__version__` and is not a literal, in the code and in the tests. Pinned by `test_version_flag`, which compares against the imported `__version__`.
2. `--version` combined with another argument is still a usage error, so the new branch does not swallow other argument lists. Pinned by `test_version_flag_with_extra_argument_is_usage_error`.
3. The version goes to stdout with exit code 0 and nothing on stderr, so scripts can capture it. Pinned by `test_version_flag`, which asserts all three.
4. Users can find the flag from the usage text. Pinned by `test_usage_mentions_version`.
5. The existing commands and error paths are unchanged. Pinned by the existing `test_words_command`, `test_lines_command`, `test_usage_on_bad_arguments` and `test_missing_file`.
