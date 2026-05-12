<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# common

## Purpose
Shared utilities and helpers used across examples, tools, and tests. This library (`llama-common`) provides CLI argument parsing, high-level sampling wrappers, chat template handling, structured output (grammar/JSON Schema), speculative decoding helpers, logging, console I/O, model downloading, and the PEG parser and Jinja2 engine used for chat template processing.

## Key Files
| File | Description |
|------|-------------|
| `common.cpp/h` | Core helpers: `common_params`, model/context initialization from CLI args, token/piece utilities |
| `arg.cpp/h` | CLI argument parsing framework shared by all tools (`common_params_parse`) |
| `chat.cpp/h` | Chat message formatting: applies chat templates to message arrays |
| `chat-peg-parser.cpp/h` | PEG-based parser for model chat templates |
| `chat-auto-parser.h` | Auto-detection interface for model-specific chat template features |
| `chat-auto-parser-helpers.cpp/h` | Helpers for the auto-parser |
| `chat-auto-parser-generator.cpp` | Generates auto-parser rules from template analysis |
| `chat-diff-analyzer.cpp` | Compares chat template outputs to detect model-specific variations |
| `sampling.cpp/h` | High-level sampling: `common_sampler` wrapping `llama_sampler` chain |
| `speculative.cpp/h` | Speculative decoding helpers (draft model management) |
| `log.cpp/h` | Logging framework with level control and structured output |
| `console.cpp/h` | Terminal/ANSI color utilities |
| `download.cpp/h` | HuggingFace model download via HTTP |
| `hf-cache.cpp/h` | HuggingFace local cache management |
| `json-partial.cpp/h` | Streaming-safe partial JSON parser |
| `json-schema-to-grammar.cpp/h` | Converts JSON Schema definitions to GBNF grammars |
| `peg-parser.cpp/h` | PEG (Parsing Expression Grammar) parser engine |
| `regex-partial.cpp/h` | Streaming-safe partial regex matcher |
| `ngram-cache/map/mod.cpp/h` | N-gram cache for lookup/speculative decoding |
| `reasoning-budget.cpp/h` | Reasoning budget management for thinking-capable models |
| `preset.cpp/h` | Named preset configuration system |
| `llguidance.cpp` | llguidance structured output integration |
| `base64.hpp` | Base64 encode/decode (header-only) |
| `http.h` | HTTP client utilities (header-only) |
| `build-info.cpp.in / build-info.h` | Compile-time build metadata (version, commit hash) |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `jinja/` | Jinja2 template engine implementation (see `jinja/AGENTS.md`) |

## For AI Agents

### Working In This Directory
- All tools and examples link against `llama-common`; changes here affect the entire codebase
- `common_params` is the central parameter struct — adding new CLI flags means extending it in `arg.cpp` and `common.h`
- The PEG parser (`peg-parser.cpp/h`) is used by the chat template system; see `docs/development/parsing.md`
- The auto-parser (`chat-auto-parser*.cpp/h`) generates parsers from chat templates automatically; see `docs/autoparser.md`
- `json-schema-to-grammar` is tested extensively in `tests/test-json-schema-to-grammar.cpp`

### Testing Requirements
- Grammar/schema tests: `make test-json-schema-to-grammar`, `make test-grammar-parser`
- PEG parser tests: `make test-peg-parser`, `make test-chat-peg-parser`
- Chat template tests: `make test-chat-template`, `make test-chat-auto-parser`
- Sampling tests: `make test-sampling`

### Common Patterns
- Use `common_params_parse(argc, argv, params)` to initialize `common_params` in any tool
- Use `common_init_from_params(params)` to create model+context from parsed params
- Use `common_sampler_init(model, params.sampling)` for the standard sampling chain
- All logging goes through `common_log_*()` functions, never `printf` or `std::cout`

## Dependencies

### Internal
- `include/llama.h` — public API
- `src/` — implementation details (via `llama-impl.h`)

### External
- `nlohmann/json` (vendor) — JSON parsing for structured output
- `llguidance` (optional) — structured output via llguidance library

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
