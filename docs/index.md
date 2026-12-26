# ripple-effect internal docs

For maintainers. See the [README](../README.md) for a first run, the [guide](../guide/index.md) for
usage, and the [changelog](../CHANGELOG.md) for release history.

ripple-effect tests one library, the *upstream*, against projects that depend on it, the *downstreams*.
Its whole value is that a pass really means "passes against the upstream checkout". So a lot of the code
verifies that, and refuses setups that it can't verify.

## Follow a command

What happens on `ripple-effect run`:

1. `main()` in `src/ripple_effect/cli.py` creates a `RippleSpec` from the YAML file. All
   [problems in the config](./config.md) are found there, and reported before anything runs.
2. `RippleSpec.run()` starts [recording the output](./pipeline.md#output), then calls `prepare()`.
3. `UpstreamLocalized.prepare()` clones the upstream, if it's a URL. Its [wheel](./tox.md) is built
   next, if a test command needs it.
4. `DownstreamLocalized.prepare()` clones each project. If a test command runs from its `.venv/`, that
   gets created, and the upstream installed in it. See [prepare](./pipeline.md#prepare).
5. `DownstreamLocalized.run_tests()` calls `run()` on the [handler](./test-commands.md) of each test
   command. The handler verifies that the upstream checkout is what's tested, and says why it failed, if
   it did.
6. `RippleSpec.run_and_report()` prints the summary, and exits with code 1 if anything failed.

`ripple-effect prepare` stops after step 4, `ripple-effect show` after step 1.

## Where changes belong

`cli.py` only has the commands and their options. The rest is in `model.py`, where objects own each
other like this:

```text
RippleSpec                      the config: validation, order of the steps, summary
  ├─ OutputRecorder             what goes to last-run.log
  ├─ ProjectSettings            settings, and how each level overrides the one above
  ├─ UpstreamLocalized          the library: its wheel, and the uv overrides file
  └─ DownstreamGroup            one entry of downstream-projects
       └─ DownstreamLocalized   a project to test
            ├─ VirtualEnv       its .venv/: creating it, installing the upstream in it
            └─ RunWith          one test command: RunWithPytest, RunWithTox
```

`UpstreamLocalized` and `DownstreamLocalized` are both a `ProjectRef`: a local folder or a git URL,
which knows where its checkout is, and how to clone or update it.

## Decisions

- **No pass without proof.** A test command that ripple-effect can't verify is a config problem, see
  [test commands](./test-commands.md).
- **All config problems at once, before anything runs.** Users are mostly coding agents and CI: they fix
  the file in one go. See [config](./config.md).
- **Git URLs are only cloned into proving-grounds.** Local folders are used in place, on purpose: that's
  what makes them quick to iterate on.
- **`uv` does the installing**, always with an explicit python. See [prepare](./pipeline.md#prepare).
- **The `##` headings of the output are an interface**, the rest of it isn't. See
  [output](./pipeline.md#output).

## Pages

- [Contributing](./contributing.md): checks, tests, code style, the guide, releasing.
- [Config](./config.md): how the YAML is loaded, validated, and resolved into projects.
- [Pipeline](./pipeline.md): what `prepare` and `run` do, and how output is logged.
- [Test commands](./test-commands.md): the handlers that run and verify each test command.
- [tox](./tox.md): how tox envs are made to use the upstream checkout, and verified.
- [Roadmap](./roadmap.md): known gaps, and what's out of scope.
