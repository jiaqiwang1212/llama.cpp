<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# cmake

## Purpose
CMake utility modules, toolchain files, and configuration templates used by the llama.cpp build system. Included by the root `CMakeLists.txt` to handle platform detection, cross-compilation, package config generation, and build metadata.

## Key Files
| File | Description |
|------|-------------|
| `common.cmake` | Shared CMake functions and macros used across the project |
| `build-info.cmake` | Extracts git version/commit info into `build-info.h` |
| `git-vars.cmake` | Git metadata extraction helpers |
| `download-models.cmake` | CMake functions for downloading test models |
| `license.cmake` | License file bundling for distributions |
| `llama-config.cmake.in` | Template for generating `llama-config.cmake` (find_package support) |
| `llama.pc.in` | Template for generating `llama.pc` (pkg-config support) |
| `arm64-apple-clang.cmake` | Cross-compilation toolchain: Apple ARM64 with Clang |
| `arm64-linux-clang.cmake` | Cross-compilation toolchain: Linux ARM64 with Clang |
| `arm64-windows-llvm.cmake` | Cross-compilation toolchain: Windows ARM64 with LLVM |
| `x64-windows-llvm.cmake` | Cross-compilation toolchain: Windows x64 with LLVM |
| `riscv64-spacemit-linux-gnu-gcc.cmake` | Cross-compilation toolchain: RISC-V SpaceMIT |

## For AI Agents

### Working In This Directory
- Toolchain files are passed via `-DCMAKE_TOOLCHAIN_FILE=cmake/<file>.cmake` during cross-compilation
- `llama-config.cmake.in` controls how downstream projects find llama.cpp via `find_package(llama)`
- Changes to `common.cmake` affect every CMakeLists.txt in the project — test across platforms
- Do not hardcode paths; use CMake variables and generator expressions

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
