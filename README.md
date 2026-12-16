# Verticopolis/.github

The organization's shared files. `profile/README.md` is the page at
[github.com/Verticopolis](https://github.com/Verticopolis).

## Defaults for every repository

GitHub uses these in any Verticopolis repository that has no file of its own:

| File | What it is |
| --- | --- |
| `.github/FUNDING.yml` | The Sponsor button |
| `SECURITY.md` | How to report a vulnerability privately |
| `.github/ISSUE_TEMPLATE/` | Generic issue forms (bug, feature, documentation, task), each setting its issue type |
| `.github/PULL_REQUEST_TEMPLATE.md` | A generic pull request template |

The game, the engine, the components and the storage package keep their own
issue forms and PR templates, written for what each one holds.

## Shared docs

| Page | What it covers |
| --- | --- |
| [docs/bmad.md](docs/bmad.md) | The BMAD install every repository carries: versions, why we hold them, when and how to upgrade, and how to customize without forking |

## Shared checks

Three reusable workflows keep issues, pull requests and labels in the same
shape in every repository. Each repository calls them from a short workflow
of its own and keeps the files they read in its own `.github/`:

| Workflow | Reads | Does |
| --- | --- | --- |
| `pr-template.yml` | `.github/PULL_REQUEST_TEMPLATE.md` | Fails a PR description that drops a `## ` section, leaves one empty, ticks no "Type of change" box or leaves the hot-path record line blank |
| `issue-form.yml` | `.github/ISSUE_TEMPLATE/*.yml` | Adds `needs-form` to an issue whose body does not follow the form its type label names, and removes it once fixed |
| `sync-labels.yml` | `.github/labels.yml` | Creates or updates the listed labels; never deletes one |

A caller looks like this:

```yaml
name: PR template
on:
  pull_request:
    branches: [main]
    types: [opened, edited, reopened, synchronize, ready_for_review]
permissions:
  contents: read
jobs:
  description:
    uses: Verticopolis/.github/.github/workflows/pr-template.yml@main
```

`pr-template.yml` runs on `ubuntu-latest`. A private repository with its own
self-hosted runners can run it there instead by passing their labels as
JSON, for example `with: { runs-on: '["self-hosted","linux"]' }`. A public
repository leaves the input out.

The rules live in `checks/` with their tests. Run a check by hand from a
checkout of this repository, pointing `--root` at the repository you are
writing for:

```sh
node checks/pr-template-check.ts --root ../engine --body-file body.md
node checks/issue-form-check.ts --root ../engine --form bug_report --body-file issue.md
GH_REPO=Verticopolis/engine node checks/sync-labels.ts --root ../engine --dry-run
```

Build and test:

```sh
npm ci
npm run typecheck
npm test
```

## The actions lock

`.github/workflows/actions.lock` is GitHub's
[workflow dependency lockfile](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles).
It pins every action the workflows use, and the actions those actions use,
to a commit, and Actions runs the locked commit. The workflows name each
action by its exact release tag (`actions/checkout@v7.0.1`), and the lockfile
holds the commit. The **Verify the actions lock** check (`actions-lock.yml`)
fails a pull request when the workflows and the lockfile disagree, or when a
locked tag has moved upstream.

- **After adding a workflow or changing a `uses:` line,** regenerate the
  lockfile and commit it with the workflow. Never edit it by hand.

  ```sh
  gh extension install github/gh-actions-lock   # once
  gh actions-lock
  ```

- **Dependabot keeps the tags current** (`.github/dependabot.yml`, monthly,
  one grouped PR). It raises a tag and rewrites its lockfile entry in the same
  pull request. To raise one sooner, edit the `uses:` line and run
  `gh actions-lock`.
- **Read a lockfile diff like a dependency bump.** A changed `commit` is new
  code that will run. A changed `owner_id` or `repo_id` means the name now
  points at a different repository: stop and find out why.
- **A tag that moved upstream** fails the check. Read the action's history
  first, then run `gh actions-lock --relock`.
- **A new third-party action needs the organization's OK first.** Workflows
  in the Verticopolis organization may use actions from GitHub (`actions/*`,
  `github/*`), from Verticopolis itself, and an allow-list in the
  organization's Actions settings (now `Swatinem/rust-cache`,
  `taiki-e/install-action` and `rust-lang/crates-io-auth-action`). A run that
  calls any other action fails to start. Ask the owner to add it before the
  pull request that uses it, as `owner/repo@*`: the policy checks the locked
  commit, so an entry pinned to a tag never matches.
- **Not covered:** container images. The actions the shared reusable
  workflows use are locked here: a caller's own lockfile does not reach
  them.
