# Reference

## Commands

| Command | What it does |
| --- | --- |
| `ripple-effect show` | Show the config, with the settings of each project, and what's wrong with it |
| `ripple-effect prepare` | Clone or update the repos, create each `.venv/`, install your library in them |
| `ripple-effect run` | The same as `prepare`, then run the test commands and show a summary |

`prepare` and `run` accept `--clean`: empty the proving grounds first.

These options go before the command, as in `ripple-effect --dryrun run`:

| Option | What it does |
| --- | --- |
| `-c`, `--config FILE` | Use another config file than `ripple-effect.yml` |
| `-n`, `--dryrun` | Show what would be done, without doing it |
| `-v`, `--verbose` | Show more: updates of clones, and checks |

Without `--config`, the file named by the environment variable `RIPPLE_CONFIG` is used if it's set, or
else `ripple-effect.yml` in the current folder.

## Config file

| Key | Top level | Group | Project | Value |
| --- | --- | --- | --- | --- |
| `upstream` | required | | | The library to test: a local folder, or a git URL |
| `downstream-projects` | required | | | List of projects and groups |
| `proving-grounds` | ✓ | | | Where to clone repos, `build/ripple-check` by default |
| `source-ref` | | | required | A local folder, a git URL, or a bare name |
| `sources` | | required | | List of the projects of a group |
| `description` | | ✓ | | Title of the group, in `show` and in the summary |
| `source-prefix` | ✓ | ✓ | | What to put in front of [bare names](many.md#list-repos-by-name) |
| `test` | ✓ | ✓ | ✓ | [Test command](test-commands.md), or a list of them, `pytest` by default |
| `prepare` | ✓ | ✓ | ✓ | Command that creates `.venv/`, `auto` by default, see below |
| `python` | ✓ | ✓ | ✓ | Python of `.venv/`: a version in quotes (`"3.13"`), or a path |

- A project with no settings of its own can be written as plain text, without `source-ref:`.
- The project's setting wins over the group's, which wins over the top level's.
- Each project can only be listed once.

### Where projects come from

- **A local folder** starts with `.`, `~` or `/`. It's used
  [in place](local.md#what-changes-in-your-folders). Relative paths start from the folder of the
  config file.
- **A git URL** starts with `git@`, or contains `://`. Add a branch or a tag at the end of an `https://`
  URL: `https://github.com/example/project-b.git@main`.
- **Anything else is a bare name**, and needs a `source-prefix`.

Environment variables are replaced in local paths.

**🐞 Known issue:** a path that starts with a variable, such as `$HOME/dev/hello-cli`, isn't seen as a
local folder. Use `~/dev/hello-cli`. `proving-grounds` doesn't have that problem.

**🐞 Known issue:** a URL that starts with `ssh://git@` needs a branch at the end, and one that starts
with `git@` can't have any.

**🐞 Known issue:** a repo given with a tag is only right the first time. The next run moves its clone
to a branch, without saying so. Use `--clean` with tags, and also after you change the branch of a repo.

### How `.venv/` is created

It's only created for projects that have a `pytest` command, and only if there's no working one yet.
With `prepare: auto`:

1. If the project has a `requirements.txt` or a `tests/requirements.txt`, these are installed, then the
   project itself.
2. Otherwise, `uv sync` does it all.

The Python is the one of the `python` setting. Without it, uv follows the project's `.python-version`.
If there's none, it's the Python that runs ripple-effect.

With another `prepare` command, `python` isn't used: state it in the command.

## What's in the proving grounds

| Path | What it is |
| --- | --- |
| `<package name>/` | Clone of a repo, named after the Python package in it |
| `last-run.log` | Full output of the last `run` |
| `.ripple/` | Your library as built for tox, and the file that tells uv to use it |
