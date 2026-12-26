# Local checkouts

A project can be a local folder, next to others that get cloned:

```yaml
upstream: ~/dev/greeter

downstream-projects:
  - ~/dev/hello-cli
  - https://github.com/example/project-b.git@main
```

`hello-cli` is tested as it is in that folder, with your changes that aren't committed. That's handy to
work on both sides at once: change the library, run, adapt the project, run again.

## What changes in your folders

Repos given by URL are cloned in the proving grounds, and nothing outside of it is touched.
**Local folders are used in place:**

- With `pytest`, your library gets installed in the project's `.venv/`, in place of the published
  version. It's an editable install: later changes to the library show up there too.
- If that `.venv/` is missing, or its Python doesn't work, it's replaced by a new one.
- With `tox`, the environments in `.tox/` are created again, with your library in them.
- Installing or building your library can leave files in its own folder, such as `build/` or
  `*.egg-info`. They're normally ignored by git.

ripple-effect runs no git command in local folders: your branches and commits stay as they are.

## See what would run

```console
$ ripple-effect --dryrun run
...
### hello-cli
Would run: ~/dev/hello-cli/.venv/bin/pytest
...
```

`--dryrun` goes before the command. Nothing is created or tested then: the `PASSED` of its summary only
means that it got to the end.

## Get back to normal

Once done, have the project use the published version of your library again:

```sh
cd ~/dev/hello-cli
uv sync  # Or `tox -r`, if that's what it uses
```

## Another way to create `.venv/`

ripple-effect uses `requirements.txt` if there's one, and `uv sync` otherwise. State another command
with `prepare`, for example when the tests need some extras:

```yaml
downstream-projects:
  - source-ref: https://github.com/example/project-d.git@main
    prepare: uv sync --all-extras
    test: pytest tests/ -x
```

It only runs when there's no working `.venv/` yet. The exact rules are in the
[reference](reference.md#how-venv-is-created).
