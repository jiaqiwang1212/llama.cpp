<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# tools/server

## Purpose
The llama.cpp HTTP inference server. Provides an OpenAI-compatible REST API for text completion, chat completion, embeddings, tokenization, and multimodal inference. Includes a built-in web UI. This is the primary production deployment path for llama.cpp. Read `README.md` and `README-dev.md` before making changes.

## Key Files
| File | Description |
|------|-------------|
| `server.cpp` | Entry point: argument parsing, server initialization, graceful shutdown |
| `server-context.cpp/h` | `llama_server_context`: holds model, contexts, and server-wide state |
| `server-http.cpp/h` | HTTP routing and request/response handling (via cpp-httplib) |
| `server-task.cpp/h` | Task abstraction: represents a single inference request in the queue |
| `server-queue.cpp/h` | Request queue and scheduling (FIFO, continuous batching) |
| `server-models.cpp/h` | Model management: loading, metadata, slot allocation |
| `server-chat.cpp/h` | Chat completion endpoint logic and template application |
| `server-tools.cpp/h` | Tool/function calling support |
| `server-common.cpp/h` | Shared utilities (JSON helpers, param conversion) |
| `server-cors-proxy.h` | CORS headers for cross-origin browser requests |
| `CMakeLists.txt` | Build config; optionally embeds webui with `LLAMA_BUILD_WEBUI` |
| `README.md` | User documentation: API reference, endpoints, curl examples |
| `README-dev.md` | Developer documentation: architecture, slot system, adding features |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `webui/` | SvelteKit web UI bundled into the server binary |
| `tests/` | Server integration test suite |
| `bench/` | Server-specific benchmarking scripts |
| `public/` | Static assets served by the HTTP server |

## For AI Agents

### Working In This Directory
- **Read `README-dev.md` first** — it defines the server's scope, architecture, and slot system
- New API endpoints must be OpenAI-compatible where possible; check the existing `/v1/chat/completions` implementation as a model
- The slot system (in `server-context`) manages concurrent inference contexts — understand it before modifying scheduling
- The server uses continuous batching; requests from multiple slots are processed together in each `llama_decode()` call
- `LLAMA_BUILD_WEBUI=ON` embeds the built webui into the binary as a static resource

### Testing Requirements
```bash
# Run server integration tests (requires Python deps)
cd tools/server/tests && uv run pytest
# Or via scripts:
python scripts/server-test-model.py
```

### Common Patterns
- All endpoints return JSON; use `nlohmann::json` for serialization
- Request parameters follow OpenAI API naming where applicable (`temperature`, `top_p`, `max_tokens`, etc.)
- Streaming responses use SSE (Server-Sent Events) format with `data: {...}\n\n`
- The `server_task` queue decouples HTTP handlers from the inference loop

## Dependencies

### Internal
- `include/llama.h` — inference API
- `common/` — params, sampling, chat templates
- `vendor/cpp-httplib` — embedded HTTP server

### External
- `nlohmann/json` (vendor) — JSON parsing/serialization

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
