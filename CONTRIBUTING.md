# Contributing

## Development setup

The repository uses [mise](https://mise.jdx.dev/) to pin its tools and
[uv](https://docs.astral.sh/uv/) for Python environments.

```bash
mise install
uv sync
```

That gives you the `current` Core Lane — the newest ansible-core, on Python
3.14 — plus every lint and docs tool. The second Core Lane, ansible-core 2.16 on
Python 3.12, lives in `lanes/core-2.16/` and uv sets it up on demand; you do not
need to install anything for it.

## Tasks

| Command | What it does |
| --- | --- |
| `mise run test` | Tests for the repo's own tooling in `tools/` |
| `mise run lint` | ansible-lint, yamllint, antsibull-docs lint, defaults-vs-spec |
| `mise run docs` | Regenerate the options block in every role README |
| `mise run molecule <role> [platform] [--lane 2.16\|current]` | Run a role's scenario |

## Running the role tests

```bash
mise run molecule firewall             # every platform, every lane
mise run molecule firewall el9         # one platform, both its lanes
mise run molecule firewall el8 --lane 2.16
```

This needs **rootless podman** on a Linux host. It is the only engine, locally
and in CI, so "passes locally" means "passes in CI". Containers run with
`NET_ADMIN` and `NET_RAW` and never privileged, so no test container gets root
on the machine running it.

It does **not** work in the devcontainer: podman needs a privileged outer
container to run there, which is exactly what the engine choice rules out. The
devcontainer is for editing, linting and docs.

## Adding a role

1. Create `roles/<name>/` with the usual layout.
2. Declare its Target Platforms in `meta/main.yml` under
   `galaxy_info.platforms`. This is what CI tests it against — nothing in a
   workflow names a platform.
3. Write `meta/argument_specs.yml`. Every role ships one: it is the source the
   README options table is generated from, and ansible-lint requires it.
4. Start the README from `docs/role-readme-skeleton.md`, keeping the
   `BEGIN_ANSIBLE_DOCS` / `END_ANSIBLE_DOCS` markers, then run `mise run docs`.
5. Add a scenario at `extensions/molecule/<name>/` with a `molecule.yml`
   naming the scenario, a `converge.yml` and a `verify.yml`. Copy
   `extensions/molecule/firewall/` — the shared plumbing is inherited, so a
   scenario should be small.
6. `verify.yml` must assert **live state on the host**, by asking the system
   rather than re-reading the variables the role was given. Re-reading its own
   input passes whether or not anything reached the machine.

## Pull requests

**One change per pull request.** Keep each pull request to a single change
where you can. It is squash-merged into one commit, and that commit is one line
in the changelog, so two unrelated changes in one pull request read as one.

**Title.** Conventional Commits, checked by CI. The title is the commit message
and the changelog entry, and its type decides the next version, so write it for
someone reading the release notes:

| Type | Effect on the version | In the changelog |
| --- | --- | --- |
| `feat` | patch before 1.0, minor after | Features |
| `fix` | patch | Bug Fixes |
| `perf` | patch | Performance Improvements |
| `revert` | patch | Reverts |
| `docs`, `chore`, `ci`, `test`, `build`, `refactor`, `style` | no release | hidden |
| `!` after the type, as in `feat!:` or `fix(firewall)!:` | minor before 1.0, major after | Breaking Changes |

Scope is optional. When a change touches one role, the scope is the role name:
`fix(firewall): stop pruning ssh when a rule renames it`.

Only the title is used. The pull request description never reaches the commit,
so a `BREAKING CHANGE:` footer in it does nothing: mark a breaking change with
`!` in the title.

A pull request that changes role code under a title type that does not release
gets an advisory warning. It never blocks the merge. A refactor really might not
need a release, but a fix titled `chore:` would ship unannounced.

Renovate's pull requests are typed `chore` or `ci`, because nothing they update
reaches a user. They never cut a release on their own.

**Listing more than one change (optional).** If a pull request really does
contain several user-facing changes, list each one in its description between
these markers, and they replace the title in the changelog:

```text
BEGIN_COMMIT_OVERRIDE
feat(firewall): support rich rules in the public zone

fix(firewall): stop pruning ssh when a rule renames it
END_COMMIT_OVERRIDE
```

Each entry follows the same title rules, separated by a blank line. Put a
breaking (`!`) entry first: release-please starts a new entry only at a type
without `!`. Without the block, the title is used, which is right for almost
every pull request.

**Checks.** Four required: `Lint Result`, `Sanity Result`, `Molecule Result`,
`PR Meta Result`. Each is a Result Job summarising a whole workflow, so the red X
is on the summary and the detail is in the job behind it.

On a pull request, Molecule runs only the roles you touched. Changing shared test
plumbing, `galaxy.yml` or either lane's lock file runs everything. The Release PR
changes `galaxy.yml`, so it always runs everything.

If role docs are out of date, the `docs-current` check fails and tells you to
run `mise run docs` and commit the result.

## Cutting a release

[release-please](https://github.com/googleapis/release-please) keeps a standing
Release PR, titled `chore(release): X.Y.Z`. On every merge to `main` that would
release, it updates that pull request with the next version in `galaxy.yml` and
the new entry at the top of `CHANGELOG.md`.

To release, review and merge the Release PR like any other pull request. That
tags the version, publishes a GitHub Release with the changelog entry as its
notes, and attaches the collection tarball. Publishing to Galaxy is a separate,
manual run of the `Publish to Galaxy` workflow with that tag.

The version comes from the titles merged since the last release, using the table
above. Before 1.0, breaking changes bump only the minor version, so reaching
`1.0.0` stays a deliberate decision rather than something a rename does by
accident. To choose a version yourself, such as `1.0.0`, add a `Release-As:`
footer to an override block in any pull request:

```text
BEGIN_COMMIT_OVERRIDE
feat: declare the collection stable

Release-As: 1.0.0
END_COMMIT_OVERRIDE
```

Do not edit the Release PR by hand: release-please rewrites it. To correct an
entry after its pull request has merged, add or edit a `BEGIN_COMMIT_OVERRIDE`
block in that pull request's description. Editing the title does nothing by then,
because the commit already exists. The Release PR picks up the correction the
next time `Release` runs: on the next merge to `main`, or start it by hand.

## Where decisions live

- `docs/github-repo-settings.md` — settings a human applies by hand, and the
  one-time provisioning steps an agent cannot do for you.
- Comments, kept short, only where code looks redundant or wrong without them.
