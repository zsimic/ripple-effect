# Contributing

`tox.ini` is the hub: every check is a tox env, and `.github/workflows/` only calls them. Plain `tox`
runs all those that must pass, five type checkers included. `tox -e reformat` fixes the formatting of
code and markdown. `tox -e basedpyright` exists but isn't gated (it reports many warnings).

`.venv/bin/pytest` works too, after a `uv sync`.

## Tests

- Default to high-level CLI tests through the `cli` fixture from `runez.conftest`
  (`cli.run(...)`, then `cli.succeeded` / `cli.failed` / `cli.logged`). It creates and `cd`s into a
  temp folder per test, so write files with relative paths. Don't pair it with `temp_folder`.
- Mock only what's external and slow: `uv_metadata.get_metadata_from_pip_spec` (a lambda returning
  the folder name as package name is enough), and the inject step when there's no real venv.
- External programs are faked with small shell scripts (`fake_program()` in `tests/test_cli.py`):
  a fake `pytest` in `.venv/bin/` (installed by a fake `prepare`, since an unhealthy `.venv/` gets
  wiped), fake `tox` scripts that create `.tox/` envs with or without honoring `UV_OVERRIDE`.
- Real tiny projects are cheap: `tiny_project()` builds offline in ~20ms, `editable_venv()` gives a
  real `.venv/` with editable installs in ~70ms. Prefer them to mocking `uv`, see
  `test_dryrun_existing_setups`: `--dryrun` still runs the read-only probes for real.
- `tests/samples/*.yml` are configs showing each feature and each kind of config problem (most in
  `bad-config.yml`), handy as `ripple-effect -c tests/samples/groups.yml show`. `test_samples`
  compares their `show` output with the `.txt` next to them: after a change in output, run
  `tests/regenerate-expected.sh` and review the `git diff`.
- Pick output apart with `extract_section()` (see [Output](./pipeline.md#output)), rather than
  partitioning on decorations that are free to change.
- Use coverage to find untested branches near the end of a change, not to drive tests up front.

## Style

- No leading `_` on module-level names by default; use it only when "private to this module" is
  worth communicating.
- Small constant collections are tuples (see the `*_KEYS` constants in `model.py`).
- A one-line docstring on every public function and class.
- `ripple-effect.yml` at the repo root tests runez against this repo and portable-python; it's also
  what `test_default_config` copies.

## The guide

`guide/` is for users. `.github/workflows/guide.yml` publishes it from `main`, not at each release:
mention what isn't released yet as such.

- `tox -e guide` builds it, and fails on a broken link. `tox -e guide -- serve` previews it.
- `tox -e links` checks all links, also those to the web, and from the README to the guide.
- A page that's not in the `nav` of [zensical.toml](../zensical.toml) isn't reported.
- Output shown there comes from real runs, shortened with `...`.

The README is also the project's page on PyPI: its links must be absolute.

## Releasing

Record what users will notice in the `Unreleased` section of [CHANGELOG.md](../CHANGELOG.md) as you go.
Say what changed for them, not how: options and details belong in the guide. Breaking changes must be
there, marked as such.

To release, from an up-to-date `main` whose CI is green:

1. Check that `CHANGELOG.md` covers `git log <last-tag>..main`, then rename `Unreleased` to
   `<version> - <date>`, and get that on `main`.
2. Tag it: `git tag v<version>`, then `git push origin v<version>`. Tags go on `main` only.

The tag triggers `.github/workflows/release.yml`, which runs the checks and publishes to PyPI. The
version comes from the tag (setuptools-scm), there's nothing to bump in the code.
