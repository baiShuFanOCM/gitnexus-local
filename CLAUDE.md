# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Last reviewed: 2026-05-07

**Project:** GitNexus — graph-powered code intelligence for AI agents.
Monorepo: CLI/MCP (`gitnexus/`) + Web UI (`gitnexus-web/`) + shared types (`gitnexus-shared/`).

Canonical rules in [AGENTS.md](AGENTS.md); Cursor-specific notes live only there. Architecture details in [ARCHITECTURE.md](ARCHITECTURE.md).

## Development commands

### gitnexus/ (CLI, MCP server, ingestion pipeline)

```bash
cd gitnexus
npm install              # triggers prepare (tsc build) + postinstall (tree-sitter native bindings)
npm run build            # production build
npm test                 # full vitest suite (~2000 tests)
npm run test:unit        # unit only
npm run test:integration # integration (~1850 tests)
npx tsc --noEmit         # typecheck
npx eslint .             # lint (no npm run lint script — use this directly)
npm run dev              # tsx watch mode for CLI development
```

### gitnexus-web/ (React/Vite thin client)

```bash
cd gitnexus-web
npm install
npm test                 # vitest (~200 tests)
npm run test:e2e         # Playwright (requires gitnexus serve + npm run dev)
npx tsc -b --noEmit      # typecheck
npm run dev              # Vite dev server on port 5173
```

### Pre-commit

`.husky/pre-commit` runs formatting (prettier via lint-staged) + typecheck for staged packages. Tests run only in CI.

## Architecture at a glance

- **Ingestion pipeline** — 12-phase DAG (`gitnexus/src/core/ingestion/pipeline-phases/`) that builds a `KnowledgeGraph` from source, then persists to LadybugDB under `.gitnexus/`. Entry: `analyze.ts` → `runFullAnalysis` → `runPipelineFromRepo`.
- **Query layer** — three interfaces to the same LadybugDB backend: MCP stdio (`mcp.ts`), HTTP bridge (`serve.ts` → Express), and CLI direct (`tool.ts`).
- **Language support** — 16 languages via `LanguageProvider` implementations (`languages/`). Shared ingestion code must not name languages — use provider hooks. Two resolution paths coexist: legacy Call-Resolution DAG and the scope-resolution pipeline (RFC #909, for languages in `MIGRATED_LANGUAGES`).
- **Groups** — cross-repo support via `@<groupName>` routing, Contract Bridge, and `contracts.json`.
- **Search** — hybrid BM25 + vector (Snowflake arctic-embed-xs, 384D), merged via Reciprocal Rank Fusion.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full pipeline DAG, scope-resolution pipeline, call-resolution DAG, and schema details.

## Claude Code hooks

Prefer **PreToolUse** hooks for hard gates (e.g. `npm test` before `git_commit`). Adapt hook commands to `gitnexus/` npm scripts.

## Gotchas

- `npm install` in `gitnexus/` needs `python3`, `make`, `g++` for native tree-sitter bindings.
- `tree-sitter-kotlin` and `tree-sitter-swift` are optional — install warnings expected.
- LadybugDB lock: only one writer at a time (MCP vs `analyze`). "database busy" = stop overlapping processes.
- Plain `npx gitnexus analyze` preserves existing embeddings. Use `--embeddings` to generate vectors for new nodes; `--drop-embeddings` to wipe them explicitly.
- LadybugDB file-locking tests may fail in containers (known env issue).

## GitNexus rules

See the `<!-- gitnexus:start --> … <!-- gitnexus:end -->` block in [AGENTS.md](AGENTS.md) for MCP tools, impact analysis rules, and index instructions.

## Reference documentation

- [AGENTS.md](AGENTS.md) — canonical agent rules, scope, GitNexus MCP/tools reference
- [ARCHITECTURE.md](ARCHITECTURE.md) — full architecture, pipeline DAG, resolution pipelines
- [CONTRIBUTING.md](CONTRIBUTING.md) — PR process, conventional commits, CI concurrency conventions
- [GUARDRAILS.md](GUARDRAILS.md) — safety boundaries, non-negotiables, failure patterns (Signs)
- [TESTING.md](TESTING.md) — test structure and commands

## Changelog

| Date | Version | Change |
|------|---------|--------|
| 2026-05-07 | 1.4.0 | Rewrote as genuine Claude Code delta: surfaced dev commands, removed AGENTS.md duplication, added architecture summary. |
| 2026-04-13 | 1.3.0 | Updated GitNexus index stats after DAG refactor. |
| 2026-03-24 | 1.2.0 | Removed duplicated gitnexus:start block and scope table; replaced with pointers to AGENTS.md. |
| 2026-03-23 | 1.1.0 | Updated agent instructions to match AGENTS.md. |
| 2026-03-22 | 1.0.0 | Added structured header and changelog. |
