# qikec

Small Python command for pin sort across Dockerfiles, written so the output can be committed and diffed.

qikec - pin sort for Dockerfiles, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about pin sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/qikec/releases) and [wiki](https://github.com/gomyx/qikec/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/qikec
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qikec sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, ADD auto-extracts local tar archives while COPY does not.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
qikec [note] instruction #1: build arguments declared before FROM are only visible to FRO
qikec [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
qikec [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
qikec [note] instruction #4: the latest tag is mutable and breaks reproducible builds
qikec [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
qikec [repair] instruction #6: a .dockerignore file controls what reaches the build context
qikec [repair] instruction #7: build arguments declared before FROM are only visible to FRO
qikec [repair] instruction #8: ADD auto-extracts local tar archives while COPY does not
qikec [pass] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
