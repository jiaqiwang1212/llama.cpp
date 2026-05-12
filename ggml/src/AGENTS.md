<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# ggml/src

## Purpose
Implementation of the ggml tensor library core and all compute backends. The core files handle tensor operations, memory allocation, quantization, and the backend registry. Each `ggml-<backend>/` subdirectory is a self-contained hardware-specific accelerator implementation.

## Key Files
| File | Description |
|------|-------------|
| `ggml.c` | Core tensor operation implementations (arithmetic, matmul, activations, etc.) |
| `ggml.cpp` | C++ utilities and extensions on top of `ggml.c` |
| `gguf.cpp` | GGUF file format reader and writer |
| `ggml-backend.cpp` | Backend registry, scheduling, and compute graph dispatch |
| `ggml-backend-reg.cpp` | Dynamic backend registration and discovery |
| `ggml-backend-dl.cpp/h` | Dynamic library (`.so`/`.dll`) backend loading |
| `ggml-backend-meta.cpp` | Meta-backend for multi-device graph splitting |
| `ggml-backend-impl.h` | Internal backend interface definitions |
| `ggml-alloc.c` | Graph-aware tensor memory allocator |
| `ggml-quants.c/h` | Quantization kernels for all GGML quant types (Q4_0, Q4_K, Q8_0, IQ*, etc.) |
| `ggml-opt.cpp` | Optimization algorithms (AdamW) for training |
| `ggml-threading.cpp/h` | Thread pool for CPU parallel execution |
| `ggml-common.h` | Shared internal macros and type definitions |
| `ggml-impl.h` | Internal implementation helpers (not public API) |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `ggml-cpu/` | CPU backend: SIMD-optimized kernels (AVX2, AVX512, NEON, AMX), thread pool |
| `ggml-cuda/` | NVIDIA CUDA backend: 100+ GPU kernels, tensor cores, flash attention |
| `ggml-metal/` | Apple Metal backend: GPU compute shaders for macOS/iOS |
| `ggml-vulkan/` | Vulkan backend: cross-platform GPU (Windows/Linux/macOS) |
| `ggml-hip/` | AMD HIP/ROCm backend |
| `ggml-sycl/` | Intel SYCL backend for Intel GPUs/CPUs via oneAPI |
| `ggml-opencl/` | OpenCL backend (legacy, limited support) |
| `ggml-blas/` | OpenBLAS/Accelerate backend for CPU matrix multiplication |
| `ggml-rpc/` | RPC backend for distributed inference over network |
| `ggml-cann/` | Huawei CANN backend for Ascend processors |
| `ggml-hexagon/` | Qualcomm Hexagon DSP backend |
| `ggml-musa/` | Moore Threads MUSA GPU backend |
| `ggml-openvino/` | Intel OpenVINO inference backend |
| `ggml-virtgpu/` | Virtual GPU backend for emulation |
| `ggml-webgpu/` | WebGPU backend for browser/WASM deployment |
| `ggml-zdnn/` | IBM zDNN backend for IBM Z mainframes |
| `ggml-zendnn/` | AMD ZenDNN CPU backend |

## For AI Agents

### Working In This Directory
- **Upstream sync**: Core files (`ggml.c`, `ggml-backend.cpp`, `ggml-quants.c`, etc.) are synced from `ggml-org/ggml`. Avoid local-only changes to these files; prefer upstreaming.
- **Adding a new op**: Define in `ggml.c` + `ggml.h`, optionally add backend-specific kernels in backend subdirectories. The CPU backend (`ggml-cpu/`) must always have a reference implementation.
- **Backend interface**: New backends must implement all functions in `ggml-backend-impl.h`. Register via `ggml-backend-reg.cpp`.
- **Quantization**: New quant types need entries in `ggml-quants.c` (pack/unpack kernels) and `ggml.h` (enum + metadata).

### Common Patterns
- CPU SIMD paths: guarded by `#if defined(__AVX2__)`, `#if defined(__ARM_NEON)`, etc.
- CUDA kernels live in `ggml-cuda/*.cu` files, one file per operation group
- All backends use the `ggml_backend_t` handle type and `ggml_backend_buffer_t` for memory

## Dependencies

### Internal
- `ggml/include/` — public headers this implements

### External
- CUDA Toolkit (ggml-cuda), Metal framework (ggml-metal), Vulkan SDK (ggml-vulkan)
- AMD ROCm/HIP (ggml-hip), Intel oneAPI/SYCL (ggml-sycl), OpenBLAS (ggml-blas)

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
