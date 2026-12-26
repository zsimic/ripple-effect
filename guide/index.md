<div class="re-hero" markdown>

# Know your blast radius before you push

<p class="re-tagline">ripple-effect runs the tests of the projects that depend on your Python library,
against the version of it that you're working on.</p>

[Get started](start.md){ .md-button .md-button--primary }
[Reference](reference.md){ .md-button }

</div>

Say you add an argument to a function of your library, `greeter`. Its own tests pass. Two projects use
it, listed in `ripple-effect.yml`:

```yaml
upstream: .
downstream-projects:
  - ~/dev/hello-cli
  - ~/dev/hello-web
```

Do they still work?

```console
$ ripple-effect run
...
## Testing

### hello-cli
Running: ~/dev/hello-cli/.venv/bin/pytest
...
    def main(name):
>       return greeter.greeting(name)
               ^^^^^^^^^^^^^^^^^^^^^^
E       TypeError: greeting() missing 1 required positional argument: 'polite'
...
### hello-web
Running: ~/dev/hello-web/.venv/bin/pytest
...
============================== 1 passed in 0.01s ===============================

## Outcome
hello-cli: FAILED (0.4s): exit code 1
hello-web: PASSED (0.4s)
1 test failed
```

- `hello-cli` breaks: you know before you release, and can give `polite` a default value.
- `hello-web` already states `polite`, it's fine.
- Both ran with your library as it is in your checkout. ripple-effect checks that, so that a pass isn't
  about the version published on PyPI.

## What it can do

<div class="grid cards re-cards" markdown>

-   :material-folder-sync-outline:{ .lg .middle } **Iterate locally**

    ---

    Use the checkouts you already have, next to repos that get cloned.

    [:octicons-arrow-right-24: Local checkouts](local.md)

-   :material-format-list-group:{ .lg .middle } **Cover many projects**

    ---

    List repos by name, and group those that share settings.

    [:octicons-arrow-right-24: Many projects](many.md)

-   :material-test-tube:{ .lg .middle } **Run their own checks**

    ---

    Use `pytest` or `tox`, one command or several.

    [:octicons-arrow-right-24: Test commands](test-commands.md)

-   :material-robot-outline:{ .lg .middle } **Automate it**

    ---

    Start from a clean state on each pull request, and find what failed.

    [:octicons-arrow-right-24: Run it in CI](ci.md)

</div>
