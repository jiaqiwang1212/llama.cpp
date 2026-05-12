<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# docs

## Purpose
User-facing and developer documentation for the llama.cpp project. Covers build instructions, platform-specific guides, feature usage, backend configuration, and developer references for extending the codebase. Documentation is written in Markdown.

## Key Files
| File | Description |
|------|-------------|
| `build.md` | Primary build guide: CMake options, platform-specific instructions, backend flags |
| `install.md` | Installation guide for pre-built binaries and package managers |
| `docker.md` | Docker image usage and container setup |
| `android.md` | Android cross-compilation and app build guide |
| `multimodal.md` | Multimodal (vision+language) model usage |
| `function-calling.md` | Tool/function calling with supported models |
| `speculative.md` | Speculative decoding setup and configuration |
| `multi-gpu.md` | Multi-GPU inference setup (tensor parallelism, device split) |
| `ops.md` | GGML operation documentation overview |
| `autoparser.md` | Auto-parser system for chat template detection |
| `preset.md` | Preset configuration system documentation |
| `llguidance.md` | llguidance structured output integration |
| `build-riscv64-spacemit.md` | RISC-V SpaceMIT K1 build guide |
| `build-s390x.md` | IBM s390x (mainframe) build guide |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `development/` | Developer guides: adding models, parsing system, contribution workflows |
| `backend/` | Backend-specific documentation (Snapdragon, VirtGPU) |
| `multimodal/` | Per-model multimodal documentation |
| `android/` | Android-specific documentation |
| `ops/` | Per-operation GGML documentation |

## For AI Agents

### Working In This Directory
- Keep documentation in sync with code changes — if a flag or API changes, update the relevant `.md` file
- `docs/development/HOWTO-add-model.md` is the canonical guide for adding new model architectures
- `docs/development/parsing.md` documents the PEG parser used for chat templates
- `build.md` is frequently consulted by users — keep CMake option names accurate
- Do not add documentation for features that don't exist yet

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
