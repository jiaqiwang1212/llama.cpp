<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-05-08 | Updated: 2026-05-08 -->

# tools/server/webui

## Purpose
A SvelteKit web application providing the browser-based chat UI for the llama.cpp server. Built with TypeScript, Svelte 5, and shadcn-svelte components. When built (`npm run build`), the output is embedded into the server binary as static resources served at the root path.

## Key Files
| File | Description |
|------|-------------|
| `package.json` | Dependencies and build scripts |
| `svelte.config.js` | SvelteKit configuration |
| `vite.config.ts` | Vite bundler configuration |
| `tsconfig.json` | TypeScript configuration |
| `playwright.config.ts` | End-to-end test configuration |
| `eslint.config.js` | Linting rules |
| `components.json` | shadcn-svelte component registry config |
| `README.md` | Development setup and build instructions |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `src/routes/` | SvelteKit pages: `(chat)/` main chat UI, `settings/`, `mcp-servers/` |
| `src/lib/` | Application logic organized by concern (see below) |
| `src/lib/actions/` | Svelte action directives |
| `src/lib/components/` | Reusable UI components |
| `src/lib/constants/` | Application-wide constants |
| `src/lib/contexts/` | Svelte context providers |
| `src/lib/enums/` | TypeScript enums |
| `src/lib/hooks/` | Custom Svelte hooks/runes |
| `src/lib/services/` | API client services (communicates with the llama.cpp server HTTP API) |
| `src/lib/stores/` | Svelte stores for global state |
| `src/lib/types/` | TypeScript type definitions |
| `src/lib/utils/` | Utility functions |
| `src/styles/` | Global CSS and Tailwind configuration |
| `tests/unit/` | Vitest unit tests |
| `tests/e2e/` | Playwright end-to-end tests |
| `tests/stories/` | Storybook component stories |
| `tests/client/` | API client tests |
| `static/` | Static assets (favicon, icons) |
| `docs/` | Web UI architecture and flow documentation |
| `scripts/` | Build helper scripts |

## For AI Agents

### Working In This Directory
- Run `npm install` before development; use `npm run dev` for the dev server
- The webui communicates with the llama.cpp server via its REST API — keep API calls in `src/lib/services/`
- Components use Svelte 5 runes (`$state`, `$derived`, `$effect`) — not the older Svelte 4 reactive syntax
- UI components are from shadcn-svelte; add new ones with `npx shadcn-svelte add <component>`
- When built with `LLAMA_BUILD_WEBUI=ON`, the CMake build runs `npm run build` and embeds the output
- Do not commit `node_modules/` or the `build/` directory

### Testing Requirements
```bash
cd tools/server/webui
npm run test          # unit tests (vitest)
npm run test:e2e      # e2e tests (playwright, requires running server)
```

### Common Patterns
- API calls go through service classes in `src/lib/services/`
- Global state lives in Svelte stores in `src/lib/stores/`
- New routes are added as `src/routes/<path>/+page.svelte`

## Dependencies

### Internal
- Communicates with `tools/server/` via HTTP REST API

### External
- SvelteKit, Svelte 5, TypeScript, Vite
- shadcn-svelte (UI components), Tailwind CSS
- Playwright (e2e tests), Vitest (unit tests)

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
