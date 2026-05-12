<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# tests

## Purpose
Unit and integration tests for the llama.cpp library and its components. Tests cover backend operations, tokenization, grammar/structured output, sampling, quantization, chat templates, KV cache, model loading, and the PEG/Jinja parser engines. Most tests are C++ executables built by CMake; a few are Python scripts or shell scripts.

## Key Files
| File | Description |
|------|-------------|
| `test-backend-ops.cpp` | GGML backend operation correctness tests — the primary hardware validation suite |
| `test-grammar-parser.cpp` | GBNF grammar parser unit tests |
| `test-grammar-integration.cpp` | End-to-end grammar-constrained generation tests |
| `test-grammar-llguidance.cpp` | llguidance grammar backend tests |
| `test-tokenizer-0.cpp/py/sh` | Basic tokenizer round-trip tests |
| `test-tokenizer-1-bpe.cpp` | BPE tokenizer tests |
| `test-tokenizer-1-spm.cpp` | SentencePiece tokenizer tests |
| `test-tokenizer-random.py` | Random stress testing of tokenizers |
| `test-chat-template.cpp` | Chat template application tests |
| `test-chat-peg-parser.cpp` | PEG-based chat template parser tests |
| `test-chat-auto-parser.cpp` | Auto-parser detection tests |
| `test-jinja.cpp` | Jinja2 template engine unit tests |
| `test-json-partial.cpp` | Partial JSON parser streaming tests |
| `test-json-schema-to-grammar.cpp` | JSON Schema → GBNF conversion tests |
| `test-sampling.cpp` | Sampling algorithm tests (temperature, top-k, mirostat, etc.) |
| `test-quantize-fns.cpp` | Quantization function correctness |
| `test-quantize-perf.cpp` | Quantization performance benchmarks |
| `test-quantize-stats.cpp` | Quantization statistical accuracy |
| `test-peg-parser.cpp` | PEG parser engine unit tests |
| `test-llama-archs.cpp` | Architecture enum/metadata completeness tests |
| `test-rope.cpp` | RoPE position encoding tests |
| `test-log.cpp` | Logging system tests |
| `test-arg-parser.cpp` | CLI argument parser tests |
| `test-gguf.cpp` | GGUF format read/write tests |
| `test-gguf-model-data.cpp` | GGUF model data tests |
| `test-alloc.cpp` | GGML memory allocator tests |
| `test-c.c` | C API compatibility test (ensures API is usable from C) |
| `test-model-load-cancel.cpp` | Model load cancellation/interrupt test |
| `test-thread-safety.cpp` | Multi-threaded inference safety tests |
| `test-mtmd-c-api.c` | Multimodal C API test |
| `test-reasoning-budget.cpp` | Reasoning budget / thinking token tests |
| `test-regex-partial.cpp` | Partial regex streaming tests |
| `test-state-restore-fragmented.cpp` | KV cache fragmented state restore test |
| `test-gbnf-validator.cpp` | GBNF grammar validator tests |
| `testing.h` | Shared test utilities and assertion helpers |
| `get-model.cpp/h` | Downloads test models from HuggingFace |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `peg-parser/` | PEG parser test fixtures and grammar files |
| `snapshots/` | Expected output snapshots for snapshot-based tests |

## For AI Agents

### Working In This Directory
- New features in `src/` or `common/` should have corresponding tests here
- Tests that require model files use `get-model.cpp` to fetch them; mark with `LLAMA_CI` guards if they need network access
- `test-c.c` (note: `.c` not `.cpp`) verifies that `llama.h` is valid C — keep it compiling with a C compiler
- Backend tests in `test-backend-ops.cpp` should cover new GGML ops added in `ggml/src/`

### Testing Requirements
Build and run all tests:
```bash
cmake -B build && cmake --build build --target tests
cd build && ctest --output-on-failure
```
Run a single test: `./build/bin/test-<name>`

### Common Patterns
- Use `testing.h` helpers for assertions rather than raw `assert()`
- Tests are named `test-<component>.cpp` matching the component they test
- Tests that need a model path accept `--model` flag via `common_params_parse()`

## Dependencies

### Internal
- `include/llama.h`, `common/`, `ggml/include/` — tested components

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
