<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# src/models

## Purpose
Per-architecture model graph implementations. Each `.cpp` file implements the `llm_build_*` function(s) for a specific model family, constructing the GGML computation graph for a forward pass. The `models.h` header declares the interface used by `src/llama-model.cpp` to dispatch to the correct architecture implementation.

## Key Files
| File | Description |
|------|-------------|
| `models.h` | Declares the `llm_build_cb` callback type and all `llm_build_*` function signatures |
| `llama.cpp` | LLaMA 1/2/3 architecture (the original and most common) |
| `llama4.cpp` | LLaMA 4 (mixture-of-experts variant) |
| `mistral3.cpp / mistral4.cpp` | Mistral v0.3/0.4 architectures |
| `gemma.cpp / gemma2.cpp / gemma3.cpp / gemma3n.cpp / gemma4.cpp` | Google Gemma family |
| `qwen.cpp / qwen2.cpp / qwen3.cpp / qwen35.cpp` | Alibaba Qwen family |
| `qwen2moe.cpp / qwen3moe.cpp / qwen35moe.cpp` | Qwen MoE variants |
| `qwen2vl.cpp / qwen3vl.cpp / qwen3vlmoe.cpp` | Qwen vision-language variants |
| `deepseek.cpp / deepseek2.cpp` | DeepSeek dense and MoE architectures |
| `phi2.cpp / phi3.cpp / phimoe.cpp` | Microsoft Phi family |
| `gpt2.cpp` | GPT-2 architecture |
| `gptneox.cpp` | GPT-NeoX / Pythia architecture |
| `falcon.cpp / falcon-h1.cpp` | TII Falcon family |
| `mamba.cpp / mamba2.cpp / mamba-base.cpp` | Mamba SSM architecture |
| `rwkv6.cpp / rwkv7.cpp / rwkv6-base.cpp / rwkv7-base.cpp` | RWKV recurrent architecture |
| `bert.cpp / modern-bert.cpp / nomic-bert.cpp` | BERT encoder architectures |
| `t5.cpp / t5encoder.cpp` | T5 encoder-decoder |
| `bloom.cpp` | BLOOM architecture |
| `starcoder.cpp / starcoder2.cpp` | BigCode StarCoder |
| `granite.cpp / granite-moe.cpp / granite-hybrid.cpp` | IBM Granite |
| `nemotron.cpp / nemotron-h.cpp / nemotron-h-moe.cpp` | NVIDIA Nemotron |
| `command-r.cpp` | Cohere Command R |
| `internlm2.cpp` | InternLM2 |
| `minicpm.cpp / minicpm3.cpp` | MiniCPM |
| `plamo.cpp / plamo2.cpp / plamo3.cpp` | PLaMo |
| `chatglm.cpp / glm4.cpp / glm4-moe.cpp / glm-dsa.cpp` | ChatGLM/GLM4 |
| `cohere2.cpp` | Cohere Aya |
| `olmo.cpp / olmo2.cpp / olmoe.cpp` | AllenAI OLMo |
| `wavtokenizer-dec.cpp` | WavTokenizer decoder for TTS |
| `dream.cpp / llada.cpp` | Diffusion language models |

## For AI Agents

### Working In This Directory
- **Read `docs/development/HOWTO-add-model.md`** before adding a new model
- Each file implements the GGML graph for one or more architectures registered in `src/llama-arch.cpp`
- The architecture enum (`LLM_ARCH_*`) and hyperparameter tensors are defined in `src/llama-arch.cpp/h`
- Model graph functions receive `llm_build_context &ctx` and return a `ggml_tensor*` (the output logits)
- Attention, FFN, and normalization follow patterns from existing models — prefer reusing `llm_build_*` helper functions from `src/llama-graph.cpp`
- After adding a new file, register it in `src/CMakeLists.txt` and add the architecture to `src/llama-arch.cpp`

### Common Patterns
- Use `llm_build_norm()`, `llm_build_ffn()`, `llm_build_attn()` helpers from `src/llama-graph.cpp`
- MoE models use `llm_build_moe_ffn()` with expert routing
- Vision models may have a separate encoder graph built in `llm_build_vision_*` functions
- RoPE applied via `ggml_rope_ext()` with model-specific frequency scaling

## Dependencies

### Internal
- `src/llama-graph.cpp/h` — graph building helpers
- `src/llama-arch.cpp/h` — architecture metadata
- `src/llama-model.cpp/h` — dispatches to these implementations
- `ggml/include/ggml.h` — tensor ops

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
