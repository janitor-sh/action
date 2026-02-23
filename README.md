# janitor-sh Action

Format and lint a repository with [janitor-sh CLI](https://github.com/janitor-sh/cli).

## Usage

```yaml
name: janitor

on:
  pull_request: {}

permissions:
  contents: write

jobs:
  janitor:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run janitor
        uses: janitor-sh/action@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          auto_commit: "true"
```

## Inputs

| Input | Description | Default |
| :--- | :--- | :--- |
| `tool` | Run only one tool (for example: `ruff`, `biome`, `clippy`). | All tools |
| `auto_commit` | When `"true"`, pass `--auto-commit`. | `"false"` |
| `no_commit` | When `"true"`, pass `--no-commit`. | `"false"` |
| `github_token` | Token exposed to janitor for authenticated GitHub operations. | `${{ github.token }}` |
| `skip_install` | When `"true"`, skip installing `uv` and `janitor-sh` and use `janitor` from `PATH`. | `"false"` |

Notes:
- `auto_commit` and `no_commit` cannot both be `"true"`.
- If both are `"false"`, janitor CLI default commit behavior is used.

## Permissions and Checkout

- Use `permissions: contents: write` when janitor may commit changes.
- Use `actions/checkout` with `fetch-depth: 0` when commits may be created.

## Versioning

- Consumers should use the major tag: `janitor-sh/action@v1`.
- Security-sensitive consumers can pin to a full commit SHA.
- Maintainers publish immutable release tags (`v1.2.3`) and move `v1` to the latest compatible release.

## Release Process

1. Ensure `Validate Action` and `Lint Workflows` are green on `main`.
2. Create and push a release tag:
   - `git tag v1.0.0`
   - `git push origin v1.0.0`
3. Move the major tag to that commit:
   - `git tag -f v1 v1.0.0`
   - `git push origin -f v1`
4. `Publish Release` workflow creates the GitHub Release notes for `v1.0.0`.

## Validation in This Repository

- `.github/workflows/validate-action.yml` tests commit/no-commit behavior and flag conflicts.
- `.github/workflows/lint-workflows.yml` runs `actionlint` on workflow and action syntax.
