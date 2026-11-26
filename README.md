# Verity RedTeam Homebrew Tap

Official Homebrew tap for [`verity-redteam-core`](https://github.com/JMartynov/verityredteam-free) — an offline, deterministic SAST, DAST, and SQL AST guard toolkit for Model Context Protocol (MCP) servers and AI agent tools.

## Quick Install

```bash
brew install JMartynov/tap/verity
```

Or tap first and install:

```bash
brew tap JMartynov/tap
brew install verity
```

Upgrade to the latest release:

```bash
brew upgrade verity
```

## Verification

Verify the installed CLI and run the built-in zero-Docker demo suite:

```bash
verity --version
verity test --demo
```

You can also run the Homebrew formula test block directly:

```bash
brew test verity
```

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
