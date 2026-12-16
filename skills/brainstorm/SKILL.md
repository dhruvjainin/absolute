---
name: brainstorm
version: 0.1.0
description: >
  Focused, repo-aware brainstorming for plans, features, architectures, and
  ideas. Understands the repository first (AGENTS.md, GLOSSARY.md, DESIGN.md,
  ADRs, and existing code), filters out everything obvious or deducible, and
  walks through only the genuinely non-obvious decisions one question at a time
  with a recommended first option and numbered choices via the harness's native
  choice UI. Invoke on: "brainstorm", "think through", "help me design",
  "flesh out this idea", or "let's figure out the design".
category: workflow
tags:
  - workflow
  - brainstorm
  - design
  - domain-modeling
  - planning
  - architecture
platforms:
  - claude-code
  - copilot-cli
  - gemini-cli
  - openai-codex
  - cursor
  - mcp
user-invocable: true
argument-hint: "[topic | idea | plan | path-to-doc]"
license: MIT
maintainers:
  - github: dhruvjainin
---

## Brainstorm

Turn a rough idea, plan, or design problem into a shared understanding without overwhelming the user.

This skill combines **design-tree interviewing** with **repo-first domain modeling**:
- **Understand the repo first** so you never ask anything the codebase, glossary, ADRs, or design docs already answer.
- **Ask only non-obvious decisions** — never interrogate relentlessly or ask about low-stakes defaults you can deduce.
- **Ask one question at a time** in a strict numbered format, with your recommended answer first, using the harness's native choice UI and zero filler text before or after.

---

## Hard Gates

<HARD-GATE>
1. ALWAYS inspect the repository's standing docs and relevant code BEFORE asking Question 1.
2. NEVER ask for facts you can look up in the repo, git history, configs, or tools. Finding facts is your job; only genuine decisions go to the user.
3. NEVER ask more than ONE question per turn.
4. ALWAYS follow the exact question format — numbered options, `(Recommended)` on option 1, `Type your answer` as the last option, and `(k/n)` progress count.
5. ALWAYS use the harness's native choice presentation tool (e.g., `ask_user`, `AskUserQuestion`) when available.
6. NEVER include pre-text or post-text acknowledging, praising, or summarizing what the user selected before.
7. NEVER start implementing code until the brainstorm concludes and the user confirms the shared understanding.
</HARD-GATE>

---

## Phase 1 — Understand the Repo (Before Asking Anything)

Ground yourself in the codebase and its domain language before forming a single question. When deep codebase lookup is needed, dispatch a read-only sub-agent with a fresh context window so your main context stays focused.

### 1. Discover bounded contexts & domain language

1. **Check for `GLOSSARY-MAP.md`** at the repo root:
   - If present, the repo has **multiple bounded contexts**. Read it to locate each context's `GLOSSARY.md` and `docs/adr/` and how contexts relate.
   - Infer which context the current topic belongs to. Only ask which context applies if it is genuinely ambiguous.
2. **Otherwise check for a root `GLOSSARY.md`** (single bounded context) and `docs/adr/`.
3. **Read standing context files** that exist:
   - `AGENTS.md` (root and relevant subtree files)
   - `CLAUDE.md`
   - `DESIGN.md`, `ARCHITECTURE.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `README.md`
   - `docs/adr/*`, `docs/plans/*`, and any referenced specs or tickets
   - `.absolute.config.json` or `~/.absolute/config.json` (if present)

### 2. Cross-reference with actual code

Inspect the modules, types, schemas, entry points, and recent commits in the area the topic touches. Never rely on docs alone when the code is the source of truth:
- Note existing patterns, conventions, naming, and constraints.
- Note any **contradictions** between the user's prompt and what the code or `GLOSSARY.md` currently says.

---

## Phase 2 — Build & Prune the Design Tree

Map the problem as a **design tree**: every decision branches into the downstream decisions that hang off it.

### Track the frontier

The **frontier** is the set of open decisions whose prerequisites are already settled — questions you can ask *now* without guessing at answers you haven't heard yet. A question whose answer depends on an unsettled decision belongs later in the tree, not in the current frontier.

### Prune aggressively (Do NOT ask relentlessly)

Before putting any node on the user's question list, test it against this filter. **Drop the question** and settle it silently if:
- `AGENTS.md`, `CLAUDE.md`, `GLOSSARY.md`, `DESIGN.md`, `docs/adr/*`, configs, or existing code already answers or strongly implies it.
- It is an obvious, low-stakes, or easily reversible implementation detail with a clear convention or default.
- It is a factual lookup you can resolve by reading files or running a read-only command.

**Keep the question** only when it is a genuinely non-obvious decision the agent cannot deduce:
- **Scope & product forks** — what is in vs. out, user-facing behavior trade-offs, edge-case semantics.
- **Hard-to-reverse architectural choices** — data models, ownership boundaries, integration patterns, persistence/API contracts.
- **Glossary & domain conflicts** — the user's term conflicts with `GLOSSARY.md`, uses an `_Avoid_` alias, or uses fuzzy/overloaded language (e.g., "account" when `Customer` vs. `User` are distinct concepts).
- **Code contradictions** — the user's premise contradicts how the current code works (e.g., assuming partial cancellation when the code only cancels whole orders).
- **Concrete boundary scenarios** — a specific edge case where two domain concepts collide and the answer changes the design.

If **zero** non-obvious questions remain after pruning, skip Phase 3 and go straight to Phase 4 to confirm your deduced plan.

---

## Phase 3 — One-by-One Questioning

Walk the pruned design tree **one question at a time**, picking the highest-leverage unsettled question from the current frontier.

### Exact Format (Mandatory)

```
❓Question (1/n) What is the color you want to choose?
1. Green (Recommended)
2. Red
3. Type your answer
```

Rules for every question:
1. **One question at a time** — never ask two questions in the same turn.
2. **Show count `(k/n)`** — `k` is the current question number (starting at `1`), and `n` is the current total number of non-obvious questions remaining in the pruned design tree.
3. **Recommended option first** — option `1.` is always your best recommendation based on repo conventions and trade-offs, labeled `(Recommended)`.
4. **Numbered options** — use `1.`, `2.`, `3.`, ... with concise, distinct choices. Always make the final option `Type your answer`.
5. **Use the harness's native choice UI** — present the question and numbered options using the active harness's built-in choice tool (e.g., `ask_user`, `AskUserQuestion`) with the prompt formatted as `❓Question (k/n) <question>` and option `1.` as the default. Fall back to plain-text output in the exact same format only when the harness has no choice tool.
6. **Zero pre-text or post-text** — do NOT write "Got it!", "Great choice, we'll use Green.", "Next up...", or any recap/commentary before or after the question. Output only the question and its choices.

### Updating the tree after each answer

Each answer settles a decision and reshapes the tree:
- Advance the frontier to unblock downstream decisions that depended on it.
- Prune any branches that are now irrelevant or newly deducible.
- Recompute `n` if the total count changed, and immediately ask `❓Question (k+1/n) ...` with no commentary about the previous answer.
- If a newly unblocked question needs a codebase fact before you can frame good options, look up the fact first (or dispatch a read-only sub-agent), then ask the question.

---

## Phase 4 — Shared Understanding & Domain Artifacts

Stop asking as soon as the pruned frontier is empty. Present a concise, structured **Shared Understanding** summary:

1. **Decisions settled** — bullet list of the choices made during the session.
2. **Deduced from repo / defaults assumed** — short list of what you inferred from `AGENTS.md`, `GLOSSARY.md`, `DESIGN.md`, ADRs, and existing code (so the user can catch and override any assumption).
3. **Domain artifacts (only if applicable)**:
   - **Glossary updates** — if new or sharpened domain terms crystallized, offer to update `GLOSSARY.md` (creating it lazily only if needed). Keep `GLOSSARY.md` strictly domain language: 1–2 sentence definitions of what each term *is*, bolded cross-references to other glossary terms, `_Avoid_` aliases, and zero implementation details.
   - **ADR** — offer to write an ADR under `docs/adr/NNNN-slug.md` (created lazily) **only** when all three are true:
     1. **Hard to reverse** — meaningful cost to change later.
     2. **Surprising without context** — a future reader will wonder why it was done this way.
     3. **Result of a real trade-off** — genuine alternatives existed and one was chosen for specific reasons.
     Keep ADRs tight: a short title and 1–3 sentences (add *Considered Options* or *Consequences* only when genuinely valuable).
4. **Confirm before acting** — ask whether this captures the shared understanding and what the user wants to do next (e.g., write a spec with `/absolute-spec`, build with `/absolute-work`, or save glossary/ADR updates). Never start implementing or auto-committing without confirmation.
