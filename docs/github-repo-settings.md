# GitHub repository settings

Settings a human applies in the GitHub UI, recorded here because they are not
code and cannot be. This file is the source of truth: when something drifts,
re-read this and re-apply it.

Deliberately not a script. Driving rulesets through `gh api` is fiddly, needs an
admin token the repository otherwise has no use for, and drifts from what an
admin actually clicks.

## One-time provisioning

Steps an agent cannot do. Until these are done, the checks that depend on them
fail.

- [x] **Install the release bot GitHub App** on this repository, and store its
      credentials as the repository secrets `RELEASE_BOT_CLIENT_ID` and
      `RELEASE_BOT_PRIVATE_KEY`. `release.yml` uses its token so that the Release
      PR it opens runs the Required Checks. A pull request opened with the stock
      `GITHUB_TOKEN` starts no workflows and could never merge.
- [ ] **Create the `weekly-failure` label**, used by the weekly Molecule run's
      tracking issue.
- [ ] **Create a dedicated Galaxy service account** that owns the `ohioit`
      namespace, and store its API key as `ANSIBLE_GALAXY_API_KEY` in the
      `galaxy` environment. Not needed until publishing is turned on.

## Merge settings

- [ ] **Allow squash merging only.** Turn off merge commits and rebase merging.
      The `main` ruleset already enforces squash, so this only stops the merge
      button offering methods the ruleset would refuse.
- [x] **Squash merge commit message: "Pull request title".**

  > Both are load-bearing. release-please reads each commit on `main` as one
  > Conventional Commit: its subject picks the version and becomes the changelog
  > entry. A merge commit's subject is `Merge pull request #N`, which it
  > ignores. A commit body taken from the pull request description could carry
  > a stray `BREAKING CHANGE:` from upstream release notes that Renovate quotes.
  > `BEGIN_COMMIT_OVERRIDE` also works only with squash merges.

- [x] Automatically delete head branches after merge. (Optional, just tidy.)

## Rulesets

Two rulesets target the default branch, and GitHub applies both. They are split
because a bypass skips **every** rule in its ruleset: one combined ruleset with
an admin bypass would let an admin merge past a red check, not just without a
review. Keeping the checks in a ruleset nobody can bypass means the only thing
an admin can skip is the peer review.

### `main` — the gate nobody bypasses

- [x] Require a pull request before merging, with **0 approvals** here.
    - [x] Allowed merge methods: **squash** only.
- [x] Require status checks to pass — exactly these four, and no others, from
      GitHub Actions:
    - `Lint Result`
    - `Sanity Result`
    - `Molecule Result`
    - `PR Meta Result`
- [x] Block force pushes.
- [x] Restrict deletions.
- [x] **Empty bypass list.** The release bot pushes to its Release PR branch,
      never to `main`; the Release PR merges through the normal path like
      anything else.

Requiring a pull request here, with no approvals, means nobody pushes straight
to `main`, even with the bypass below. Squash-only gives a linear history, so
"Require linear history" is not set separately.

### `main-reviews` — peer review, which repository admins may bypass

- [x] Require a pull request before merging.
    - [x] **1 approval.**
    - [x] Require review from Code Owners (`.github/CODEOWNERS`).
    - [x] Dismiss stale approvals when new commits are pushed.
    - [x] Require approval of the most recent reviewable push, so whoever
          pushed last cannot approve their own push.
    - [x] Require conversation resolution before merging.
    - [x] Allowed merge methods: **squash** only.
- [x] **Bypass list: the Repository admin role**, mode "Always". This lets an
      admin merge their own pull request without a teammate's review. Use the
      repository role, not "Organization admin": that one covers only org owners.

GitHub combines the pull request rules from both rulesets and applies the
stricter value of each setting, so everyone without the bypass still needs the
approval.

Deliberately **not** enabled:

- **Require signed commits** — breaks local contributors for no gain here.
- **Require branches to be up to date before merging**, and **merge queue**. At
  this merge volume the stale-branch risk is small, and `push: main` plus the
  weekly Molecule run catch the rare semantic conflict. Revisit both together if
  merge volume makes it hurt.

Consequence accepted: the Release PR and every Renovate pull request need a
teammate's approval, unless a repository admin bypasses `main-reviews`. A rebase
or a Release PR update dismisses that approval.

## Why the required list is exactly four names

Each is a Result Job: the single job a workflow ends in, which passes only when
every job it depends on either succeeded or was skipped by design. Required
checks are matched by **job name**, not workflow name, so those four names are
unique across the repository and fixed for its life.

Adding a role, adding a lint tool, or moving the current Core Lane from 2.21 to
2.22 changes the jobs *behind* a Result Job and never this list. That matters
because this list is maintained by hand.

Not required, on purpose:

- `Labeler` — needs `pull-requests: write`, so it fails on fork pull requests by
  design.
- There is no docs auto-commit. The docs *gate* is `docs-current` inside
  `Lint Result`, which needs no token; contributors run `mise run docs`.
- `Release` — does not run on a pull request.
- `Release type (advisory)` — a warning, never a failure, and already behind
  `PR Meta Result`.

## Environments

- [ ] **`galaxy`** — holds `ANSIBLE_GALAXY_API_KEY`. Restrict to tags. No
      required reviewer for now; add one when publishing becomes automatic.

## Cutting a release

Merge the Release PR that release-please keeps open. Merging it tags the
version and publishes the GitHub Release with the tarball. See CONTRIBUTING.md.
The first release is `0.1.0`; `1.0.0` stays a deliberate declaration of
stability.

## Variables

- `GALAXY_PUBLISH_ENABLED` — **leave unset.** Setting it to `true` is what turns
  on automatic publishing on release. Until then `publish-galaxy.yml` runs only
  when someone starts it by hand.
