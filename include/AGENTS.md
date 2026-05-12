<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# include

## Purpose
This directory contains the public C and C++ API headers for llama.cpp. `llama.h` defines all public structs, enums, and function signatures that external consumers use to integrate llama.cpp into their applications. These are the only headers intended for external use — all implementation details live in `src/`.

## Key Files
| File | Description |
|------|-------------|
| `llama.h` | Main public C API: opaque types (`llama_model`, `llama_context`, `llama_sampler`), params structs, and ~200 functions for model loading, inference, sampling, and tokenization |
| `llama-cpp.h` | C++ convenience wrappers: custom deleters and `unique_ptr` aliases for automatic resource cleanup |

## For AI Agents

### Working In This Directory
**Changes here define the public ABI/API contract and affect all consumers.**

- Never remove or reorder struct fields (breaks memory layout)
- Never change existing function signatures (breaks callers)
- Never rename exported symbols without a deprecation cycle
- New fields appended at struct end are generally safe
- New functions must use `LLAMA_API` macro for cross-platform visibility
- Mark deprecated functions with the `DEPRECATED(func, hint)` macro
- Test that C API changes don't break `tests/test-c.c`

### Common Patterns
- **Opaque pointers**: Core types are forward-declared only; allocation/deallocation via factory functions (`llama_model_load_from_file` / `llama_model_free`)
- **Default params**: Always initialize params structs via `llama_*_default_params()` before use — new fields may be added in future versions
- **Token types**: `llama_token` = int32_t, `llama_pos` = int32_t, `llama_seq_id` = int32_t
- **Naming**: All exported symbols use the `llama_` prefix

## Dependencies

### Internal
- `ggml.h`, `ggml-backend.h`, `ggml-alloc.h`, `ggml-opt.h` — GGML tensor/compute library
- `gguf.h` — GGUF file format support

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
