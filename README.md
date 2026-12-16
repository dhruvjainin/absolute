# Absolute

**A focused development workflow engine for AI coding agents.** Thirteen standalone skills — a one-time setup (`absolute-init`), an everyday build loop (`brainstorm → spec → work → ui → simplify → code-review → docs`), and an engineering-health family (`upgrade`, `audit`, `prune`, `debt`, `deflake`) — backed by **48 deep-dive reference guides** and **1 shared health engine**.

```bash
# Install all 13 skills
npx skills add dhruvjainin/absolute

# Or install individual skills
npx skills add dhruvjainin/absolute --skill brainstorm --skill code-review
```

---

## Why Absolute?

Most coding agents are strong in the middle of a task and weak at the edges: they jump into code before the design is settled, overwhelm you with obvious questions, ship generic UIs, review their own code with the same blind spots, and let docs drift from reality.

Absolute solves this with **13 opinionated, standalone skills**:

- **Think before coding — without interrogation fatigue.** `/brainstorm` reads your repo's `AGENTS.md`, `GLOSSARY.md`, `DESIGN.md`, ADRs, and code first, then asks *only* the genuinely non-obvious decisions one question at a time.
- **Spec cleanly, build safely.** `/absolute-spec` produces an independently reviewed design doc and stops. `/absolute-work` runs the full phase-gated lifecycle: intake → spec → dependency-graphed task board → safe-wave TDD execution → verification.
- **Review with a second pair of eyes.** `/code-review` spawns parallel **Standards** and **Spec** sub-agents on a *different model family* than the coding model, reports both axes separately, and then fixes and verifies findings in the main agent.
- **Design with concrete taste.** `/absolute-ui` brings 27 topic guides encoding real spacing scales, color ratios, typography, dark mode, accessibility, and motion rules — not vague prompts.
- **Keep diffs tight and docs honest.** `/absolute-simplify` trims complexity in your actual git diff with language-specific catalogs and green tests. `/absolute-docs` writes Diátaxis-structured documentation verified against your real code.
- **Maintain codebase health on green `main`.** Five dedicated maintenance skills (`upgrade`, `audit`, `prune`, `debt`, `deflake`) run a shared scan → risk-ranked gate → safe-wave fix → verify loop without suppressing warnings or skipping tests.
- **Human in control.** Hard gates between phases, bounded scope, and **never auto-commits** — every skill writes files, verifies, and reports; you commit.

---

## All 13 Skills

Works with any agent supporting the `SKILL.md` format: Claude Code, GitHub Copilot CLI, Gemini CLI, OpenAI Codex, Cursor, Windsurf, and [40+ more agents](#supported-agents).

### Setup

Run once per repository to detect your stack and save preferences to `.absolute.config.json` (and optionally `~/.absolute/config.json`) so every other skill reads it instead of re-detecting.

| Skill | What it does | Docs |
|---|---|---|
| [`/absolute-init`](skills/absolute-init/SKILL.md) | One-time setup — interviews workflow preferences (autonomy, TDD strictness, output style, spec dir) and detects your stack, test runner, linter, formatter, UI, and docs setup. | [README](skills/absolute-init/README.md) |

### Build Loop

The everyday flow from rough idea to shipped, reviewed, and documented code:

| Skill | Stage | What it does | Docs |
|---|---|---|---|
| [`/brainstorm`](skills/brainstorm/SKILL.md) | Think | Focused, repo-aware brainstorming — reads `AGENTS.md`, `GLOSSARY.md`, `DESIGN.md`, ADRs, and code first, then asks only non-obvious decisions one at a time with numbered choices and a recommended first option. | [README](skills/brainstorm/README.md) |
| [`/absolute-spec`](skills/absolute-spec/SKILL.md) | Spec | Lightweight standalone design spec — codebase scan → bounded clarify pass → concrete spec written to `docs/plans/` → independent scored review → stop. No build. | [README](skills/absolute-spec/README.md) |
| [`/absolute-work`](skills/absolute-work/SKILL.md) | Plan · Build | End-to-end, phase-gated SDLC — brainstorm → reviewed spec → dependency-graphed task board → safe-wave TDD execution → verification → converge. | [README](skills/absolute-work/README.md) |
| [`/absolute-ui`](skills/absolute-ui/SKILL.md) | Design | Polished, intentional UIs with concrete CSS/Tailwind values across 27 guides (typography, color, spacing, dark mode, accessibility, dashboards, forms, motion, and more). | [README](skills/absolute-ui/README.md) |
| [`/absolute-simplify`](skills/absolute-simplify/SKILL.md) | Polish | Diff-scoped code simplification — flattens nesting, reduces complexity, removes redundancy and dead code across 8 language/domain guides, keeping tests green. | [README](skills/absolute-simplify/README.md) |
| [`/code-review`](skills/code-review/SKILL.md) | Review | Cross-model, two-axis code review (**Standards** + **Spec**) for local changes, a git ref, or a GitHub PR — parallel sub-agents on a different model family, followed by main-agent fixes and verification. | [README](skills/code-review/README.md) |
| [`/absolute-docs`](skills/absolute-docs/SKILL.md) | Document | Diátaxis-driven documentation — tutorials, how-tos, reference, explanation, READMEs, CONTRIBUTING, and ADRs verified against real code. | [README](skills/absolute-docs/README.md) |

### Engineering Health

Standing maintenance skills designed to run on green `main` via a shared **scan → risk-ranked gate → safe-wave fix → verify → report** engine:

| Skill | What it does | Docs |
|---|---|---|
| [`/absolute-upgrade`](skills/absolute-upgrade/SKILL.md) | Dependency upgrades in semver waves — patch/minor batched, majors gated and changelog-read, lockfiles regenerated, tests green after each wave. | [README](skills/absolute-upgrade/README.md) |
| [`/absolute-audit`](skills/absolute-audit/SKILL.md) | Defensive vulnerability & security scan — dependency CVEs plus risky code patterns, triaged by severity × reachability and remediated without suppressions. | [README](skills/absolute-audit/README.md) |
| [`/absolute-prune`](skills/absolute-prune/SKILL.md) | Repo-wide dead code & dependency cleanup — unused deps, unreferenced exports, unreachable code, and orphaned files removed only with tool evidence. | [README](skills/absolute-prune/README.md) |
| [`/absolute-debt`](skills/absolute-debt/SKILL.md) | Lint & typecheck debt paydown — clears pre-existing violations and suppressions one rule per wave, fixing root causes rather than symptoms. | [README](skills/absolute-debt/README.md) |
| [`/absolute-deflake`](skills/absolute-deflake/SKILL.md) | Flaky test fixes — empirical nondeterminism detection, root-cause diagnosis, real fixes (never retry/skip/sleep), verified across randomized runs. | [README](skills/absolute-deflake/README.md) |

---

## How the Workflows Fit Together

### Everyday Build Loop

```
/brainstorm  →  /absolute-spec  →  /absolute-work  →  /absolute-ui  →  /absolute-simplify  →  /code-review  →  /absolute-docs
```

Every skill is standalone — use the full chain or jump straight into the single skill you need.

Inside `/absolute-work`, state lives in a local `.absolute-work/board.md` so work survives across sessions and stops at a hard gate between every phase:

```
INTAKE ─ gate ─ SPEC ─ gate ─ DECOMPOSE ─ gate ─ EXECUTE (safe waves) ─ gate ─ VERIFY ─ gate ─ CONVERGE
```

### Engineering Health Loop

All five health skills share `references/health-engine.md`:

```
SCAN (tool evidence) ─→ RISK-RANKED GATE ─→ SAFE-WAVE FIX ─→ VERIFY (tests/lint/build) ─→ REPORT
```

---

## Usage Examples

```bash
# Setup (once per repo)
/absolute-init

# Think, spec, and build
/brainstorm "Add webhook retries with dead-letter queues"
/absolute-spec "Design a rate limiter for public API routes"
/absolute-work "Add OAuth2 login with Google and GitHub"

# Design, polish, review, and document
/absolute-ui "Redesign the billing dashboard with clear hierarchy"
/absolute-simplify "clean up my changes in src/api/"
/code-review                                          # review local changes + fix
/code-review #123 --review-only                       # review PR #123 without editing
/absolute-docs "Write a getting-started tutorial"

# Engineering health
/absolute-upgrade                                     # upgrade dependencies in semver waves
/absolute-audit                                       # scan deps + code for vulnerabilities
/absolute-prune                                       # remove dead code and unused deps
/absolute-debt                                        # pay down lint & typecheck debt
/absolute-deflake                                     # find and fix flaky tests
```

---

## Installation

Install with the [`skills`](https://github.com/vercel-labs/skills) CLI via `npx`:

```bash
# Install all 13 skills from this repository
npx skills add dhruvjainin/absolute

# Install specific skills only
npx skills add dhruvjainin/absolute --skill brainstorm --skill code-review --skill absolute-work

# Install globally (available across all projects)
npx skills add dhruvjainin/absolute -g

# Target a specific agent
npx skills add dhruvjainin/absolute -a claude-code

# Non-interactive (CI/CD friendly)
npx skills add dhruvjainin/absolute -g -a claude-code -y
```

### Managing Installs

```bash
npx skills list                      # list installed skills
npx skills check                     # check for updates
npx skills update                    # update installed skills
npx skills remove brainstorm         # remove a skill
```

| Scope | Flag | Location | Use case |
|---|---|---|---|
| **Project** | *(default)* | `./<agent>/skills/` | Committed with your project, shared with the team |
| **Global** | `-g` | `~/<agent>/skills/` | Available across all projects |

### Supported Agents

Compatible with 40+ agents including Claude Code, GitHub Copilot CLI, OpenAI Codex, Gemini CLI, Cursor, Windsurf, Cline, and Roo Code. See the full list in the [skills CLI docs](https://github.com/vercel-labs/skills#supported-agents).

---

## Repository Layout

```
skills/
  absolute-init/              SKILL.md, README.md
  brainstorm/                 SKILL.md, README.md
  absolute-spec/              SKILL.md, README.md
  absolute-work/              SKILL.md, README.md, references/ (6 workflow guides)
  absolute-ui/                SKILL.md, README.md, references/ (27 UI/design guides)
  absolute-simplify/          SKILL.md, README.md, references/ (8 language & catalog guides)
  code-review/                SKILL.md, README.md
  absolute-docs/              SKILL.md, README.md, references/ (7 Diátaxis & stack guides)
  absolute-upgrade/           SKILL.md, README.md, references/health-engine.md
  absolute-audit/             SKILL.md, README.md, references/health-engine.md
  absolute-prune/             SKILL.md, README.md, references/health-engine.md
  absolute-debt/              SKILL.md, README.md, references/health-engine.md
  absolute-deflake/           SKILL.md, README.md, references/health-engine.md
skills.yaml                   Machine-readable index of all 13 skills
CONTRIBUTING.md               Contribution & skill-authoring guide
```

Each skill is self-contained and loads its `references/` only when needed.

---

## Contributing & License

See [CONTRIBUTING.md](CONTRIBUTING.md) for skill requirements, frontmatter rules, and PR guidelines.

Licensed under [MIT](LICENSE).
