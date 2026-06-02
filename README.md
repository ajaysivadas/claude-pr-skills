# Claude PR Skills

A set of [Claude Code](https://claude.com/claude-code) skills that turn pull-request review into a structured, test-driven, three-stage workflow:

1. **`/code-review`** — Reviews a branch across 13 technical dimensions (OWASP Top 10, performance, error handling, concurrency, testing, accessibility, backwards compatibility) plus business logic, then posts inline GitHub PR comments after your approval.
2. **`/fix-pr-comments`** — Interactively addresses each open review comment: AI scores confidence, detects conflicts between comments, writes tests first, implements fixes in dependency order, and posts replies.
3. **`/verify-pr-comments`** — Verifies that each fix actually addresses the original reviewer concern, then resolves the GitHub review threads via GraphQL.

These skills are **fully generic** — no company-specific paths, branches, conventions, or stacks. Base branch and test framework are auto-detected. Language-specific checks cover TypeScript/React, Dart/Flutter, Go, and Python.

---

## Installation

### Per-project (recommended for trying it out)

```bash
# From your project root
mkdir -p .claude/skills
cp -r /path/to/claude-pr-skills/skills/* .claude/skills/
```

Then in Claude Code, invoke them with `/code-review`, `/fix-pr-comments`, `/verify-pr-comments`.

### Globally (available across all projects)

```bash
mkdir -p ~/.claude/skills
cp -r /path/to/claude-pr-skills/skills/* ~/.claude/skills/
```

### Direct clone + symlink

```bash
git clone https://github.com/<you>/claude-pr-skills.git ~/claude-pr-skills

# Project-scoped
ln -s ~/claude-pr-skills/skills/code-review        .claude/skills/code-review
ln -s ~/claude-pr-skills/skills/fix-pr-comments    .claude/skills/fix-pr-comments
ln -s ~/claude-pr-skills/skills/verify-pr-comments .claude/skills/verify-pr-comments
```

Symlinks let you `git pull` updates and have them immediately reflected everywhere.

---

## Prerequisites

- [Claude Code](https://claude.com/claude-code) installed
- [GitHub CLI (`gh`)](https://cli.github.com/) authenticated (`gh auth login`)
- Git repository with a GitHub remote
- Write access to the repo (for posting and resolving review comments)

---

## The Workflow

```
┌──────────────────┐     ┌────────────────────┐     ┌─────────────────────┐
│  /code-review    │ ──► │ /fix-pr-comments   │ ──► │ /verify-pr-comments │
│                  │     │                    │     │                     │
│ Reviews branch,  │     │ Reads unresolved   │     │ Verifies each fix,  │
│ posts inline     │     │ comments, writes   │     │ replies, resolves   │
│ comments after   │     │ tests + fixes,     │     │ threads via GraphQL │
│ your approval.   │     │ posts replies.     │     │                     │
└──────────────────┘     └────────────────────┘     └─────────────────────┘
   You as reviewer       You as PR author          You as PR author
```

You can also run them independently — e.g., use `/fix-pr-comments` on a PR that was reviewed by a human.

---

## Skill Details

### `/code-review`

Seven phases:

1. **Context gathering** — detects base branch via `gh pr view`, gathers diff stats and commit log, identifies project standards (`.editorconfig`, `analysis_options.yaml`, `.eslintrc`, `pyproject.toml`, `.golangci.yml`).
2. **Risk classification** — tags PR as HIGH (auth, payments, migrations) / MEDIUM (features, APIs) / LOW (UI, docs, tests).
3. **Technical review** — 13 dimensions including OWASP Top 10, performance, error handling, concurrency, accessibility, backwards compatibility, and language-specific checks for Dart/Flutter, TS/React, Go, Python.
4. **Business logic review** — correctness, edge cases, UX, business rules, compliance (GDPR/HIPAA/PCI-DSS).
5. **Summary report** — Critical/Major/Minor issue tables with file + line + suggested fix.
6. **Approval gate** — pauses for your `yes` / `yes, except #X` before posting.
7. **Inline comments** — uses severity labels `**CRITICAL:**` / `**MAJOR:**` / `**MINOR:**` / `**GOOD:**`, calculates diff position from `@@` hunks, falls back to general PR comment when position can't be computed.

### `/fix-pr-comments`

Five phases with **three hard checkpoints** — won't proceed without your input:

```bash
/fix-pr-comments [--pr N] [--author user] [--since 24h|7d] [--dry-run]
```

- **Phase 1:** Fetches unresolved review threads via GraphQL (filters out already-resolved). Auto-detects test framework: Jest / Mocha / Vitest / pytest / Go test / Flutter.
- **Phase 2 → Checkpoint 1:** Posts quick summary table + detailed per-comment analysis with confidence %, conflict detection, related groupings. Waits for per-comment instructions (`all`, `skip #N`, `defer #N to PR #456`, `fix but use X`).
- **Phase 3 → Checkpoint 2:** Builds fix plan with before/after snippets, test-case table, draft replies, conflict-aware implementation order. Waits for `approved`.
- **Phase 4 → Checkpoint 3:** Test-first: writes tests, confirms they fail, implements fixes in order, runs tests/lint/typecheck, reports regression check. Waits for approval to post replies.
- **Phase 5:** Posts replies using templates (BUG_FIX, SECURITY_FIX, REFACTOR, STYLE_FIX, QUESTION_RESPONSE, PARTIAL_AGREEMENT, DISAGREEMENT). Saves history to `.pr-fixes/<PR>.json`. **Does not resolve threads** — that's `/verify-pr-comments`.

### `/verify-pr-comments`

Six phases:

```bash
/verify-pr-comments [--pr N] [--author user] [--since YYYY-MM-DD] [--dry-run]
```

- **Phase 0:** Prerequisite checks — branch, working tree, CI status, resolve permission.
- **Phase 1:** Fetches all review comments (REST) and threads with resolution status (GraphQL). Identifies blocking reviews (`CHANGES_REQUESTED`) and outdated comments.
- **Phase 2:** Per-comment: compares original diff hunk against current state, lists commits that touched the file since review, finds similar patterns elsewhere.
- **Phase 3:** Verifies each fix across 7 dimensions (correctness, completeness, side effects, tests, code quality, conflicts, confidence score: High / Medium / Low / None).
- **Phase 4 → Approval gate:** Summary tables grouped by confidence. Options: `yes` (High only), `yes all` (High + Medium), `show #N`, `test #N`, `skip #N`, `discuss #N`.
- **Phase 5:** Posts replies + resolves threads via GraphQL `resolveReviewThread`. Handles already-resolved, permission denied, not found, rate-limited.
- **Phase 6:** Final summary, re-requests review from blocking reviewers, posts summary PR comment.

---

## Key Design Properties

- **Generic by construction** — no hardcoded repos, orgs, paths, or conventions.
- **Approval gates everywhere** — every state-mutating action (file edits, GitHub API writes) sits behind explicit user confirmation.
- **Test-first fixes** — `/fix-pr-comments` always writes tests before implementation and confirms they fail.
- **Separation of concerns** — fixing and resolving are two distinct skills with different permission requirements.
- **Conflict-aware** — when two comments touch the same code, the workflow surfaces the conflict and proposes an order rather than blindly applying both.

---

## Customization

Each skill is a single `SKILL.md` file with YAML frontmatter — edit them directly to fit your team:

- Add your style guide notes to `code-review` Phase 3.3.
- Add internal compliance items to `code-review` Phase 4.
- Tweak severity criteria in any of the three skills.
- Swap reply templates in `fix-pr-comments` Phase 5.

Frontmatter format:

```markdown
---
name: code-review
description: One-line trigger description shown to Claude.
---
```

---

## Contributing

PRs welcome. Keep skills generic — anything company-specific belongs in a fork or a separate `team-overrides/` folder.

---

## License

MIT
