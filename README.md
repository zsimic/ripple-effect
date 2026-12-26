# ripple-effect

[![Version on PyPI](https://img.shields.io/pypi/v/ripple-effect.svg)](https://pypi.org/project/ripple-effect/)
[![Tested with GitHub Actions](https://github.com/zsimic/ripple-effect/actions/workflows/tests.yml/badge.svg)](https://github.com/zsimic/ripple-effect/actions)
[![Python versions tested](https://img.shields.io/pypi/pyversions/ripple-effect.svg)](https://pypi.org/project/ripple-effect/)

**Know your blast radius before you push.** ripple-effect runs the tests of the projects that depend on
your Python library, against the version of it that you're working on.

## Try it

You need git and [uv](https://docs.astral.sh/uv/), on Linux or macOS. In an empty folder, create a
`ripple-effect.yml`:

```yaml
upstream: https://github.com/codrsquad/runez.git@main # The library
downstream-projects: # Projects that depend on it
  - https://github.com/zsimic/ripple-effect.git
```

Then run it. This clones both repos in `build/ripple-check/`, and touches nothing else:

```console
$ uvx ripple-effect run
...
## Testing

### ripple-effect
Running: ~/try-it/build/ripple-check/ripple-effect/.venv/bin/pytest
...
============================== 17 passed in 3.49s ==============================

## Outcome
ripple-effect: PASSED (4.0s)
```

The tests of `ripple-effect` pass with what's on the `main` branch of `runez`, released or not.

## Test your own library

At the top of your library's repo, list the projects that depend on it:

```yaml
upstream: . # This repo, as it is now
downstream-projects:
  - https://github.com/example/project-b.git
  - ~/dev/project-c # A local folder works too, it's used in place
```

`uvx ripple-effect show` checks that file and shows what would be tested, `uvx ripple-effect run` tests
it. Local folders get your library installed in their `.venv/`: see
[what changes there](https://zsimic.github.io/ripple-effect/local/) first.

A pass means something: ripple-effect checks that each project really used your library, and not the
version published on PyPI.

## More to try

| To… | Read |
| --- | --- |
| Set it up for your library | [Get started](https://zsimic.github.io/ripple-effect/start/) |
| Try a change on projects you have locally | [Local checkouts](https://zsimic.github.io/ripple-effect/local/) |
| List dozens of projects, with shared settings | [Many projects](https://zsimic.github.io/ripple-effect/many/) |
| Run `tox`, or several commands | [Test commands](https://zsimic.github.io/ripple-effect/test-commands/) |
| Run it on each pull request | [Run it in CI](https://zsimic.github.io/ripple-effect/ci/) |
| Look up a command or a setting | [Reference](https://zsimic.github.io/ripple-effect/reference/) |

[Changelog](https://github.com/zsimic/ripple-effect/blob/main/CHANGELOG.md) ·
[Contributing](https://github.com/zsimic/ripple-effect/blob/main/docs/contributing.md)
