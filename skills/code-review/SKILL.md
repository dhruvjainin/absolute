---
name: code-review
version: 0.1.0
description: >
  Cross-model, two-axis code review (Standards + Spec) for local staged/unstaged
  changes, a git ref, or a GitHub PR. Spawns parallel read-only reviewer
  sub-agents on a different model family than the current coding model, reports
  both axes side by side without merging or reranking, and then has the main
  agent fix actionable findings and verify tests stay green. Invoke on: "review",
  "code review", "review my changes", "review this PR", "review #123",
  "cross-model review", or "second opinion".
category: workflow
tags:
  - workflow
  - code-review
  - cross-model
  - standards
  - spec
  - quality
platforms:
  - claude-code
  - copilot-cli
  - gemini-cli
  - openai-codex
  - cursor
  - mcp
user-invocable: true
argument-hint: "[pr-number-or-url | git-ref | --review-only]"
license: MIT
maintainers:
  - github: maddhruv
---

> Start your first response with the magnifying glass emoji.

## Code Review

Two-axis, cross-model review followed by a main-agent fix pass:

- **Standards**: does the code conform to this repo's documented coding standards and avoid Fowler code smells?
- **Spec**: does the code faithfully implement the originating issue / PR / spec?

Both axes run as **parallel sub-agents** in fresh context windows on a **different model** than the one currently coding, so they neither share the coding model's blind spots nor pollute each other's context. This skill aggregates their findings side by side, then applies fixes in the main agent and verifies the build/tests.

---

## Hard Gates

<HARD-GATE>
1. NEVER review an empty diff. Confirm the target resolves and has changes before spawning sub-agents.
2. ALWAYS pick a different model family (cross-vendor when available in the harness) for the reviewer sub-agents than the current coding model.
3. ALWAYS run Standards and Spec as separate, parallel sub-agents in fresh context windows (skip Spec only when no spec exists).
4. NEVER merge or rerank findings across the Standards and Spec axes in the review report.
5. NEVER switch git branches or mutate a working tree silently when reviewing a remote PR that is not checked out locally — report findings and ask before checking out.
6. NEVER auto-commit or push. Apply fixes, verify tests/lint, and report.
</HARD-GATE>

---

## Process

### 1. Resolve the review scope

Determine what to review, in this priority order (also check for `--review-only` / "don't fix" if the user only wants findings):

1. **GitHub PR** — if the user passed a PR number (`#123`, `123`), `owner/repo#123`, or PR URL (`https://github.com/.../pull/123`):
   - Fetch metadata and commits:
     `gh pr view <ref> --json number,title,body,baseRefName,headRefName,baseRefOid,headRefOid,commits,files,url`
   - Fetch the diff: `gh pr diff <ref>`
   - Check if the local checkout is currently on the PR's head branch (`git branch --show-current`). Record `pr_checked_out: true | false`.

2. **Explicit git ref / fixed point** — if the user passed a commit SHA, branch, tag, `main`, `HEAD~5`, etc.:
   - Confirm it resolves: `git rev-parse <fixed-point>`. Fail here if invalid.
   - Diff: `git diff --merge-base <fixed-point>` plus untracked files (`git ls-files --others --exclude-standard`).
   - Commits: `git log <fixed-point>..HEAD --oneline`.

3. **Default: all local changes** — when no target is given:
   - Inspect staged, unstaged, and untracked changes together:
     - `git status --short`
     - `git diff HEAD` (if `HEAD` exists; otherwise `git diff --cached` + `git diff`)
     - Untracked files: `git ls-files --others --exclude-standard`
   - If the working tree has no staged, unstaged, or untracked changes, check whether the current branch is ahead of its base branch (`origin/main`, `main`, or `master`). If so, use `git diff --merge-base <base>` and `git log <base>..HEAD --oneline`, and tell the user which range you selected.
   - If the diff is still empty, stop and report that there are no changes to review.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. **PR description & linked issues** (when reviewing a PR) or **issue references in commit messages** (`#123`, `Closes #45`, GitLab `!67`, etc.) — fetch via `gh issue view` or the repo's tracker CLI.
2. **A spec path or URL** the user passed as an argument.
3. **A repo spec file** under `docs/`, `docs/plans/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. **If nothing is found**:
   - When reviewing a branch or PR, ask the user where the spec is. If they say there isn't one, skip the **Spec** sub-agent and note `"no spec available"` in the final report.
   - When reviewing ad-hoc local unstaged/staged edits with no issue reference or matching spec file, note `"no spec available"` and run the **Standards** sub-agent without blocking on a prompt (unless the user explicitly asked for a spec check).

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written (`AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `.editorconfig`, lint/type configs, and any subtree `AGENTS.md` files covering touched directories). When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it **must** be on the list.

If `.absolute.config.json` or `~/.absolute/config.json` exists, read it for test/lint commands and project conventions.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (*Refactoring*, ch. 3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Select a cross-family reviewer model

Never review with the same model that wrote the code. Inspect the sub-agent tool's available `model` options in the active harness and pick the strongest available model from a **different vendor/family**:

| Current (coding) model family | First-choice reviewer family | Fallback reviewer family |
|---|---|---|
| **Google Gemini** (e.g. `gemini-4-neon`, `gemini-4-hydrogen`) | **Anthropic Claude Opus** (e.g. `claude-opus-5.5` / latest Opus) | **OpenAI GPT/Codex** (e.g. `gpt-6.2-sol`, `gpt-5.3-codex`) |
| **Anthropic Claude** (e.g. `claude-opus-5.5`, `claude-sonnet-5.5`) | **Google Gemini** (e.g. `gemini-4-neon`) | **OpenAI GPT/Codex** (e.g. `gpt-6.2-sol`, `gpt-5.3-codex`) |
| **OpenAI GPT / Codex** (e.g. `gpt-6.2-sol`, `gpt-5.3-codex`) | **Anthropic Claude Opus** (e.g. `claude-opus-5.5` / latest Opus) | **Google Gemini** (e.g. `gemini-4-neon`) |
| **xAI Grok / other** | **Anthropic Claude Opus** (e.g. `claude-opus-5.5` / latest Opus) | **Google Gemini** (e.g. `gemini-4-neon`) |

Harness rules:
- **Exact ID**: always pass an exact valid model ID from the active harness's sub-agent `model` enum (do not invent IDs).
- **Single-vendor harness** (e.g. Claude Code with only Claude models available): choose a different model tier than the main session (e.g. `opus` if coding on `sonnet`, or `sonnet` if coding on `opus`) and note the single-vendor constraint in the report.
- **No model override parameter**: still dispatch fresh read-only sub-agents and note that the harness does not support sub-agent model overrides.
- **Explicit user override**: if the user asks for a specific reviewer model (e.g. "review with opus" or "review with gpt"), use that model.

### 5. Spawn both sub-agents in parallel

Issue both sub-agent calls together in a single turn (read-only / review agent type where available, passing the chosen cross-family `model`) so they run in parallel with fresh context windows.

**Standards sub-agent prompt** must include:
- The exact diff commands (or PR diff command + untracked file list) and the commit list.
- The list of standards-source files found in step 3, **plus the full smell baseline from step 3 pasted verbatim** (the sub-agent has no other access to it).
- The brief:
  > "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** must include:
- The exact diff commands (or PR diff command + untracked file list) and the commit list.
- The path or fetched contents of the spec (PR body + linked issue + spec doc).
- The brief:
  > "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

If no spec was found in step 2, skip the Spec sub-agent and note `"no spec available"` under `## Spec`.

### 6. Aggregate the review

State the scope and models used at the top:
`Scope: <local changes | ref | PR #N> · Main model: <current> · Reviewer model: <chosen>`

Present the two reports under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate (see *Why two axes*).

End the review section with a one-line summary: total findings per axis, and the worst issue *within each axis* (if any). Don't pick a single winner across axes.

### 7. Fix actionable findings (Main Agent)

Unless the user passed `--review-only` (or asked for feedback only), the **main agent** now resolves the review feedback:

- **Remote PR not checked out locally**: stop after step 6 and ask the user whether to check out the PR branch locally and apply the fixes, or stop with the review only.
- **Local changes / checked-out branch**:
  1. **Apply fixes** for:
     - All hard violations of documented repo standards.
     - Missing, partial, or incorrect spec requirements.
     - Unrequested scope creep and clear, localized baseline smells that improve the diff without broad refactoring.
  2. **Skip with explanation** for:
     - Judgement-call smells that conflict with a documented repo convention or would require out-of-scope churn.
     - Spec ambiguities that require a product decision — ask the user rather than guessing.
  3. **Verify**: run the smallest relevant lint, typecheck, and test commands for the touched files. If any fix breaks a test or typecheck, fix or revert that specific change.
  4. **Summarize dispositions** in a compact table or list:
     - Finding → `Fixed` (file:line) | `Skipped` (reason) | `Needs decision` (question)
     - Verification commands run and their pass/fail status.

---

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other — and running them on a different model family catches blind spots the coding model missed.
