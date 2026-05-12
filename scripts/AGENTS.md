<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# scripts

## Purpose
Build, development, CI, and utility scripts for the llama.cpp project. Includes ggml upstream sync tooling, benchmark comparison scripts, server test harnesses, dataset downloaders, Unicode data generators, and platform-specific setup scripts.

## Key Files
| File | Description |
|------|-------------|
| `sync-ggml.sh` | Syncs `ggml/` from upstream `ggml-org/ggml` repository |
| `sync-ggml-am.sh` | Alternative sync using `git am` patches |
| `sync-ggml.last` | Records last synced upstream ggml commit hash |
| `sync-vendor.py` | Updates vendor/ dependencies |
| `gen-unicode-data.py` | Regenerates `src/unicode-data.cpp` from Unicode tables |
| `gen-authors.sh` | Regenerates `AUTHORS` file from git history |
| `build-info.sh` | Extracts build metadata (version, commit) |
| `check-requirements.sh` | Validates Python requirements are installed |
| `compare-commits.sh` | Compares llama-bench results between two git commits |
| `compare-llama-bench.py` | Python script for structured benchmark comparison output |
| `compare-logprobs.py` | Compares log probability outputs between model versions |
| `fetch_server_test_models.py` | Downloads models required for server integration tests |
| `server-bench.py` | HTTP server throughput benchmarking script |
| `server-test-function-call.py` | Function calling integration tests against running server |
| `server-test-model.py` | Model-level server integration tests |
| `server-test-parallel-tc.py` | Parallel tool-calling server tests |
| `server-test-structured.py` | Structured output server tests |
| `tool_bench.py/sh` | Tool-calling benchmark scripts |
| `debug-test.sh` | Debug test runner with verbose output |
| `git-bisect.sh / git-bisect-run.sh` | Git bisect helpers for regression hunting |
| `hf.sh` | HuggingFace CLI helpers |
| `pr2wt.sh` | Checks out a PR into a git worktree |
| `get-hellaswag.sh` | Downloads HellaSwag evaluation dataset |
| `get-wikitext-2.sh` | Downloads WikiText-2 dataset |
| `get-winogrande.sh` | Downloads Winogrande dataset |
| `get-pg.sh` | Downloads Project Gutenberg text |
| `get-flags.mk` | Makefile helper for compiler flag detection |
| `xxd.cmake` | CMake-based xxd replacement for embedding binary data |
| `install-oneapi.bat` | Intel oneAPI toolkit installer (Windows) |
| `serve-static.js` | Minimal Node.js static file server for UI testing |
| `get_chat_template.py` | Extracts chat templates from HuggingFace models |
| `create_ops_docs.py` | Generates `docs/ops/` documentation from source |
| `verify-checksum-models.py` | Verifies SHA256 checksums of downloaded models |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `apple/` | Apple-specific build and signing scripts |
| `hip/` | AMD HIP/ROCm setup and build scripts |
| `jinja/` | Jinja template test and debugging scripts |
| `snapdragon/` | Qualcomm Snapdragon SDK setup scripts |

## For AI Agents

### Working In This Directory
- Do not edit `sync-ggml.last` manually — it is updated by `sync-ggml.sh`
- `gen-unicode-data.py` must be re-run when updating Unicode standard version; commit the regenerated `src/unicode-data.cpp`
- Server test scripts (`server-test-*.py`) require a running server instance; they are invoked by CI, not by `ctest`
- `compare-commits.sh` is the standard tool for performance regression detection

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
