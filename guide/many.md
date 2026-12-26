# Many projects

With more than a few projects, put what they share in one place:

```yaml
upstream: ~/dev/greeter
source-prefix: https://github.com/example/
test: tox -re py

downstream-projects:
  - project-a
  - description: Repos with a typecheck tox env
    test: tox -re py,typecheck
    sources: [project-b, project-c@main]
  - description: Repos not using tox
    test: pytest
    source-prefix: https://git.example.com/team/
    sources:
      - lib-a
      - source-ref: lib-b
        python: "3.13"
```

`ripple-effect show` tells what each project ends up with:

```console
$ ripple-effect show
## Config
config_path: ripple-effect.yml
upstream: ~/dev/greeter
proving-grounds: build/ripple-check
5 downstream projects:
 - source-ref: https://github.com/example/project-a
   prepare: auto
   test: tox -re py
 - Repos with a typecheck tox env:
   - source-ref: https://github.com/example/project-b
     prepare: auto
     test: tox -re py,typecheck
   - source-ref: https://github.com/example/project-c@main
     prepare: auto
     test: tox -re py,typecheck
 - Repos not using tox:
   - source-ref: https://git.example.com/team/lib-a
     prepare: auto
     test: pytest
   - source-ref: https://git.example.com/team/lib-b
     prepare: auto
     python: 3.13
     test: pytest
```

## List repos by name

`source-prefix` is put in front of bare names, those that are neither a URL nor a local path. Nothing is
added in between, so it normally ends with a `/`.

It can be a local folder too, such as `~/dev/`, to test the checkouts you have there.

## Group projects

An entry with `sources` is a group. Its settings apply to all its projects, and its `description` shows
up in `show` and in the summary of a run. A group can't contain another one.

The closest setting wins: the project's, then the group's, then the one at the top level. A `test` list
replaces the one above it, they aren't merged.

All settings are in the [reference](reference.md#config-file).
