# Versioning and releases

This document says what a version number promises, how the next one is
chosen, and how a release reaches users. Part 1 is the same in every
project of this family; part 2 is this project's own.

## Part 1: the rules

### Semantic versioning

Versions follow [Semantic Versioning 2.0](https://semver.org):
`MAJOR.MINOR.PATCH`, for example `1.4.2`. The number is a promise about the
**public surface**, the things users rely on. Part 2 lists them for this
project. Anything not on that list can change in any release.

| Bump | When | Examples |
|---|---|---|
| **Major** (1.4.2 → 2.0.0) | Something on the public surface is removed, renamed or behaves differently, so a user may have to change their code, config, data or commands | an endpoint or flag removed, a default changed, a response field renamed, a file format the new version cannot read without help |
| **Minor** (1.4.2 → 1.5.0) | Something new is added and everything existing keeps working; or something is deprecated; or a minimum requirement goes up | a new endpoint, flag, option or function; a deprecation warning; Go, Node or Python minimum raised; a data migration that old versions cannot undo |
| **Patch** (1.4.2 → 1.4.3) | Nothing is added or changed on purpose: the code is brought back in line with its documentation | a bug fix, a security fix, a speed-up, a dependency update, a clearer error message |

When in doubt between two levels, take the higher one.

A few cases decided once, so they are not argued again:

- **A bug fix that changes documented behaviour** is a fix if the
  documentation was what we meant, and a breaking change if the bug was what
  we documented. Fixing behaviour to match the docs is a patch.
- **A security fix** is a patch even if it refuses something that used to
  work, when that something was the vulnerability. The changelog says so in
  bold.
- **Documentation only** needs no release: the documentation site publishes
  `main` as the `dev` version.
- **Tests, refactoring, CI and tooling** need no release on their own.

### Before 1.0

All projects start at `0.1.0`. While the major version is `0`, the levels
shift down by one (as Cargo and many others do):

- a breaking change bumps the **minor**: `0.4.2` → `0.5.0`;
- everything else, new features included, bumps the **patch**: `0.4.2` → `0.4.3`.

So `0.4.x` releases are always safe to take, and a new `0.y` means "read
the changelog first".

A project goes to `1.0.0` when its public surface is written down in part 2
and we are willing to keep it working for a while. That is a decision, not
a milestone in features.

### Deprecation

Nothing on the public surface disappears without warning. It is first
deprecated in a minor release (a patch before 1.0): it keeps working, the
documentation marks it, and using it logs or prints a warning naming its
replacement. It is removed no earlier than the next major (the next minor
before 1.0), and the changelog entry for the removal says what to use
instead.

### Prereleases

A version may carry a suffix: `2.0.0-rc.1` comes before `2.0.0`. Only
`-alpha.N`, `-beta.N` and `-rc.N` are used, because Python packages can
express exactly those (`2.0.0rc1`; `scripts/changelog.sh pep440` converts).
Prereleases are published but never become the default (`latest` on npm and
the image registries; pip skips them unless asked). Every major release
after 1.0 goes out as at least one release candidate first.

### The changelog decides

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Every pull request that changes what users get adds an entry under
`## [Unreleased]`, in one of six sections. CI checks this; a change nobody
can notice gets the `no-changelog` label instead.

| Section | Meaning | Bump (from 1.0) | Bump (before 1.0) |
|---|---|---|---|
| Removed | something on the public surface is gone | major | minor |
| Changed | existing behaviour differs; mark breaking entries **Breaking:** | major if any entry is breaking, otherwise minor | minor if breaking, otherwise patch |
| Added | something new | minor | patch |
| Deprecated | still works, will go | minor | patch |
| Fixed | behaviour brought back to what is documented | patch | patch |
| Security | a vulnerability closed | patch | patch |

The next version is the highest bump any entry asks for. Entries are
written for users: what they can now do or must now change, not which file
moved.

### How a release happens

The tag is the release, and nobody pushes it by hand:

1. **Choose.** The `/release` skill compares `main` with the latest tag:
   the `[Unreleased]` entries, the changes to the public surface it can see
   in the code, the commits. It proposes a version and the reasons for it,
   and flags anything that disagrees (say, only "Fixed" entries but a
   removed flag).
2. **Release pull request.** After the maintainer agrees, it opens a pull
   request that only renames `## [Unreleased]` to `## [X.Y.Z] - <date>`,
   starts a new empty `[Unreleased]`, updates the comparison links, and
   bumps the version in any file that holds one. Its title is
   `Release vX.Y.Z`. The maintainer reviews it and merges it. Closing it
   releases nothing.
3. **Tag.** On `main`, `.github/workflows/tag.yml` sees a merged
   `Release vX.Y.Z` commit, checks that the changelog's newest version is
   `X.Y.Z`, untagged and newer than every tag, and that every file holding
   the version agrees, then tags the merge commit `vX.Y.Z` and starts the
   release workflow. Any other commit to `main` releases nothing, even one
   that edits the changelog's version headings.
   Where a ruleset protects `v*` tags, the GitHub Actions app needs a
   bypass for creating them, or `tag.yml` is refused.
4. **Publish.** `.github/workflows/release.yml` runs all of CI on the tag,
   then publishes every artefact (part 2) and a GitHub release whose notes
   are that version's changelog section.
5. **Documentation.** The documentation site reads the tags: a new minor
   gets its own documentation version, a patch updates the docs of its
   minor.

A published version is never changed or reused. A broken release is fixed
by the next patch; a dangerous one is also yanked or deprecated on the
registries.

## Part 2: hone-flow

### What is released

One Python package, `hone-flow`, on PyPI (`pip install hone-flow`, extras `cli`, `s3`, `metrics`, `gpu`),
and a GitHub release with the same files and the changelog section. The version is written in one place,
`__version__` in `src/hone_flow/__init__.py`; `pyproject.toml` reads it. The other honeworks packages
require it by version (`hone-flow>=0.1`), so a breaking release here is also a release decision for them.

### The public surface

1. **The Python API** (design §2): the names in `hone_flow.__all__`, the `Workflow` decorators and
   `Context` methods a step uses, and the error classes with what they mean.
2. **The shared ports** (`hone_flow.ports`): `GpuLease`, `RecordSink`, `RunStorage`, `TraceContext`, and
   `PORTS_VERSION`. Other honeworks packages implement these shapes; changing one is breaking and raises
   `PORTS_VERSION`.
3. **Run folders and the run format** (`docs/run-folders.md`, `docs/run-format.md`, `docs/records.md`):
   the manifest, the step records and the folder layout. A new version reads, resumes and forks runs
   written by every earlier version of the same major; a new optional manifest key is minor.
4. **The read API for browsers** (`docs/read-api.md`) and the span attributes others read
   (`hone.flow.*`).
5. **The command line** (`docs/cli.md`, extra `cli`): commands, flags, defaults and exit codes.
6. **Storage adapters and notifications** (`docs/storage.md`, `docs/notifications.md`): their
   constructors and the behaviour they promise (for S3, conditional create).
7. The extras and the supported Python versions in `pyproject.toml`.

Not on the public surface: modules starting with `_`, names not exported, log wording, examples and
tests. `hone_flow.testing` is public, for other packages' tests.

### Where to check a change

| Surface | Look at |
|---|---|
| Python API | `src/hone_flow/__init__.py`, design §2 |
| Ports | `src/hone_flow/ports.py` |
| Run format | `src/hone_flow/run_format.py`, `docs/run-format.md`, `docs/run-folders.md` |
| Read API, spans | `docs/read-api.md`, `src/hone_flow/spans.py` |
| Command line | `src/hone_flow/cli.py`, `docs/cli.md` |
