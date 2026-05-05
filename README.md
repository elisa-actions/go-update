# go-update

A reusable GitHub composite action that opens a pull request bumping the Go
toolchain in `go.mod` to the latest stable release. A configurable cooldown
period prevents PRs being opened immediately after a Go release lands.

The action:

1. Reads the current Go version from `go.mod`.
2. Queries `https://go.dev/dl/?mode=json` for the latest stable release.
3. Checks the release age via `proxy.golang.org` and skips if the release is
   younger than `cooldown-days`.
4. Runs `go mod edit -go=<latest>` and `go mod tidy`.
5. Commits the changes to a new branch and opens a pull request via `gh`.

If the branch already exists it is force-pushed; if a PR already exists the
step exits successfully without creating a duplicate.

## Usage

Minimal scheduled workflow (place in the consuming repository under
`.github/workflows/go-update.yml`):

```yaml
name: Update Go Version

on:
  schedule:
    - cron: "0 4 * * *" # Daily at 04:00 UTC
  workflow_dispatch:

jobs:
  update-go-version:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v6
      - uses: elisa-actions/go-update@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Advanced usage

```yaml
- uses: actions/checkout@v6
  with:
    token: ${{ secrets.GO_UPDATE_PAT }}
- uses: elisa-actions/go-update@v1
  with:
    working-directory: ./go
    cooldown-days: "7"
    base-branch: main
    branch-prefix: chore/update-go-
    commit-message: "chore(go): bump Go toolchain to {version}"
    pr-body: |
      Automated bump of the Go toolchain from `{current}` to `{latest}`.

      Triggered by `elisa-actions/go-update`.
    git-user-name: "github-actions[bot]"
    git-user-email: "github-actions[bot]@users.noreply.github.com"
    github-token: ${{ secrets.GO_UPDATE_PAT }}
```

## Inputs

| Name                | Required | Default                                                       | Description                                                                                                                                |
| ------------------- | -------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `working-directory` | no       | `.`                                                           | Directory containing `go.mod` relative to the repository root. Use e.g. `./go` for monorepos.                                              |
| `cooldown-days`     | no       | `5`                                                           | Days to wait after a new Go release before opening an update PR. Releases younger than this are skipped.                                   |
| `github-token`      | yes      | —                                                             | Token used to push the branch and create the PR. Use a PAT if the PR must trigger other workflows (the default `GITHUB_TOKEN` does not).   |
| `base-branch`       | no       | `main`                                                        | Branch the pull request targets.                                                                                                           |
| `branch-prefix`     | no       | `chore/update-go-`                                            | Prefix of the branch that is created. The new Go version is appended (e.g. `chore/update-go-1.24.2`).                                      |
| `commit-message`    | no       | `chore(go): update Go to {version}`                           | Commit message and PR title. `{version}` is replaced with the latest Go version.                                                           |
| `pr-body`           | no       | `Automated bump of the Go toolchain from \`{current}\` to \`{latest}\`.` | PR body. `{current}` and `{latest}` are replaced with the detected versions.                                                  |
| `git-user-name`     | no       | `github-actions[bot]`                                         | Git author name used for the commit.                                                                                                       |
| `git-user-email`    | no       | `github-actions[bot]@users.noreply.github.com`                | Git author email used for the commit.                                                                                                      |

## Outputs

| Name              | Description                                                                       |
| ----------------- | --------------------------------------------------------------------------------- |
| `current-version` | Current Go version detected from `go.mod` (e.g. `1.23.4`).                        |
| `latest-version`  | Latest stable Go version reported by `go.dev` (e.g. `1.24.2`).                    |
| `updated`         | `true` when a branch was pushed during this run, `false` otherwise.               |
| `pr-branch`       | Name of the branch that was pushed. Empty when no update was performed.           |

## Required permissions

The job calling this action must grant write permissions for both repository
contents (to push the branch) and pull requests (to open the PR):

```yaml
permissions:
  contents: write
  pull-requests: write
```

### Note on `GITHUB_TOKEN` vs. PAT

Pull requests created using the default `GITHUB_TOKEN` **do not trigger other
workflows** (`on: pull_request`, `on: push`, etc.). If your repository runs CI
on PRs and you want those checks to run on the auto-generated PR, pass a
personal access token (or a GitHub App token) via `github-token` **and** to
`actions/checkout` so that the `git push` performed by this action
authenticates as the PAT owner rather than the default `GITHUB_TOKEN`:

```yaml
steps:
  - uses: actions/checkout@v6
    with:
      token: ${{ secrets.MY_PAT }}
  - uses: elisa-actions/go-update@v1
    with:
      github-token: ${{ secrets.MY_PAT }}
```

Passing the PAT only to `github-token` is **not** sufficient: `actions/checkout`
persists its token as the git credential helper, so without `token:` on the
checkout step the `git push` still runs under `GITHUB_TOKEN` and downstream
workflows are suppressed by GitHub's anti-recursion rule — even though the
PR itself is opened by the PAT owner via `gh pr create`.

## How it works

- **Version detection** uses `go mod edit -json` so it works for both
  `go 1.x` and `go 1.x.y` directives.
- **Latest version** is taken from the `https://go.dev/dl/?mode=json` feed,
  filtered to stable releases.
- **Cooldown** is computed by fetching the toolchain module info from
  `proxy.golang.org` (`v0.0.1-go<version>.linux-amd64.info`) and comparing
  the release timestamp to the current time. This avoids upgrading to a brand
  new release that may still be in early adoption.
- **Idempotence**: re-running on the same day re-uses the same branch name
  (`<branch-prefix><version>`) and force-pushes; `gh pr create` exits
  gracefully when a PR for that branch already exists.
