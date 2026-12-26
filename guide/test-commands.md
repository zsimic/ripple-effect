# Test commands

ripple-effect runs `pytest` in each project, unless `test` says otherwise. It can be one command, or a
list:

```yaml
upstream: .
test: pytest tests/ -x # For all projects

downstream-projects:
  - https://github.com/example/project-b.git
  - source-ref: https://github.com/example/project-c.git
    test: # For this one
      - pytest
      - tox -re typecheck
```

All commands of a list run, even after one fails. The project passes when they all do.

Only `pytest` and `tox` are supported: ripple-effect has to know how to check that your library is what
got tested. Other commands, such as `hatch run test`, are reported as a problem in the config.

## pytest

State it as `pytest`, with any arguments. It runs from the project's `.venv/`, as if you had activated
it. Before that, ripple-effect checks that pytest is there, and that your library is installed from its
checkout.

Other ways to call it are refused, `python -m pytest` and `uv run pytest` included. `uv run` would first
put back the published version of your library.

## tox

```yaml
test: tox -re py,typecheck
```

- **`-r` must come first**, among tox's options: `tox -re py`, `tox -r -e py` or `tox --recreate`. tox
  would otherwise use its existing environments again, with the published version of your library.
- **tox must have the [tox-uv](https://github.com/tox-dev/tox-uv) plugin**, that's how your library
  gets in its environments.
- A wrapper is fine: `uvx --with tox-uv tox -re py`. That also works on a machine without tox.

After the run, ripple-effect looks at the environments that tox created. If one of them has your library
from anywhere else, the project fails. An environment without your library, such as one that only checks
the code style, is fine.

Projects that only use tox don't get a `.venv/`.

### Run it again by hand

ripple-effect shows the variable it sets for tox. Run the same in the project's folder, to look into a
failure:

```console
### portable-python
UV_OVERRIDE=~/dev/greeter/build/ripple-check/.ripple/overrides.txt
Running: tox -re py
```
