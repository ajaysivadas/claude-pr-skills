---
name: fix-pr-comments
description: Interactively fix PR review comments with a test-driven, AI-assisted workflow. Analyzes each comment with confidence scoring, detects conflicts, creates fix plans with tests, implements changes, and updates PR threads — all with explicit user approval at each checkpoint. Use when the user wants to address PR review feedback systematically.
---

# Fix PR Comments - Interactive Workflow

Interactively address PR review comments with AI-assisted, test-driven workflow. Analyzes each comment with confidence scoring, detects conflicts, creates fix plans with tests, implements changes, and updates PR threads - all with explicit user approval at each checkpoint.

## Usage

```bash
# Fix all comments on current branch's PR
/fix-pr-comments

# Fix specific PR
/fix-pr-comments --pr 42

# Filter by reviewer
/fix-pr-comments --author @senior-dev

# Filter by time
/fix-pr-comments --since 24h
/fix-pr-comments --since 7d

# Preview without making changes
/fix-pr-comments --dry-run

# Combined options
/fix-pr-comments --pr 42 --author @lead-dev --since 24h
```

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--pr <number>` | auto-detect | PR number to fix |
| `--author <username>` | all | Filter comments by reviewer |
| `--since <time>` | all | Filter by age (24h, 7d, etc.) |
| `--dry-run` | off | Show what would be done without changes |

---

## Pre-Phase: Validation & Setup

### Detect PR and Repository

```bash
# Get PR for current branch
PR_NUMBER=$(gh pr view --json number -q '.number' 2>/dev/null)
if [ -z "$PR_NUMBER" ]; then
  echo "ERROR: No PR found for current branch"
  echo "Create a PR first: gh pr create"
  echo "Or specify PR: /fix-pr-comments --pr 42"
  exit 1
fi

REPO_OWNER=$(gh repo view --json owner -q '.owner.login')
REPO_NAME=$(gh repo view --json name -q '.name')
BASE_BRANCH=$(gh pr view --json baseRefName -q '.baseRefName')
HEAD_SHA=$(gh pr view --json headRefOid -q '.headRefOid')

echo "PR: #$PR_NUMBER"
echo "Base: $BASE_BRANCH"
echo "Repo: $REPO_OWNER/$REPO_NAME"
```

### Detect Test Framework

```bash
# Auto-detect from project config
if [ -f "package.json" ]; then
  if grep -q '"jest"' package.json; then TEST_FRAMEWORK="jest"; fi
  if grep -q '"mocha"' package.json; then TEST_FRAMEWORK="mocha"; fi
  if grep -q '"vitest"' package.json; then TEST_FRAMEWORK="vitest"; fi
fi
if [ -f "pytest.ini" ] || [ -f "pyproject.toml" ]; then TEST_FRAMEWORK="pytest"; fi
if [ -f "go.mod" ]; then TEST_FRAMEWORK="go test"; fi
if [ -f "pubspec.yaml" ]; then TEST_FRAMEWORK="flutter test"; fi
if [ -f "pom.xml" ]; then TEST_FRAMEWORK="mvn test"; fi
if [ -f "build.gradle" ] || [ -f "build.gradle.kts" ]; then TEST_FRAMEWORK="gradle test"; fi

echo "Test framework: $TEST_FRAMEWORK"
```

---

## Phase 1: Fetch All Unresolved PR Comments

Fetch only unresolved/pending comments:

```bash
# Fetch unresolved review threads (inline comments)
THREADS=$(gh api graphql -f query='
query($owner: String!, $repo: String!, $pr: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $pr) {
      reviewThreads(first: 100) {
        nodes {
          id
          isResolved
          path
          line
          startLine
          comments(first: 20) {
            nodes {
              id
              body
              author { login }
              createdAt
            }
          }
        }
      }
    }
  }
}' -f owner="$REPO_OWNER" -f repo="$REPO_NAME" -F pr=$PR_NUMBER)

# Filter unresolved only
echo "$THREADS" | jq '.data.repository.pullRequest.reviewThreads.nodes | map(select(.isResolved == false))'

# Fetch PR-level comments
gh api repos/$REPO_OWNER/$REPO_NAME/issues/$PR_NUMBER/comments --paginate
```

### Apply Filters (if specified)

```bash
# Filter by author (if --author specified)
# Filter by date (if --since specified)
```

Compile UNRESOLVED comments into a numbered list.

---

## Phase 2: Analyze Each Comment

### Quick Summary First

Present scannable overview before detailed analysis:

```
============================================================
QUICK SUMMARY: [X] UNRESOLVED COMMENTS
============================================================

| # | Location | Type | Severity | My Take | Confidence |
|---|----------|------|----------|---------|------------|
| 1 | auth.ts:42 | BUG | CRITICAL | AGREE | 95% |
| 2 | api.ts:15 | STYLE | MINOR | DISAGREE | 85% |
| 3 | utils.ts:78 | SECURITY | CRITICAL | AGREE | 98% |
| 4 | PR-level | QUESTION | MINOR | REPLY | 90% |

RELATED GROUPS:
- #1, #3: Both relate to input validation
- #2, #4: Style/documentation issues

CONFLICT WARNINGS:
- #1 and #3 both modify validateInput() - fix #3 first

============================================================
```

### Detailed Analysis for Each Comment

```
============================================================
COMMENT #[N] of [TOTAL]
============================================================
ID: [comment_id]
Thread ID: [thread_id]
Author: @[reviewer]
Location: [file:line] or PR-level
Created: [timestamp]
------------------------------------------------------------

THREAD CONTEXT: [if part of conversation]
- @reviewer: "[first comment]"
- @author: "[reply]"
- @reviewer: "[follow-up]"

------------------------------------------------------------

ORIGINAL COMMENT:
"[exact comment text from reviewer]"

------------------------------------------------------------

RELATED CODE:
[Show the actual code at that location, with 5-10 lines of surrounding context]

------------------------------------------------------------

MY ANALYSIS:

Issue Type: [BUG | SECURITY | PERFORMANCE | REFACTOR | STYLE | QUESTION | DOCUMENTATION | TEST]

Severity: [CRITICAL | MAJOR | MINOR]
Priority: [Must fix before merge | Should fix | Nice to have]

What the reviewer is asking:
[Plain English explanation of what they want changed]

Why this matters:
[Explain the impact - why is this important to fix]

------------------------------------------------------------

MY OPINION: [AGREE | PARTIALLY AGREE | DISAGREE] ([X]% confidence)

Confidence Breakdown:
- Technical correctness: [HIGH | MEDIUM | LOW]
- No side effects: [HIGH | MEDIUM | LOW]
- Better alternative exists: [YES | NO]

Reasoning:
[Explain your reasoning for the opinion]

------------------------------------------------------------

MY SUGGESTED SOLUTION:
[Describe what you think should be done]

```[language]
// Code snippet showing the fix
```

[If DISAGREE, provide alternatives:]

ALTERNATIVE SOLUTIONS:
1. [Alternative 1 - recommended]
   - Pros: [benefits]
   - Cons: [drawbacks]

2. [Alternative 2]
   - Pros: [benefits]
   - Cons: [drawbacks]

------------------------------------------------------------

IMPACT ANALYSIS:
- Files that import this module: [count]
- Direct callers of modified function: [count]
- Test files that may need updates: [count]
- Related comments: [#N, #M if any]

============================================================
```

### After All Comments - Summary with Groupings

```
============================================================
SUMMARY: [X] UNRESOLVED COMMENTS
============================================================

| # | Location | Issue | Type | Severity | Recommendation |
|---|----------|-------|------|----------|----------------|
| 1 | auth.ts:42 | Null check | BUG | CRITICAL | Fix as suggested |
| 2 | api.ts:15 | Naming | STYLE | MINOR | Alternative approach |
| 3 | utils.ts:78 | SQL injection | SECURITY | CRITICAL | Fix immediately |

------------------------------------------------------------
RELATED COMMENT GROUPS:
------------------------------------------------------------
Group A - Input Validation (#1, #3):
  Both relate to input validation in auth module.
  Recommend: Fix together for consistency.

Group B - Style Issues (#2, #4):
  Code style and documentation.
  Recommend: Can be addressed together.

------------------------------------------------------------
CONFLICT DETECTION:
------------------------------------------------------------
CONFLICT: Comments #1 and #3 both modify `validateInput()`
   Recommended fix order: #3 first, then #1
   Reason: #3 changes the function signature that #1 depends on

============================================================
```

---

### CHECKPOINT 1: User Input Required

```
Please review each comment above and tell me how you want to handle each one.

QUICK OPTIONS:
- "all" - fix all as I suggested
- "all except #N" - fix all except specific ones
- "skip #N" - skip specific comment
- "defer #N to PR #456" - defer to another PR

PER-COMMENT FORMAT:
#1: fix as suggested
#2: fix but use [your approach] instead
#3: skip - will handle in separate PR
#4: just reply explaining [reason]
#5: fix using [specific solution]

Your instructions:
```

**WAIT for user response. Do not proceed until user provides instructions.**

---

## Phase 3: Create Fix Plan with Test Cases

Based on user's instructions, create a detailed plan:

```
============================================================
FIX PLAN
============================================================

------------------------------------------------------------
COMMENT #1: [brief description]
------------------------------------------------------------
User Instruction: "[what user said]"

Action: [FIX | REPLY ONLY | SKIP | DEFER to PR #N]

Files to Modify:
- [file1.ts] - [what changes]
- [file2.ts] - [what changes]

Detailed Changes:

1. [First change description]

   Before:
   ```[lang]
   [code snippet]
   ```

   After:
   ```[lang]
   [code snippet]
   ```

2. [Second change description]

   Before:
   ```[lang]
   [code snippet]
   ```

   After:
   ```[lang]
   [code snippet]
   ```

Test Cases to Add:

| Test | Description | Input | Expected | File |
|------|-------------|-------|----------|------|
| test_null_input | Handles null | null | throws Error | auth.spec.ts |
| test_valid_input | Accepts valid | "user" | returns true | auth.spec.ts |

Existing Tests to Update: [list any tests that need modification]

PR Comment Reply (draft):
"[Draft of what will be posted as reply]"

------------------------------------------------------------
COMMENT #2: [brief description]
------------------------------------------------------------
[Same structure...]

------------------------------------------------------------
```

### Implementation Order (with conflict resolution)

```
============================================================
IMPLEMENTATION ORDER
============================================================

Order matters due to conflicts detected:

1. COMMENT #3 (Security - SQL injection)
   - Must be first: changes function signature

2. COMMENT #1 (Bug - null check)
   - Depends on #3's changes

3. COMMENT #2 (Style - naming)
   - Independent, can be done anytime

------------------------------------------------------------

STEP 1 - Create/Update Tests:
- auth.spec.ts: Add 3 new tests
- api.spec.ts: Update 1 existing test

STEP 2 - Implement Fixes (in order above):
- utils.ts: SQL injection fix (#3)
- auth.ts: Null check fix (#1)
- api.ts: Naming refactor (#2)

STEP 3 - Verify:
- Run all tests
- Run linter
- Run type check

STEP 4 - PR Comments to Update: [count]

------------------------------------------------------------
Estimated Changes: [X] files, ~[Y] lines added, ~[Z] lines removed
============================================================
```

---

### CHECKPOINT 2: User Approval Required

```
Please review the fix plan above.

Reply with:
- "approved" - proceed with implementation
- "modify #[N]: [changes]" - adjust plan for specific comment
- "reorder: #3, #1, #2" - change implementation order
- "questions" - if you need clarification

Your response:
```

**WAIT for user approval. Do not proceed until user says "approved".**

---

## Phase 4: Implement (Test-First)

### Step 4.1: Create Test Cases First

```
Creating test cases...

File: [test file path]
Adding tests:
- test_null_input_throws_error
- test_valid_input_returns_true
- test_sql_injection_prevented
```

Create/update test files with the planned test cases.

Run tests to confirm they fail (since fix not implemented yet):
```bash
# Jest
npm test -- --findRelatedTests [files]

# Pytest
pytest [files] -v

# Go
go test ./... -v -run "TestName"

# Flutter
flutter test [files]

# Java (Maven)
mvn test -Dtest=ClassName#methodName

# Java (Gradle)
./gradlew test --tests "fully.qualified.ClassName.methodName"
```

Report:
```
TEST STATUS (Pre-implementation):
- test_null_input_throws_error - FAILING (expected)
- test_sql_injection_prevented - FAILING (expected)
- test_existing_functionality - PASSING
```

### Step 4.2: Implement Fixes (In Order)

```
============================================================
IMPLEMENTING FIXES
============================================================

[1/3] Comment #3 (Security - SQL injection)
File: utils.ts
Status: Complete

[2/3] Comment #1 (Bug - null check)
File: auth.ts
Status: Complete

[3/3] Comment #2 (Style - naming)
File: api.ts
Status: Complete

============================================================
```

### Step 4.3: Verify Implementation

```bash
# Run all tests
npm test  # or pytest -v / go test ./... / flutter test / mvn test / ./gradlew test

# Run linter
npm run lint  # or flake8 . / golangci-lint run / flutter analyze / mvn checkstyle:check / ./gradlew check

# Run type check
npx tsc --noEmit  # or mypy . / go vet ./...
```

### Regression Check

```
============================================================
REGRESSION CHECK
============================================================

Tests Before Changes: 142 passing
Tests After Changes:  145 passing (+3 new)

Breakdown:
- New tests added: 3
- Existing tests: 142
- Failed tests: 0

No regressions detected
============================================================
```

### Implementation Report

```
============================================================
IMPLEMENTATION COMPLETE
============================================================

TEST RESULTS:
- New tests: 3 passing
- Existing tests: 142 passing
- Total: 145 passing, 0 failing

LINT: Passing
TYPE CHECK: Passing

FILES CHANGED:
| File | Added | Removed | Net |
|------|-------|---------|-----|
| utils.ts | +15 | -3 | +12 |
| auth.ts | +8 | -2 | +6 |
| api.ts | +4 | -4 | 0 |
| auth.spec.ts | +45 | 0 | +45 |

Total: 4 files, +72 lines, -9 lines

============================================================
```

---

### CHECKPOINT 3: Update PR Comments?

```
Implementation complete.

Do you want me to update the PR comments with fix details?

Options:
- "yes" - post replies to all PR comments
- "yes, except #[N]" - post replies to all except specific ones
- "no" - skip PR comment updates
- "preview" - show me what will be posted first

Your response:
```

**WAIT for user response.**

---

## Phase 5: Update PR Comments (If Approved)

### If user said "preview", show:

```
============================================================
PR COMMENT UPDATES (PREVIEW)
============================================================

COMMENT #1 - Reply Template: BUG_FIX
---
**Fixed**

Addressed the null check issue as suggested.

**Changes:**
- Added null validation in `validateInput()`
- Returns early with error for null/undefined input

**Tests added:**
- `test_null_input_throws_error`
- `test_undefined_input_throws_error`
---

COMMENT #2 - Reply Template: REFACTOR
---
**Refactored**

Renamed as suggested for consistency with codebase conventions.

**Changes:**
- `getData` -> `fetchUserData`
- Updated all 3 call sites
---

COMMENT #3 - Reply Template: SECURITY_FIX
---
**Fixed** (Security)

Addressed the SQL injection vulnerability.

**Changes:**
- Switched to parameterized queries
- Added input sanitization layer

**Tests added:**
- `test_sql_injection_prevented`
---

============================================================
```

Then ask: "Proceed with posting these replies? (yes/no)"

### Reply Templates Reference

| Template | Use When | Format |
|----------|----------|--------|
| BUG_FIX | Fixed a bug | "Fixed [description]. Tests added: [list]" |
| SECURITY_FIX | Fixed security issue | "Fixed (Security) [description]" |
| REFACTOR | Restructured code | "Refactored [description]" |
| STYLE_FIX | Style/formatting | "Updated [description]" |
| QUESTION_RESPONSE | Answering question | "[explanation]" |
| PARTIAL_AGREEMENT | Different approach | "Fixed (alternative approach) [explanation]" |
| DISAGREEMENT | Respectful disagree | "I considered this but [reasoning]. Happy to discuss." |

### Post Replies to Comments

```bash
# Reply to inline comment
gh api repos/$REPO_OWNER/$REPO_NAME/pulls/$PR_NUMBER/comments/[COMMENT_ID]/replies \
  -f body="[REPLY_CONTENT]"
```

**Note:** Thread resolution is handled separately by `/verify-pr-comments` after verifying the fixes are correct.

### Save Fix History

```bash
# Save to .pr-fixes/[PR_NUMBER].json
mkdir -p .pr-fixes
cat > .pr-fixes/$PR_NUMBER.json << 'EOF'
{
  "pr": [PR_NUMBER],
  "fixed_at": "[timestamp]",
  "base_branch": "[BASE_BRANCH]",
  "comments": [
    {
      "id": "[comment_id]",
      "thread_id": "[thread_id]",
      "action": "fixed",
      "type": "BUG",
      "file": "auth.ts",
      "line": 42
    },
    {
      "id": "[comment_id]",
      "action": "replied",
      "reason": "Explained approach"
    },
    {
      "id": "[comment_id]",
      "action": "deferred",
      "deferred_to": "PR #456"
    }
  ],
  "tests_added": ["test1", "test2"],
  "files_changed": ["file1.ts", "file2.ts"]
}
EOF
```

### Track Deferred Comments

```
============================================================
DEFERRED COMMENTS (for tracking)
============================================================

| # | Comment | Reason | Follow-up |
|---|---------|--------|-----------|
| 3 | Refactor auth module | Out of scope | PR #456 |
| 7 | Add caching | Needs design | Issue #789 |

These have been logged to .pr-fixes/$PR_NUMBER.json
============================================================
```

### Add Summary Comment to PR

```bash
gh pr comment $PR_NUMBER --body="## Review Comments Addressed

| # | Comment | Status | Resolution |
|---|---------|--------|------------|
| 1 | Null check in auth | Fixed | Added validation |
| 2 | Naming convention | Fixed | Renamed to fetchUserData |
| 3 | SQL injection | Fixed | Parameterized queries |
| 4 | Add logging | Deferred | PR #456 |

**Summary:**
- Fixed: 3
- Replied: 0
- Deferred: 1

**Tests Added:** 3 new tests
**Files Changed:** utils.ts, auth.ts, api.ts, auth.spec.ts

Ready for re-review.

> **Note:** Thread resolution pending verification via \`/verify-pr-comments\`"
```

### Request Re-review

```bash
# Get original reviewers
REVIEWERS=$(gh pr view $PR_NUMBER --json reviews -q '[.reviews[].author.login] | unique | join(",")')

# Request re-review
gh pr edit $PR_NUMBER --add-reviewer $REVIEWERS
```

### Final Report

```
============================================================
COMPLETE
============================================================

PR: #[PR_NUMBER]
URL: [PR URL]

Comments Addressed:
- Fixed: [X]
- Replied: [Y]
- Deferred: [Z]
- Skipped: [W]

Re-review Requested: @[reviewers]

**Next Step:** Run `/verify-pr-comments` to verify fixes and resolve threads.

Fix History: .pr-fixes/[PR_NUMBER].json

============================================================
```

---

## Quick Reference

```
WORKFLOW SUMMARY:

PRE     -> Validate PR exists, detect test framework
1. FETCH    -> Get unresolved comments (with optional filters)
2. ANALYZE  -> Quick summary + detailed analysis with opinions
   CHECKPOINT 1: User provides instructions per comment
3. PLAN     -> Create fix plan with test cases, handle conflicts
   CHECKPOINT 2: User approves plan
4. IMPLEMENT -> Tests first, fixes in order, regression check
   CHECKPOINT 3: User approves PR updates
5. UPDATE   -> Post replies, save history (use /verify-pr-comments to resolve threads)
```

---

## Severity Reference

| Level | Meaning | Action |
|-------|---------|--------|
| CRITICAL | Security, crashes, data loss | Must fix before merge |
| MAJOR | Bugs, significant issues | Should fix |
| MINOR | Style, suggestions | Nice to have |

## Issue Type Reference

| Type | Description |
|------|-------------|
| BUG | Code doesn't work as expected |
| SECURITY | Security vulnerability |
| PERFORMANCE | Inefficient code |
| REFACTOR | Code structure improvement |
| STYLE | Formatting, naming |
| QUESTION | Clarification needed |
| DOCUMENTATION | Missing/wrong docs |
| TEST | Test coverage |

## AI Opinion Reference

| Opinion | Meaning |
|---------|---------|
| AGREE | Implement as reviewer suggested |
| PARTIALLY AGREE | Valid point but different approach |
| DISAGREE | May not be appropriate (with reasoning) |

## Troubleshooting

### "No PR found for current branch"
```bash
/fix-pr-comments --pr 42
```

### "Test framework not detected"
The command will ask you to specify the test framework.

### "Tests still failing after implementation"
The workflow will pause and offer options:
- Fix the failing tests
- Adjust the implementation
- Rollback changes

### "Push failed"
Changes are committed locally. Run manually:
```bash
git pull --rebase && git push
```

## Prerequisites

- **GitHub CLI** (`gh`) installed and authenticated
- Git repository with GitHub remote
- PR with review comments

```bash
# Install GitHub CLI
brew install gh  # macOS

# Authenticate
gh auth login
```
