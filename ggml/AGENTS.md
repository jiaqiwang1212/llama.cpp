<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# ggml

## Purpose
ggml is the tensor library and ML compute framework underlying llama.cpp. It provides a lazy computation graph API where tensor operations are defined first and then executed via pluggable backends (CPU, CUDA, Metal, Vulkan, and many others). ggml is maintained as an upstream project at `ggml-org/ggml` and synced into llama.cpp via `scripts/sync-ggml.sh` — changes here may need to be upstreamed.

## Key Files
| File | Description |
|------|-------------|
| `include/ggml.h` | Core tensor library header: `ggml_tensor`, `ggml_context`, computation graph API, 150+ tensor ops |
| `include/ggml-backend.h` | Backend abstraction: registration, buffer management, device interfaces |
| `include/ggml-alloc.h` | Graph-aware memory allocator API |
| `include/ggml-opt.h` | Optimization algorithms (AdamW, SGD) for training |
| `include/gguf.h` | GGUF file format reader/writer |
| `src/ggml.c` | Core tensor operation implementations |
| `src/ggml-backend.cpp` | Backend registry and dynamic loading |
| `src/ggml-alloc.c` | Memory allocator implementation |
| `src/gguf.cpp` | GGUF format read/write implementation |
| `src/ggml-quants.c` | Quantization kernels (Q4_0, Q4_K, Q8_0, etc.) |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `include/` | Public API headers (see individual `ggml-*.h` files) |
| `src/` | Core implementation + backend subdirectories (see `src/AGENTS.md`) |
| `cmake/` | CMake find modules for optional dependencies |

## For AI Agents

### Working In This Directory
- **Upstream sync**: ggml syncs from `ggml-org/ggml` via `scripts/sync-ggml.sh`. Check `scripts/sync-ggml.last` for the last synced commit. Significant local changes risk merge conflicts on the next sync.
- **Backend isolation**: Each backend lives in its own subdirectory with its own `CMakeLists.txt`. Backends implement the interface in `ggml-backend.h` — core ggml code does not need modification to add a backend.
- **Adding ops**: Define in `ggml.c`, add wrapper in `ggml.cpp`, optionally add backend-specific kernels in backend directories.

### Common Patterns
- Tensors allocated in a `ggml_context`, freed when context is destroyed
- Operations build a graph lazily — no compute happens until `ggml_graph_compute()` is called
- Use `ggml_alloc.h` for graph-aware allocation to avoid fragmentation
- Quantized types are stored compressed; dequantization happens in-kernel at compute time

## Dependencies

### Internal
- `src/ggml-threading.h` — thread pool for parallel ops

### External
- CUDA Toolkit 12+ (CUDA backend), Apple Metal (Metal backend), Vulkan SDK 1.2+ (Vulkan backend)
- OpenBLAS / Apple Accelerate (BLAS backend), AMD ROCM/HIP, Intel SYCL/oneAPI
- Optional: KleidiAI (ARM), AMX (Intel Sapphire Rapids+), ZenDNN (AMD CPU)

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
