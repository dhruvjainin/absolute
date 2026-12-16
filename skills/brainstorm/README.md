# brainstorm

Focused, repo-aware brainstorming for plans, features, architectures, and ideas. Reads your repository's standing docs and code first (`AGENTS.md`, `GLOSSARY.md`, `DESIGN.md`, ADRs, existing modules), filters out everything obvious or deducible, and walks through only the genuinely non-obvious decisions — one question at a time, with a recommended first option and numbered choices.

Combines design-tree interviewing (inspired by Matt Pocock's `grilling` skill, without relentless over-questioning) with repo-first domain modeling (inspired by Matt Pocock's `domain-modeling` skill).

## Quick Facts

| Field | Value |
|-------|-------|
| Category | workflow |
| Version | 0.1.0 |
| Platforms | claude-code, copilot-cli, gemini-cli, openai-codex, cursor, mcp |
| License | MIT |

## How to Install

```bash
npx skills add maddhruv/brainstorm
```

## Usage

```bash
/brainstorm "Add webhook retries with dead-letter queues"
/brainstorm "Rethink our billing and subscription boundaries"
/brainstorm docs/plans/2026-06-rate-limiter.md
```

## How It Works

1. **Repo & domain discovery** — reads `GLOSSARY-MAP.md` / `GLOSSARY.md`, `AGENTS.md`, `CLAUDE.md`, `DESIGN.md`, `docs/adr/*`, and the relevant source code before asking anything.
2. **Pruned design tree** — maps the decision frontier and drops everything already answered by docs, code, or obvious defaults, keeping only genuine forks, trade-offs, and glossary/code contradictions.
3. **One-by-one questioning** — asks one question per turn in the harness's native choice UI with `(k/n)` progress, `(Recommended)` first, numbered options, `Type your answer` last, and zero pre/post filler text:

```
❓Question (1/3) How should failed webhook deliveries be retried?
1. Exponential backoff with a dead-letter queue after 5 attempts (Recommended)
2. Fixed-interval retries with manual replay
3. Type your answer
```

4. **Shared understanding & domain artifacts** — summarizes settled decisions and repo-deduced defaults, optionally captures crystallized terms in `GLOSSARY.md` or high-bar ADRs in `docs/adr/`, and waits for confirmation before any implementation.

## Maintainers

- [@dhruvjainin](https://github.com/dhruvjainin)
