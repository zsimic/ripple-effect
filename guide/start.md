# Get started

You need git and [uv](https://docs.astral.sh/uv/), on Linux or macOS. ripple-effect runs on Python 3.10
or later.

## Try it without installing

In an empty folder, create a `ripple-effect.yml` with a library, and a project that depends on it:

```yaml
upstream: https://github.com/codrsquad/runez.git@main
downstream-projects:
  - https://github.com/zsimic/ripple-effect.git
```

Then run it:

```console
$ uvx ripple-effect run
## Preparation
full output recorded in: ~/try-it/build/ripple-check/last-run.log
upstream: runez @ ~/try-it/build/ripple-check/runez
Running: git clone https://github.com/codrsquad/runez.git --branch main ~/try-it/build/ripple-check/runez

### ripple-effect
folder: ~/try-it/build/ripple-check/ripple-effect
Running: git clone https://github.com/zsimic/ripple-effect.git ~/try-it/build/ripple-check/ripple-effect
Running: uv sync --python ...
injecting runez (editable)
Running: uv pip install -e ~/try-it/build/ripple-check/runez

## Testing

### ripple-effect
Running: ~/try-it/build/ripple-check/ripple-effect/.venv/bin/pytest
...
============================== 17 passed in 3.49s ==============================

## Outcome
ripple-effect: PASSED (4.0s)
```

- The *upstream* is the library to test, the *downstream projects* are those that depend on it.
- Repos are cloned in `build/ripple-check/`. That folder is called the *proving grounds*.
- Each project gets a `.venv/`, in which `runez` is replaced by the checkout of the upstream.
- The project's own tests then run from there.

Delete the folder once done, nothing was changed elsewhere.

## Install it

```sh
uv tool install ripple-effect
```

`pip install ripple-effect` works too. The rest of this guide shows commands as `ripple-effect ...`.
With `uvx`, there's nothing to install: run `uvx ripple-effect ...` instead.

## Set it up for your library

Create a `ripple-effect.yml` at the top of your library's repo:

```yaml
upstream: .
downstream-projects:
  - https://github.com/example/project-b.git
  - https://github.com/example/project-c.git@main
```

Here, the upstream is the current folder: your library as it is now, with the changes that aren't
committed yet. Add `build/` to your `.gitignore`, if it's not there.

Check the file first. This runs nothing:

```sh
ripple-effect show
```

Then get the projects ready, and test them:

```sh
ripple-effect prepare  # Clone the repos, create each .venv/, install your library in them
ripple-effect run      # The same, then run the tests
```

`run` does it all, `prepare` is there to look at the result before testing. The next run updates the
clones and uses each `.venv/` again, so it's faster. Add `--clean` to start over.

By default, ripple-effect runs `pytest` in each project. For anything else, see
[test commands](test-commands.md).

## When the config is wrong

Everything that's wrong is listed at once, before anything runs:

```console
$ ripple-effect run
## Errors
Invalid config ripple-effect.yml:
- top level: unknown key 'proving-ground', expected one of: upstream, proving-grounds, ...
- downstream-projects[0]: 'hello-cli' is neither a URL nor a local path, and no 'source-prefix' is in effect
```

`downstream-projects[0]` is the first project of the list.

Next, use [checkouts that you have locally](local.md), or [run it in CI](ci.md).
