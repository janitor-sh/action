# janitor-sh Action 🧹

Automatically format and lint your repository using the core **janitor** engine.

This action integrates the [janitor CLI](https://github.com/janitor-sh/cli) directly into your GitHub workflows, ensuring your code stays clean and consistent with every push.

## Usage

Add the following step to your workflow file (e.g., `.github/workflows/ci.yml`):

```yaml
steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0 # Required for automated commits

  - name: Run janitor
    uses: janitor-sh/action@v1
    with:
      github_token: ${{ secrets.GITHUB_TOKEN }}
      auto_commit: "true"
```

## Inputs

| Input | Description | Default |
| :--- | :--- | :--- |
| `tool` | Specify a single tool to run (e.g., `ruff`, `biome`, `clippy`). | Runs all |
| `auto_commit` | When `"true"`, forces `--auto-commit` and overrides CLI defaults. | `"false"` |
| `no_commit` | When `"true"`, forces `--no-commit` and overrides CLI defaults. | `"false"` |
| `github_token` | The GitHub token to use for automated commits. | `${{ github.token }}` |

> [!NOTE]
> `auto_commit` and `no_commit` are mutually exclusive.
> When both are `"false"`, janitor CLI default commit behavior applies.

## Supported Tools

- **Ruff** (Python)
- **Biome** (JS/TS/Web)
- **Clippy & Cargo Fmt** (Rust)

---
© 2026 janitor-sh. Automating quality, one commit at a time.
