# CRUSH.md

Build/lint/test
- Prereq: Node LTS, pnpm; PNPM workspaces (packages/*)
- Install: pnpm install
- Build: pnpm -w build | pnpm --filter <pkg> build
- Lint/format: pnpm -w lint | pnpm -w format
- Typecheck: pnpm -w typecheck
- Test: pnpm -w test | watch: pnpm -w test:watch
- Single test: pnpm --filter <pkg> vitest run packages/<pkg>/test/<file>.test.ts -t "name" (or jest if configured)
- E2E/examples: pnpm --filter examples/* dev | test:e2e (if present)

Code style
- Imports: ESM+TS; groups: builtin, external, @crawlee/*, relative; blank lines between
- Style: Prettier; 2-space, semicolons, trailing commas
- Types: strict; prefer unknown; type guards; explicit exports
- Naming: camelCase, PascalCase, UPPER_SNAKE; files kebab-case
- Errors/async: throw with cause; don’t swallow; await I/O; handle rejections
- Testing: deterministic; mock network/fs; avoid flaky timers
- Cursor/Copilot: none upstream; keep ≤30 lines
