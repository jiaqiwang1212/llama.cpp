<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# gguf-py

## Purpose
A standalone Python package for reading and writing GGUF (GGML Universal Format) files — the binary format used by llama.cpp for model weights. This package is used by the model conversion scripts at the repository root (`convert_hf_to_gguf.py`, `convert_lora_to_gguf.py`) to produce GGUF files from HuggingFace model checkpoints.

## Key Files
| File | Description |
|------|-------------|
| `pyproject.toml` | Package metadata, build config, and dependencies |
| `README.md` | Package usage documentation |
| `LICENSE` | Package license |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `gguf/` | Main Python package source (readers, writers, constants, tensor types) |
| `examples/` | Usage examples for the Python API |
| `tests/` | Package test suite |

## For AI Agents

### Working In This Directory
- This is a standalone installable Python package (`pip install gguf` or `uv add gguf`)
- Changes here affect the conversion scripts at the repo root — always test with `convert_hf_to_gguf.py` after changes
- GGUF format constants must stay in sync with the C++ implementation in `ggml/src/gguf.cpp`
- Version bumps require updating `pyproject.toml`

### Testing Requirements
```bash
cd gguf-py && uv run pytest tests/
```

### Common Patterns
- Use `GGUFWriter` to create GGUF files, `GGUFReader` to inspect them
- Tensor quantization types are defined in `gguf/constants.py` matching `ggml/include/ggml.h`
- The `gguf-dump` CLI tool (installed with the package) can inspect GGUF files

## Dependencies

### External
- `numpy` — tensor data handling
- `sentencepiece` (optional) — tokenizer support
- `tiktoken` (optional) — tokenizer support

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
