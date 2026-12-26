# AGENTS.md

ripple-effect tests an upstream Python library against the downstream projects that depend on it.
How it works is in [`docs/`](./docs/index.md): read it rather than re-deriving it from the code.

## What to read

- Before running checks, writing tests or releasing: [`docs/contributing.md`](./docs/contributing.md).
- Before changing config keys, or how they're validated: [`docs/config.md`](./docs/config.md).
- Before changing what `prepare` and `run` do or print: [`docs/pipeline.md`](./docs/pipeline.md).
- Before changing a `RunWith` class: [`docs/test-commands.md`](./docs/test-commands.md), and
  [`docs/tox.md`](./docs/tox.md) for `RunWithTox`.
- To know how it's used: [`guide/`](./guide/index.md), published at
  <https://zsimic.github.io/ripple-effect/>.

## Working notes

- Lean on runez (`runez.run()`, file helpers, `runez.joined()`, `runez.pyenv.PypiStd`...) before
  hand-rolling: it's dryrun-aware, so every operation honors `--dryrun` without extra code.
- When users will notice a change, update the guide, and the top section of `CHANGELOG.md`.
- Early, complete errors are a feature: users are mostly Claude and CI, so a bogus config should be
  reported in full before anything runs.
