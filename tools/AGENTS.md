<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# tools

## Purpose
End-user CLI tools and utilities built on top of the core llama.cpp library and `common/` helpers. Each subdirectory is a standalone tool with its own `CMakeLists.txt` that produces one or more executables. Tools range from the primary inference server to benchmarking, quantization, model analysis, and multimodal inference.

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `server/` | HTTP inference server with OpenAI-compatible API and web UI (see `server/AGENTS.md`) |
| `cli/` | `llama-cli` — interactive text generation and chat from the terminal |
| `llama-bench/` | Throughput/latency benchmarking tool (`llama-bench`) |
| `batched-bench/` | Batched inference benchmarking (`llama-batched-bench`) |
| `quantize/` | Model quantization: converts F16/F32 GGUF → Q4_K_M, Q8_0, etc. (`llama-quantize`) |
| `perplexity/` | Perplexity evaluation on text datasets (`llama-perplexity`) |
| `imatrix/` | Importance matrix computation for better quantization quality (`llama-imatrix`) |
| `export-lora/` | Merges a LoRA adapter into a base model GGUF (`llama-export-lora`) |
| `cvector-generator/` | Control vector generation for steering model behavior |
| `gguf-split/` | Splits or merges GGUF model files (`llama-gguf-split`) |
| `rpc/` | RPC server/client for distributed inference across machines (`llama-rpc-server`) |
| `tokenize/` | Tokenizer inspection and debugging tool (`llama-tokenize`) |
| `tts/` | Text-to-speech inference tool (`llama-tts`) |
| `mtmd/` | Multimodal (vision+language) inference tool (`llama-mtmd-cli`) |
| `parser/` | Grammar and PEG parser testing/debugging tool |
| `fit-params/` | Sampling parameter fitting via optimization |
| `completion/` | Shell completion scripts (bash, zsh, fish) for llama tools |
| `results/` | Stored benchmark result files |

## For AI Agents

### Working In This Directory
- Each tool is independently buildable; adding a new tool means creating a subdirectory with a `CMakeLists.txt` and adding it to `tools/CMakeLists.txt`
- Tools should use `common_params_parse()` for argument handling — do not invent custom argument parsers
- The server is the most complex tool; see `tools/server/README.md` and `tools/server/README-dev.md` before modifying it
- Build a single tool with: `cmake --build build --target llama-<toolname>`

### Common Patterns
- All tools follow: parse args → init model+context → run inference loop → cleanup
- Use `common_init_from_params()` to create model and context from `common_params`
- Sampling is handled via `common_sampler` from `common/sampling.h`
- Tools that process batches use `llama_batch_get_one()` or `llama_batch_init()`

## Dependencies

### Internal
- `include/llama.h` — core inference API
- `common/` — argument parsing, sampling, logging, chat templates
- `ggml/` — tensor operations (indirectly via llama.cpp)

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
