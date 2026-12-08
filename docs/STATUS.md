# Status
Last updated: 2026-12-08

## Current focus
Working title **hwfl** remains provisional (rename next). User book is
`manual/`; `docs/` is maintainer internals.

## North star
Language + durable interpreter (library + CLI). See [idea.md](idea.md).

## Done recently
- **llm-simple 0.4.4.0** — dependency `^>=0.4.4.0` from Hackage;
  stream delivery / idle timeout / no-redirect fixes only (no adapter
  changes)
- **llm-simple 0.4.3.0** — dependency `^>=0.4.3.0` from Hackage;
  generate/stream/fs/schema fixes only (no adapter changes)
- **llm-simple 0.4.2.0** — dependency `^>=0.4.2.0` from Hackage;
  generate/catalog/agent/fs fixes only (no adapter changes)
- **llm-simple 0.4.1.0** — dependency `^>=0.4.1.0` from Hackage;
  abort/stream/sandbox behaviour fixes only (no adapter changes)
- **llm-simple 0.4** — dependency `^>=0.4.0.0` from Hackage; new
  `ResponseBlocked` mapped to `OtherProviderError`; dropped
  `ToolLoopExceeded` from the adapter; suite green on Hackage 0.4
- **CI** — GitHub Actions `cabal test` on GHC 9.6 / Ubuntu; mock LLM
  only. macOS runner deferred
- **User manual** — author book under `manual/`

## Blockers
None.

## Next up
1. Freeze or rename **hwfl** (CLI, fence, stdlib qnames, `.hwfl/`)
2. Prefer MCP / stdlib for domain tools (git, terminals, …)

## Deferred
- Git / persistent terminals (MCP first)
- `consolidate = "llm"` + lasting agent `context`
- hwfl as MCP server
- Lab fitness / coding-agent Tier B / Docker `exec.runtime`
- **M-3** / **M-16**; remaining Lows
- Effect polymorphism (`forall e. …`)
- macOS CI runner
