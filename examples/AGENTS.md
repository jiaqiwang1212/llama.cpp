<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# examples

## Purpose
Example programs and reference implementations demonstrating how to use the llama.cpp library. Examples range from minimal single-file C++ programs to full mobile apps (Android, iOS) and IDE plugins. They serve as integration guides and starting points for developers building on top of llama.cpp. Examples are intentionally kept simple — complex production features belong in `tools/`.

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `simple/` | Minimal single-file text generation example |
| `simple-chat/` | Minimal chat example with template support |
| `batched/` | Batched token generation across multiple sequences |
| `batched.swift/` | Swift version of the batched example |
| `embedding/` | Text embedding generation example |
| `speculative/` | Full speculative decoding with a draft model |
| `speculative-simple/` | Simplified speculative decoding |
| `lookahead/` | Lookahead decoding (Jacobi sampling) example |
| `lookup/` | N-gram lookup decoding example |
| `parallel/` | Parallel inference simulating multiple users |
| `retrieval/` | Embedding-based retrieval augmented generation |
| `passkey/` | Long-context passkey retrieval benchmark |
| `save-load-state/` | KV cache state serialization/deserialization |
| `diffusion/` | Diffusion language model inference |
| `training/` | Fine-tuning and LoRA training examples |
| `eval-callback/` | Custom evaluation callback during inference |
| `llama.android/` | Android app with JNI bindings |
| `llama.swiftui/` | iOS/macOS SwiftUI app |
| `llama.vim/` | Vim plugin for in-editor completion |
| `gguf/` | GGUF file inspection and manipulation |
| `debug/` | Debug and introspection utilities |
| `model-conversion/` | Model format conversion helpers |
| `convert-llama2c-to-ggml/` | Converts llama2.c format models to GGUF |
| `sycl/` | SYCL-specific inference examples |
| `gen-docs/` | Documentation generation from model outputs |
| `simple-cmake-pkg/` | Minimal example of using llama.cpp as a CMake package |
| `deprecation-warning/` | Demonstrates deprecated API usage warnings |
| `idle/` | Keep-alive / idle server example |

## Key Files (Root Level)
| File | Description |
|------|-------------|
| `json_schema_pydantic_example.py` | JSON Schema generation from Pydantic models |
| `pydantic_models_to_grammar.py` | Convert Pydantic models to GBNF grammars |
| `pydantic_models_to_grammar_examples.py` | Grammar generation examples |
| `json_schema_to_grammar.py` | Python JSON Schema → GBNF converter |
| `regex_to_grammar.py` | Regex → GBNF converter |
| `reason-act.sh` | ReAct prompting example script |
| `convert_legacy_llama.py` | Legacy llama model conversion |
| `server_embd.py` | Server embedding client example |
| `server-llama2-13B.sh` | Server launch script example |

## For AI Agents

### Working In This Directory
- Examples should remain simple and focused — one concept per example
- Each C++ example has its own `CMakeLists.txt`; it must be added to `examples/CMakeLists.txt` to be built
- Mobile apps (Android, SwiftUI) have their own build systems (Gradle, Xcode) — do not modify without understanding those ecosystems
- Python examples at root level require `gguf-py` and other Python deps from `requirements/`

### Common Patterns
- C++ examples: initialize with `common_init_from_params()`, run inference loop, print tokens as they arrive
- Simple examples should not use `common/` at all — demonstrate raw `llama.h` API usage instead
- Mobile examples wrap the C API via JNI (Android) or Swift bridging (iOS)

## Dependencies

### Internal
- `include/llama.h` — primary API
- `common/` — used by most C++ examples for arg parsing and sampling

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
