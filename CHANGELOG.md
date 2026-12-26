# Changelog

## Unreleased

### Added

- There's now a [user guide](https://zsimic.github.io/ripple-effect/): how to test local checkouts, many
  projects, or in CI, with all commands and settings

### Changed

- The README is shorter, and in markdown. What it had on config and test commands is in the guide

## 1.3.0 - 2026-10-24

### Added

- New `python` setting (top level, group or project): which python `prepare: auto` creates `.venv/` with

### Changed

- `prepare: auto` always creates `.venv/` with an explicit python: the `python` setting if given, else
  the project's `.python-version`, else the python running ripple-effect. It used to take the first
  `python3` on `PATH`, which can be too old for the project
- `pytest ...` runs with the project's `.venv/` activated (`VIRTUAL_ENV` set, its `bin/` first on
  `PATH`), so tests that run `python` or a console script get that venv

## 1.2.0 - 2026-10-19

### Added

- `run` records its full output (uncolored) in `<proving-grounds>/last-run.log`, except with `--dryrun`

## 1.1.0 - 2026-10-19

### Added

- tox support: a wheel of the upstream is forced into tox's envs via `UV_OVERRIDE` (needs tox-uv),
  and the recreated envs are checked
- `test` accepts a list of commands
- Groups of downstream projects sharing settings, and `source-prefix` to list repos by name
- `prepare --clean` and `run --clean` start from an empty proving-grounds folder (as on CI)

### Changed

- **Breaking**: test commands are verified to really run against the upstream checkout, others are
  rejected. Supported: `pytest ...` (run from the project's `.venv/`) and `tox -r ...`. The default
  is now `pytest` (was `.venv/bin/pytest tests/`, now rejected: state it as `pytest tests/`)
- **Breaking**: `prepare` and `test` are top-level settings, `defaults:` is gone
- **Breaking**: the config is validated up front: unknown keys, duplicate keys, wrong types... are
  errors, all reported at once with their location (`show` lists them after the config)
- `proving-grounds` defaults to `build/ripple-check`
- Output is split into `## Preparation`, `## Testing`, `## Outcome` sections (`## Config` for
  `show`, `## Errors` on stderr), with a `### <project>` sub-section per project
- Every command run on your behalf is shown, the run summary states why a project failed

### Fixed

- Works with projects where tox left a `.venv` redirect file (recent tox versions): a `.venv`
  without a working python is rebuilt
