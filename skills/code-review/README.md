# code-review

Cross-model, two-axis code review (**Standards** + **Spec**) for your local staged/unstaged changes, a git ref, or a GitHub PR. Spawns parallel read-only reviewer sub-agents on a different model family than the coding model, reports both axes side by side without merging or reranking, and then fixes actionable findings in the main agent with verification.

Inspired by Matt Pocock's two-axis `code-review` skill, extended with automatic local/PR scope detection, cross-model sub-agent dispatch, and a main-agent fix-and-verify loop.

## Quick Facts

| Field | Value |
|-------|-------|
| Category | workflow |
| Version | 0.1.0 |
| Platforms | claude-code, copilot-cli, gemini-cli, openai-codex, cursor, mcp |
| License | MIT |

## How to Install

```bash
npx skills add maddhruv/code-review
```

## Usage

```bash
/code-review                       # review all local staged, unstaged, and untracked changes, then fix
/code-review #123                  # review GitHub PR #123
/code-review https://github.com/org/repo/pull/123
/code-review main                  # review changes since main
/code-review --review-only         # report findings without applying fixes
```

## How It Works

1. **Scope detection** — checks PR argument → explicit git ref → all local changes (staged + unstaged + untracked) → branch diff vs base.
2. **Standards & Spec discovery** — gathers repo standards (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CODING_STANDARDS.md`, linter configs) plus Fowler's 12 code smells, and locates the originating spec/issue/PR description.
3. **Cross-model parallel review** — dispatches fresh Standards and Spec sub-agents in parallel on a different model family than the current coding model (e.g., Claude Opus when coding on Gemini, or Gemini/GPT when coding on Claude).
4. **Separate reporting** — presents `## Standards` and `## Spec` side by side without merging or reranking.
5. **Main-agent fix & verify** — applies fixes for actionable findings, skips low-value/out-of-scope judgement calls with reasons, runs lint/tests, and never auto-commits.

## Maintainers

- [@dhruvjainin](https://github.com/dhruvjainin)
