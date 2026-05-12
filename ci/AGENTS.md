<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# ci

## Purpose
Continuous integration scripts and documentation for llama.cpp. These scripts define how automated builds and tests are run in CI environments, complementing the GitHub Actions workflows in `.github/workflows/`.

## Key Files
| File | Description |
|------|-------------|
| `run.sh` | Main CI test runner script: builds and runs tests for a given platform/backend configuration |
| `README.md` | CI setup and usage documentation |
| `README-MUSA.md` | CI documentation specific to Moore Threads MUSA GPU backend |

## For AI Agents

### Working In This Directory
- `run.sh` is the primary entry point for CI builds; it accepts environment variables to configure backend, build type, and test targets
- GitHub Actions workflows in `.github/workflows/` call into `ci/run.sh` for most test jobs
- When adding new backends or platforms, update both `ci/run.sh` and the relevant `.github/workflows/` files
- Do not break existing CI configurations — test locally before modifying these scripts

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
