<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# gguf-py/gguf

## Purpose
The main Python package source for `gguf`. Provides reading and writing of GGUF files, tensor quantization utilities, vocabulary handling, and model metadata management. Used by the conversion scripts at the repository root to produce GGUF files from HuggingFace checkpoints.

## Key Files
| File | Description |
|------|-------------|
| `__init__.py` | Package exports: imports all public symbols |
| `gguf_writer.py` | `GGUFWriter`: builds and writes GGUF files incrementally |
| `gguf_reader.py` | `GGUFReader`: reads and inspects existing GGUF files |
| `gguf.py` | High-level convenience API |
| `constants.py` | GGUF format constants, tensor type enums, metadata key names — must match `ggml/include/ggml.h` |
| `tensor_mapping.py` | Maps HuggingFace tensor names to GGUF tensor names per architecture |
| `metadata.py` | Model metadata extraction from HuggingFace model configs |
| `vocab.py` | Vocabulary/tokenizer extraction and serialization |
| `quants.py` | Python-side quantization (Q8_0, Q4_0, etc.) for small tensors |
| `lazy.py` | Lazy tensor loading for memory-efficient conversion of large models |
| `utility.py` | Shared utilities (data type helpers, alignment, etc.) |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `scripts/` | CLI entry points (`gguf-dump`, `gguf-convert-endian`, etc.) |

## For AI Agents

### Working In This Directory
- `constants.py` values must stay in sync with `ggml/include/ggml.h` and `ggml/src/gguf.cpp`
- `tensor_mapping.py` needs updating when adding a new model architecture to both llama.cpp and the Python converter
- `GGUFWriter` writes metadata key-value pairs before tensors; the order matters for some readers
- Test changes with `convert_hf_to_gguf.py` on a small model to verify end-to-end conversion

### Testing Requirements
```bash
cd gguf-py && uv run pytest tests/
```

### Common Patterns
- Conversion scripts instantiate `GGUFWriter`, write metadata via `add_*()` methods, then write tensors
- `GGUFReader` provides random access to tensors by name; useful for inspection scripts
- `lazy.py` wraps tensors so they're only loaded from disk when accessed — critical for large models

## Dependencies

### External
- `numpy` — tensor data handling
- `sentencepiece` (optional) — SPM tokenizer extraction
- `tiktoken` (optional) — BPE tokenizer extraction

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
