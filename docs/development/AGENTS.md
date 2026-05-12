<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# docs/development

## Purpose
Developer-facing documentation for contributors to the llama.cpp codebase. Covers how to add new model architectures, the PEG parser system, debugging techniques, and performance optimization guides.

## Key Files
| File | Description |
|------|-------------|
| `HOWTO-add-model.md` | Step-by-step guide for adding a new model architecture to llama.cpp |
| `parsing.md` | Documentation for the PEG parser used in chat template processing |
| `debugging-tests.md` | Guide for debugging test failures and running tests with sanitizers |
| `token_generation_performance_tips.md` | Performance optimization tips for token generation |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `llama-star/` | Documentation for the llama-star project structure |

## For AI Agents

### Working In This Directory
- `HOWTO-add-model.md` is the canonical reference when adding new model support — always read it first
- `parsing.md` explains the PEG grammar format used by `common/peg-parser.cpp`
- When adding documentation for a new feature, place user-facing docs in `docs/` and developer docs here

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
