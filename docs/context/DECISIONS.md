# Locked Decisions

_Decisions the user has settled. Planners and plan checkers read this file and follow what it locks; a plan that needs to break a decision raises the conflict instead of working around it. The ab-discuss skill appends one section per topic, with the decisions and why, the non-goals and the open questions. You can add a section by hand in the same shape. Change a decision here only when the user changes it._

## `--version` flag for the command line (2026-12-31)

Settled by the ab-ship-pipeline run for "Add a --version flag to the command-line entry point that prints the version from the package, with a test." This was an unattended run, so where the request left a point open, the run took the most conservative reading. Each point is marked as given or assumed.

**Decisions**

- `tally --version` prints the package version to standard output and exits with code 0. (given)
- The version comes from `tally.__version__`, the package's own attribute. It does not come from `importlib.metadata`, because that fails when the package is run from a checkout without being installed (`python3 -m tally`, `python3 -m unittest`). (assumed)
- The output is one line in the form `tally <version>`, for example `tally 0.1.0`, the `prog version` form most command-line tools use. (assumed)
- `--version` is recognized only when it is the sole argument. Any other argument list keeps today's behavior. (assumed)
- The usage message also lists `tally --version`, so users can find the flag. (assumed)
- The tests stay in `tests/test_tally.py`, use `unittest` and call `main()`, as the existing command-line tests do. (assumed)

**Non-goals**

- No short `-V` alias, and no move to `argparse`.
- No change to `pyproject.toml`: its `version` and `tally.__version__` stay as two separate literals. Making one the single source is a separate follow-up.
