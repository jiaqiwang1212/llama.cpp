<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# common/jinja

## Purpose
A C++ implementation of the Jinja2 template engine used to evaluate chat templates embedded in GGUF model files. Model files include Jinja2 templates that define how chat messages are formatted into a prompt string. This engine parses and evaluates those templates without a Python runtime dependency.

## Key Files
| File | Description |
|------|-------------|
| `lexer.cpp/h` | Tokenizes Jinja2 template source into a token stream |
| `parser.cpp/h` | Parses the token stream into an AST |
| `runtime.cpp/h` | Evaluates the AST against a variable context |
| `value.cpp/h` | Jinja2 value types (string, number, bool, list, dict, undefined) |
| `string.cpp/h` | String utilities used by the runtime |
| `caps.cpp/h` | Capability detection for template feature support |
| `utils.h` | Internal utility helpers |
| `README.md` | Documentation for the Jinja2 engine and chat template system |

## For AI Agents

### Working In This Directory
- This implements a subset of Jinja2 sufficient for all known HuggingFace chat templates
- Tests are in `tests/test-jinja.cpp` and `tests/test-chat-template.cpp`
- When a model's chat template uses a Jinja2 feature not yet supported, the fix goes here
- The engine is also exercised via `scripts/jinja/` test scripts
- See `README.md` for the supported Jinja2 feature set

### Testing Requirements
```bash
cmake --build build --target test-jinja && ./build/bin/test-jinja
cmake --build build --target test-chat-template && ./build/bin/test-chat-template
```

### Common Patterns
- Templates are compiled from string → AST once, then evaluated many times with different variable bindings
- Variables passed to templates include `messages` (array), `tools` (optional), `add_generation_prompt` (bool)

## Dependencies

### Internal
- Used by `common/chat.cpp` to apply chat templates from model metadata

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
