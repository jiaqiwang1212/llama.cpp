# llama.cpp Source Code Architecture

This document provides an overview of the `src/` directory structure and key components for developers working on llama.cpp. For general contribution guidelines, see the project-root [AGENTS.md](../AGENTS.md).

---

## Directory Structure

```
src/
├── llama.*.{cpp,h}       # Core library public API and implementation
├── llama-*.{cpp,h}       # Modular subsystems (model, context, graph, etc.)
├── ggml-*.{cpp,h}        # GGML tensor library bindings
├── gguf.{cpp,h}          # GGUF format parsing and serialization
├── models/               # Model architecture implementations (130+ model types)
└── unicode.{cpp,h}       # Unicode handling utilities
```

---

## Core Components

### 1. Model System (`llama-model.*`)

**Purpose**: Loads, manages, and validates LLM model files in GGUF format.

**Key Responsibilities**:
- Loading GGUF files with metadata validation
- Extracting model hyperparameters (dimensions, layer counts, attention types)
- Managing vocabulary and tokenization
- Storing model weights in optimized memory layouts

**Key Classes/Structs**:
- `struct llama_model` - Represents a loaded LLM model
- `struct llama_hparams` - Model hyperparameters (n_embd, n_layer, etc.)
- `struct llama_vocab` - Tokenizer vocabulary and encoding/decoding

**Model Loader** (`llama-model-loader.*`):
- Handles GGUF file I/O and tensor loading
- Validates model format and metadata
- Maps model weights to appropriate backend memory

### 2. Context System (`llama-context.*`)

**Purpose**: Manages inference state, memory allocation, and computation scheduling.

**Key Responsibilities**:
- Allocating and managing KV cache (key-value cache for attention)
- Scheduling GPU/CPU computation via GGML backend scheduler
- Managing batch processing and sequence IDs
- Tracking context state (position, tokens processed, etc.)

**Key Classes/Structs**:
- `struct llama_context` - Inference state container
- `struct llama_cparams` - Context parameters (batch size, n_ctx, etc.)
- `llama_memory_buffers` - Multi-backend memory storage

**Memory Management**:
- KV cache allocated at context creation time
- Supports hybrid inference (CPU + GPU with partial offloading)
- Optimized memory pooling for efficient allocation

### 3. Computation Graph (`llama-graph.*`)

**Purpose**: Builds and optimizes computation graphs for inference.

**Key Responsibilities**:
- Constructing forward pass computation graphs
- Graph optimization and backend scheduling
- Handling different inference modes (prompt processing vs. token generation)
- Supporting multimodal inputs and special operations

**Key Concepts**:
- Graphs are rebuilt per inference batch
- Backend scheduler optimizes tensor placement and execution order
- Supports split layer offloading for hybrid inference

### 4. KV Cache (`llama-kv-cache.*`)

**Purpose**: Manages key-value cache for attention layers to reduce recomputation.

**Key Responsibilities**:
- Allocating structured cache memory
- Efficiently storing/retrieving attention keys and values
- Supporting sequence slots for batched inference
- Handling cache reuse and recycling

**Key Concepts**:
- KV cache is one of the largest memory consumers
- Organized by layer and sequence for fast access
- Supports multiple concurrent sequences via slot management

**Memory Variants** (`llama-memory-*.cpp`):
- `llama-memory.cpp` - Default dense cache layout
- `llama-memory-hybrid.cpp` - Balanced on-device/offloaded cache
- `llama-memory-recurrent.cpp` - Compact storage for recurrent models
- `llama-memory-hybrid-iswa.cpp` - Custom layout for ISWA attention

### 5. Architecture System (`llama-arch.*`)

**Purpose**: Defines and implements model-specific computation logic.

**Key Responsibilities**:
- Graph building for different model families (LLaMA, Mistral, etc.)
- Layer implementation (attention, FFN, layer norm variants)
- Model-specific configurations and quirks
- Supporting 130+ distinct model architectures

**Key Structures**:
- `struct llama_arch` - Defines how a model family computes
- `llama_build_ff_*` - Feed-forward layer builders
- `llama_build_attn_*` - Attention mechanism builders
- Architecture registration via model detection

### 6. Sampler System (`llama-sampler.*`)

**Purpose**: Token sampling and generation control.

**Key Responsibilities**:
- Implementing multiple sampling strategies (greedy, top-k, nucleus, etc.)
- Logit processing and temperature scaling
- Grammar-guided sampling constraints
- Beam search and candidate selection

**Key Concepts**:
- Sampler chains allow composable sampling logic
- Each sampler stage can accept/reject candidates
- Supports deterministic and probabilistic modes

### 7. Grammar System (`llama-grammar.*`)

**Purpose**: Constrained generation using PEG grammars.

**Key Responsibilities**:
- Parsing PEG grammar specifications
- Evaluating which tokens satisfy grammar constraints
- Pruning invalid tokens before sampling
- Efficient grammar state tracking across sequences

**Key Use Cases**:
- JSON-only generation
- Structured output (CSV, YAML, etc.)
- Domain-specific formats

### 8. Chat System (`llama-chat.*`)

**Purpose**: High-level chat completion API.

**Key Responsibilities**:
- Formatting messages into prompt templates
- Applying model-specific chat templates (Jinja2-based)
- Managing conversation history
- Automatic prompt caching for efficiency

**Integration Points**:
- Uses `llama-vocab` for tokenization
- Leverages context for state management
- Applies sampler configurations

### 9. Batch Management (`llama-batch.*`)

**Purpose**: Efficient batch processing of multiple sequences.

**Key Responsibilities**:
- Tracking tokens and their metadata across sequences
- Managing sequence IDs and positions
- Logits output organization
- Batch iteration and state updates

**Key Classes**:
- `struct llama_batch` - Token batch container
- `struct llama_ubatch` - Unified batch for graph execution
- `llama_batch_allocr` - Batch memory allocation manager

### 10. Vocabulary & Tokenization (`llama-vocab.*`)

**Purpose**: Token encoding/decoding and special token handling.

**Key Responsibilities**:
- Loading vocabulary from GGUF metadata
- Encoding text to token IDs
- Decoding token IDs back to text
- Handling special tokens (BOS, EOS, padding, etc.)
- Multi-language support and normalization

**Key Methods**:
- `llama_tokenize()` - Text to token IDs
- `llama_detokenize()` - Token IDs to text
- `llama_token_get_type()` - Classify token type

### 11. LoRA Adapters (`llama-adapter.*`)

**Purpose**: Load and apply LoRA (Low-Rank Adaptation) weight modifications.

**Key Responsibilities**:
- Parsing LoRA GGUF metadata
- Computing low-rank weight updates
- Applying adapters during inference
- Managing multiple concurrent adapters

**Key Concepts**:
- LoRA weights stored as low-rank decomposition (A + B matrices)
- Applied as linear modifications to model weights
- Multiple adapters can be combined with scaling factors

### 12. Model Saving (`llama-model-saver.*`)

**Purpose**: Export and save model state.

**Key Responsibilities**:
- Serializing model weights to GGUF format
- Saving quantized/fine-tuned models
- Metadata preservation during export

---

## Model Architectures (`src/models/`)

This directory contains model-specific implementations. Each file (e.g., `llama.cpp`, `mistral.cpp`) implements:

1. **Architecture detection** - Identifying model type from GGUF metadata
2. **Graph building** - Constructing inference computation graph
3. **Layer implementation** - Model-specific attention, normalization, etc.
4. **Parameter loading** - Extracting weights from GGUF file

### Model Types Supported (130+ total)

**Base Models**:
- LLaMA (all versions 1-3)
- Mistral / Mixtral
- Qwen / Qwen2
- Yi
- Falcon
- Gemma / Gemma2
- Phi
- DBRX
- Jamba

**Specialized Models**:
- BERT (encoder-only)
- Vision models (LLaVA, Flamingo)
- Code models (StarCoder, DeepSeek)
- Math models (Numina)

**Emerging/Experimental**:
- BitNet (1-bit quantization)
- RWKVv7 (recurrent memory)
- Mamba (alternative attention)
- MoE variants (AfMoE, BailingMoE)

### Adding a New Model

1. **Create `src/models/new_model.cpp`** with:
   - Architecture detection function
   - Graph building function
   - Layer implementations

2. **Register in `llama-arch.cpp`**:
   - Add to `KNOWN_MODELS` array
   - Implement detection logic

3. **Test locally**:
   ```bash
   ./llama-cli -m <your_model.gguf> -p "test prompt"
   ```

4. **Verify with examples**:
   - Run perplexity test
   - Check inference speed with llama-bench

See [docs/development/HOWTO-add-model.md](../docs/development/HOWTO-add-model.md) for detailed instructions.

---

## Utility Modules

### Unicode Support (`unicode.*`)

Handles UTF-8 encoding, decoding, and character classification.
- Used by tokenizers for multi-language support
- Provides string normalization utilities

### Extensions (`llama-ext.h`)

Platform-specific extensions and macros:
- Thread safety annotations
- Compiler-specific pragmas
- Compatibility layers

### Memory Mapping (`llama-mmap.*`)

Efficient file I/O for large GGUF files.
- Memory-mapped file access reduces memory footprint
- Platform-specific implementations (POSIX vs. Windows)

### Quantization (`llama-quant.*`)

Quantized data type implementations.
- Q4_0, Q4_1, Q5_K_M, Q6_K, etc.
- Fast dequantization kernels for inference

---

## GGML Integration

The `src/` directory integrates with the GGML tensor library:

- **ggml.h / ggml.cpp** - Core tensor operations and backend abstraction
- **ggml-backend.h** - Backend plugin system (CPU, CUDA, Metal, Vulkan, etc.)
- **ggml-opt.h** - Optimization utilities
- **gguf.h/cpp** - GGUF format definition and I/O

GGML handles:
- Tensor allocation and scheduling
- Backend-agnostic computation graphs
- Quantization and dequantization ops

llama.cpp uses GGML to:
- Define inference graphs
- Schedule computation across backends
- Access quantized weight operations

---

## Key Data Structures

### Token & Sequence Management

```c
// A token in the context
struct llama_token {
    llama_token_type type;
    int32_t id;
    float logit;
};

// A batch of tokens for inference
struct llama_batch {
    int32_t     n_tokens;
    llama_token * token;
    llama_pos   * pos;
    int32_t     * seq_id;
    llama_pos   * logits;
};

// Slot for sequence in KV cache
struct llama_kv_cell {
    llama_pos pos;      // Position in sequence
    int32_t seq_id;     // Sequence this belongs to
    uint8_t has_delta;  // Has been written
};
```

### Context Parameters

```c
struct llama_context_params {
    uint32_t n_ctx;        // Context size (max tokens)
    uint32_t n_batch;      // Processing batch size
    uint32_t n_threads;    // CPU threads
    int n_gpu_layers;      // Layers to offload to GPU
    // ... 20+ more parameters
};
```

---

## Development Workflow

### Building llama.cpp

```bash
cd /path/to/llama.cpp
cmake -B build
cmake --build build --config Release
```

### Running Tests

```bash
# Build tests
cmake --build build --target test

# Run specific test
./build/bin/test-backend-ops
```

### Profiling & Debugging

```bash
# Profiling with llama-bench
./llama-bench -m model.gguf

# Perplexity evaluation
./llama-perplexity -m model.gguf --test-file data.txt

# Verbose inference
GGML_LOG_LEVEL=debug ./llama-cli -m model.gguf -p "test"
```

---

## Common Extension Points

### Adding a New Backend

1. Implement GGML backend interface (`ggml-backend.h`)
2. Register via `ggml_backend_register()`
3. Test with existing models

### Optimizing a Layer

1. Locate in `src/models/*.cpp` or `llama-arch.cpp`
2. Replace `ggml_*()` call with custom kernel
3. Benchmark with `llama-bench`

### Extending Grammar Support

1. Modify `llama-grammar.cpp` for new constraints
2. Update grammar parser if needed
3. Add test cases with sample grammars

### Adding Model-Specific Features

1. Check if model needs special handling (attention variant, etc.)
2. Add to model's architecture file in `src/models/`
3. Test across different quantizations (Q4_K_M, FP16, etc.)

---

## Performance Considerations

### Memory

- **Model weights**: Depends on quantization (7B model ≈ 3.5-7GB)
- **KV cache**: ~2 * n_ctx * n_layer * hidden_size * bytes_per_token
- **Batch processing**: Multiple sequences share cache slots

### Speed

- **Prefill (prompt)**: Throughput-bound, benefits from large batch
- **Decode (generation)**: Memory-bandwidth limited
- **GPU offloading**: Significant speedup when VRAM available

### Optimization Tips

1. Use largest `n_batch` that fits in VRAM
2. Profile with `llama-bench` to find sweet spot
3. Enable flash attention for newer GPUs
4. Quantize models (Q4_K_M is quality/speed balance)

---

## Common Issues & Debugging

### Model Not Recognized

Check GGUF metadata:
```bash
python3 -c "import gguf; model = gguf.GGUFReader('model.gguf'); print(model.fields.keys())"
```

### Incorrect Output

1. Verify tokenizer matches model type
2. Check chat template in GGUF metadata
3. Compare with reference implementation

### Out of Memory

1. Reduce `n_ctx`
2. Enable GPU offloading (`-ngl`)
3. Use smaller quantization (Q3_K_S)

### Slow Inference

1. Run `llama-bench` to check expected speed
2. Enable GPU layers with `-ngl`
3. Increase batch size if memory allows

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `llama.h` | Public C API |
| `llama-impl.h` | Internal utilities and macros |
| `llama-model.{cpp,h}` | Model loading and management |
| `llama-context.{cpp,h}` | Inference context state |
| `llama-arch.cpp` | Model architecture registry |
| `llama-graph.{cpp,h}` | Computation graph building |
| `llama-vocab.{cpp,h}` | Tokenization |
| `llama-kv-cache.{cpp,h}` | Key-value cache management |
| `llama-sampler.{cpp,h}` | Sampling and generation |
| `llama-grammar.{cpp,h}` | Constrained generation |
| `src/models/*.cpp` | Model-specific implementations |

---

## Contributing

Before implementing changes:

1. **Understand the existing design**: Read relevant header files and architecture docs
2. **Test thoroughly**: Add test cases, verify across multiple models
3. **Benchmark**: Use `llama-bench` and `llama-perplexity` before/after
4. **Document**: Add comments explaining non-obvious logic
5. **Review policy**: See project-root [AGENTS.md](../AGENTS.md) for contribution requirements

For major changes (new backend, model family, etc.), consider opening an issue first to discuss approach.

---

## Resources

- **GGML Repository**: https://github.com/ggml-org/ggml
- **Model Support**: [docs/development/HOWTO-add-model.md](../docs/development/HOWTO-add-model.md)
- **Building**: [docs/build.md](../docs/build.md)
- **API Changelog**: [README.md](../README.md#recent-api-changes)
- **PEG Grammar Reference**: [docs/development/parsing.md](../docs/development/parsing.md)
- **Auto Parser**: [docs/autoparser.md](../docs/autoparser.md)
