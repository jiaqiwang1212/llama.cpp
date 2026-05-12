<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# grammars

## Purpose
GBNF (GGML BNF) grammar files for constrained text generation. GBNF is llama.cpp's grammar format for restricting model output to valid structures. These files are used with `--grammar-file` in CLI tools or via the server's grammar endpoint.

## Key Files
| File | Description |
|------|-------------|
| `json.gbnf` | Constrains output to valid JSON objects |
| `json_arr.gbnf` | Constrains output to valid JSON arrays |
| `arithmetic.gbnf` | Constrains output to arithmetic expressions |
| `chess.gbnf` | Constrains output to valid chess moves (algebraic notation) |
| `c.gbnf` | Constrains output to C-like expressions |
| `english.gbnf` | Constrains output to basic English sentences |
| `japanese.gbnf` | Constrains output to Japanese text patterns |
| `list.gbnf` | Constrains output to bulleted lists |
| `README.md` | GBNF format documentation and examples |

## For AI Agents

### Working In This Directory
- GBNF syntax: rules defined as `name ::= expression`, root rule is `root`
- Character classes, repetition (`*`, `+`, `?`), alternation (`|`), and sequences are supported
- Test grammar files with `llama-cli --grammar-file grammars/<file>.gbnf`
- For programmatic JSON Schema → GBNF conversion, see `common/json-schema-to-grammar.cpp`
- The `tests/test-grammar-parser.cpp` and `test-gbnf-validator.cpp` tests validate grammar syntax

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
