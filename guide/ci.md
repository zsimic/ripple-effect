# Run it in CI

This tests the projects that depend on your library on each pull request, with GitHub Actions:

```yaml
name: Downstream

on:
  pull_request:
    branches: [main]

jobs:
  downstream:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10.3.0
      - run: uvx --with tox-uv ripple-effect run --clean
```

- `upstream: .` in your `ripple-effect.yml` is then the pull request's version of your library.
- `--with tox-uv` is only needed if a test command is a plain `tox`.
- `--clean` empties the proving grounds first. A new CI machine has none, but one that's used again may
  have leftovers.

On another CI service, install uv, then run the same command.

ripple-effect exits with code 1 if a project fails, or if the config is wrong.

## Which Python is used

Each `.venv/` is created with the Python that the project asks for in its `.python-version` file.
Without one, it's the Python that runs ripple-effect. To choose, set `python` in the config:

```yaml
upstream: .
python: "3.13"
downstream-projects:
  - https://github.com/example/project-b.git
```

Keep the quotes: without them, YAML reads `3.10` as the number `3.1`.

## Find what failed

The output is split by headings, for people, scripts and coding agents to find the part they need:

| Heading | What's there |
| --- | --- |
| `## Preparation` | Cloning, creating each `.venv/`, installing your library |
| `## Testing` | Output of the test commands |
| `## Outcome` | One line per project, with why it failed |
| `## Errors` | What's wrong with the config, on stderr |

Preparation and testing have a `### <project>` heading for each project.

The full output of the last run is also in `last-run.log`, in the proving grounds, without colors.

## Try the same locally

```sh
ripple-effect run --clean
```

`--clean` refuses to run if the proving grounds contain your config file, or a local project.
