# Verity RedTeam Homebrew Tap

Official Homebrew tap for [`verity-redteam-core`](https://github.com/JMartynov/verityredteam-free) — an offline, deterministic SAST, DAST, and SQL AST guard toolkit for Model Context Protocol (MCP) servers and AI agent tools.

> **Documentation Portal:** [https://jmartynov.github.io/verityredteam-free/](https://jmartynov.github.io/verityredteam-free/) · [Homebrew Installation Guide](https://jmartynov.github.io/verityredteam-free/latest/getting-started/installation/#install-with-homebrew) · [CLI Reference](https://jmartynov.github.io/verityredteam-free/latest/cli/reference/)

## Prerequisites

- [Homebrew](https://brew.sh/) on macOS (Apple Silicon or Intel) or Linux (Linuxbrew).
- **Zero Python or virtualenv management required:** [`Formula/verity.rb`](Formula/verity.rb) uses `Language::Python::Virtualenv` to build a self-contained virtualenv with `python@3.13`, `libyaml`, and pinned PyPI sdist SHA-256 resources, isolated from your system or project Python environments.

## Installation

### Two-step install (recommended for easy discovery and updates)

```bash
brew tap JMartynov/tap
brew install verity
```

### Single-command install

```bash
brew install JMartynov/tap/verity
```

## Verify Installation

Confirm the CLI binary resolves on `PATH` and run Homebrew's built-in formula test block:

```bash
verity --version
which verity
brew test JMartynov/tap/verity
```

## First-Run Usage

Run the zero-Docker offline self-test demo (SQLi, BOLA, NoSQLi, and code-injection checks):

```bash
verity test --demo
```

Discover and audit local MCP client configurations (Claude Desktop, Cursor, VS Code, Windsurf, Cline, and more):

```bash
verity scan
verity scan --offline
```

Scan a project directory or MCP server repository (SAST + OSV advisories + typosquatting + CycloneDX SBOM export):

```bash
verity scan --path ./my-mcp-server
verity scan --offline --format cyclonedx --scanners vuln --output sbom.json
```

Gate brownfield repositories in CI with a deterministic baseline and severity threshold:

```bash
verity scan --path . --save-baseline .verity-baseline.json
verity scan --path . --baseline .verity-baseline.json --fail-on-new --fail-on-severity high
```

Run Verity as a local stdio MCP server for IDE agents:

```bash
verity serve
```

Example `mcpServers` config (works across Claude Desktop, Cursor, Windsurf, and Cline):

```json
{
  "mcpServers": {
    "verity": {
      "command": "verity",
      "args": ["serve"]
    }
  }
}
```

Because Homebrew places `verity` at a predictable system prefix (`/opt/homebrew/bin/verity` on Apple Silicon, `/usr/local/bin/verity` on Intel macOS, `/home/linuxbrew/.linuxbrew/bin/verity` on Linux), GUI IDE apps can launch it cleanly without inheriting shell `pyenv` or `.venv` `PATH` settings.

## Upgrading, Inspecting & Uninstalling

```bash
brew update && brew upgrade verity
brew info JMartynov/tap/verity
brew uninstall verity
brew untap JMartynov/tap
```

## Troubleshooting

- **GUI IDE cannot find `verity`:** Desktop apps often omit shell `PATH` entries. Set `"command"` in your `mcpServers` config to the full Homebrew binary path:
  - Apple Silicon macOS: `/opt/homebrew/bin/verity`
  - Intel macOS: `/usr/local/bin/verity`
  - Linuxbrew: `/home/linuxbrew/.linuxbrew/bin/verity`
- **`brew upgrade verity` says already up to date right after a release:** Run `brew update && brew upgrade verity` to refresh tap metadata first.
- **Air-gapped / offline environments:** Pass `--offline` (e.g., `verity scan --offline`) to disable remote snapshot fetching and rely strictly on bundled caches.

## Automated Release Updates

`Formula/verity.rb` is deterministically generated from PyPI sdist metadata and SHA-256 checksums via [`scripts/generate_homebrew_formula.py`](https://github.com/JMartynov/verityredteam-free/blob/main/scripts/generate_homebrew_formula.py) and automatically kept in sync by [`.github/workflows/homebrew-tap.yml`](https://github.com/JMartynov/verityredteam-free/blob/main/.github/workflows/homebrew-tap.yml) in `JMartynov/verityredteam-free` whenever a new release is published to PyPI.

## Stage B: `Homebrew/homebrew-core` Graduation Readiness Checklist

Once `verityredteam-free` is ready to graduate from this personal tap into `Homebrew/homebrew-core` (enabling `brew install verity` without a tap prefix):

- [ ] **Notability thresholds**: Meet `Homebrew/homebrew-core` popularity requirements (**≥75 stars / ≥30 forks** for third-party submissions, or **≥225 stars / ≥90 forks** for self-submissions).
- [ ] **Python 3.15 compatibility**: Validate all runtime dependencies on Python 3.15 in CI and lift `requires-python = ">=3.12,<3.15"` to `">=3.12,<3.16"` in `pyproject.toml` so the formula tracks `homebrew/core`'s active `python@3.15` formula.
- [ ] **Formula audit**: Run `brew update-python-resources verity` and `brew audit --new --formula verity` with zero warnings or errors.
- [ ] **Upstream PR & retirement**: Open the formula PR against `Homebrew/homebrew-core`, and retire/archive `JMartynov/homebrew-tap` once merged.

## License

Apache-2.0 — see [`JMartynov/verityredteam-free`](https://github.com/JMartynov/verityredteam-free/blob/main/LICENSE).
