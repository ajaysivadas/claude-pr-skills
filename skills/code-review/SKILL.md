---
name: code-review
description: Comprehensive multi-phase code review with business logic analysis, technical review, security scanning, and inline PR comments. Use when the user asks to review, audit, or critique a pull request or branch — especially when they want OWASP security checks, performance analysis, and inline GitHub PR comments posted after their approval.
---

# Code Review

Perform a comprehensive code review of the current branch. Follow this structured multi-phase approach.

> **Critical:**
> 1. Run the base branch detection command EXACTLY as written - do NOT modify the fallback branch name
> 2. Note the OUTPUT of that command (e.g., `main`, `develop`, `release/v1.0`)
> 3. Use ONLY that detected value in ALL subsequent git commands
> 4. NEVER substitute a different branch name based on assumptions about the codebase

---

## Phase 1: Context Gathering

First, understand what's being changed:

### 1.1 Detect Base Branch

First, detect the base branch:

```bash
gh pr view --json baseRefName -q '.baseRefName' 2>/dev/null || echo "main"
```

**STOP and note the output.** This is your BASE_BRANCH for the entire review (e.g., `main`, `develop`, `release/v1.0`).

### 1.2 Gather Change Information

Now run these commands, **replacing `{BASE_BRANCH}` with the actual branch name from step 1.1**:

```bash
# See all changed files
git diff {BASE_BRANCH}...HEAD --stat

# See commit history
git log {BASE_BRANCH}..HEAD --oneline

# Get detailed diff
git diff {BASE_BRANCH}...HEAD
```

**Example:** If step 1.1 returned `release/mutual-funds-v0.1`, run:
```bash
git diff release/mutual-funds-v0.1...HEAD --stat
```

**NEVER use a different branch name than what was detected.** If you detected `main` but write `develop` in a command, that is an error.

### 1.3 Detect Project Standards
- Check for `.editorconfig`, `analysis_options.yaml`, `.eslintrc`, `pyproject.toml`, `.golangci.yml`, `checkstyle.xml`, `pom.xml`, `build.gradle`/`build.gradle.kts`
- Look for existing patterns in similar files
- Check `CONTRIBUTING.md` or style guides
- Identify the tech stack and frameworks used

### 1.4 Provide Context Summary
- What files were changed/added/deleted
- What is the apparent purpose of these changes
- Any dependencies or configurations modified
- Breaking API changes (removed/renamed endpoints, changed response shapes)
- Database schema changes requiring migrations
- Dependency version bumps (check for security advisories)
- Environment variable additions/changes

---

## Phase 2: Risk Classification

Classify the PR risk level to determine review depth:

| Risk Level | Criteria | Review Depth |
|------------|----------|--------------|
| **HIGH** | Database migrations, auth/authz changes, payment/billing code, data deletion, security-sensitive areas, external API integrations | Deep review, line-by-line analysis, security focus |
| **MEDIUM** | New features, API changes, third-party integrations, state management changes | Standard review, focus on edge cases |
| **LOW** | UI tweaks, documentation, tests only, config changes, refactoring | Quick review, verify no regressions |

State the risk level and justification before proceeding.

---

## Phase 3: Technical Code Review

Review the code quality across these dimensions:

### 3.1 Code Reusability & DRY
- Is there duplicated code that should be extracted?
- Are there opportunities to create shared utilities/components?
- Are there existing utilities that could be reused instead of new code?

### 3.2 Extendability & Maintainability
- Is the code modular and easy to extend?
- Are functions/classes doing too much (single responsibility)?
- Is the code easy to understand for other developers?
- Are there magic numbers or hardcoded values that should be constants/configs?
- Is the cyclomatic complexity reasonable?

### 3.3 Existing Standards & Patterns
- Does the code follow the project's existing patterns and conventions?
- Is the file/folder structure consistent with the codebase?
- Are naming conventions followed (files, classes, functions, variables)?
- Is the code style consistent (check for linting issues)?

### 3.4 Security Review (OWASP Top 10)

#### A01: Broken Access Control
- [ ] Authorization checks on sensitive endpoints?
- [ ] Proper role-based access control (RBAC)?
- [ ] Direct object reference validation (IDOR prevention)?
- [ ] CORS policies properly configured?

#### A02: Cryptographic Failures
- [ ] Sensitive data encrypted at rest and in transit?
- [ ] Strong encryption algorithms (no MD5, SHA1 for security)?
- [ ] Encryption keys properly managed (not hardcoded)?
- [ ] Passwords hashed with proper algorithms (bcrypt, argon2)?

#### A03: Injection
- [ ] SQL injection: parameterized queries used?
- [ ] NoSQL injection: queries properly sanitized?
- [ ] Command injection: user input sanitized before shell execution?
- [ ] Template injection: user input escaped in templates?

#### A04: Insecure Design
- [ ] Proper input validation at all entry points?
- [ ] Rate limiting and throttling where needed?
- [ ] Defense in depth applied?

#### A05: Security Misconfiguration
- [ ] Default credentials changed?
- [ ] Error messages generic (no stack traces to users)?
- [ ] Debug mode disabled in production configs?

#### A06: Vulnerable Components
- [ ] Dependencies up to date?
- [ ] Known vulnerabilities in dependencies?

#### A07: Authentication Failures
- [ ] Session tokens properly managed (rotation, expiration)?
- [ ] Brute force protections in place?
- [ ] Password strength enforced?

#### A08: Data Integrity Failures
- [ ] Deserialization inputs validated?
- [ ] Code/data integrity verified?

#### A09: Logging Failures
- [ ] Security-relevant events logged?
- [ ] Sensitive data excluded from logs?

#### A10: SSRF
- [ ] URL inputs validated and sanitized?
- [ ] Whitelist for allowed external resources?

#### Additional Security
- [ ] Any hardcoded secrets, API keys, tokens?
- [ ] JWT tokens properly validated (signature, expiration)?
- [ ] CSRF protection?
- [ ] File uploads validated (type, size, content)?

### 3.5 Performance
- Any N+1 query problems?
- Unnecessary re-renders in React/Flutter components?
- Missing database indexes for new queries?
- Large payload sizes or unoptimized assets?
- Missing pagination for list endpoints?
- Inefficient algorithms (O(n^2) where O(n) is possible)?
- Memory leaks (unclosed resources)?
- Missing caching opportunities?

### 3.6 Error Handling & Reliability
- Are errors properly caught and handled?
- Are there potential null/undefined/nil crashes?
- Is there proper fallback behavior?
- Are async operations properly awaited?
- Are race conditions possible?
- Are timeouts set for external calls?

### 3.7 Concurrency & State Management
- Are shared resources properly synchronized?
- Is state management thread-safe?
- Are there potential deadlocks?
- Is state properly initialized and cleaned up?
- Are there memory leaks from improper cleanup?

### 3.8 Testing
- Are there tests for the new code?
- Do existing tests still pass?
- Are edge cases covered?
- Are tests testing behavior or implementation details?
- Is test coverage adequate for critical paths?

### 3.9 Documentation
- Are complex functions documented?
- Is the README updated if needed?
- Are API changes documented?
- Are breaking changes documented?

### 3.10 Logging & Observability
- Are important operations logged appropriately?
- Are log levels correct (debug vs info vs warn vs error)?
- Is there sufficient context in error logs for debugging?

### 3.11 Accessibility (Frontend/Mobile)
- Are semantic labels present for screen readers?
- Is keyboard navigation supported?
- Are touch targets appropriately sized (48x48dp minimum)?

### 3.12 Backwards Compatibility
- Will this break existing clients/apps?
- Is there a migration path for existing data?
- Is API versioning handled correctly?

### 3.13 Language-Specific Checks

#### Dart/Flutter
- [ ] Widgets `const` where possible?
- [ ] `BuildContext` used after async gaps?
- [ ] Providers properly scoped and disposed?
- [ ] `mounted` checked before `setState` after async?
- [ ] Streams and subscriptions properly cancelled?

#### TypeScript/JavaScript/React
- [ ] Hooks rules followed (no conditional hooks)?
- [ ] Dependencies in `useEffect`/`useMemo`/`useCallback` correct?
- [ ] Proper typing (no `any` without justification)?
- [ ] Cleanup in `useEffect` return?
- [ ] Async operations cancelled on unmount?

#### Go (Golang)
- [ ] Errors properly handled (not ignored with `_`)?
- [ ] `defer` used for cleanup?
- [ ] Goroutines properly managed (no leaks)?
- [ ] Channels properly closed by sender?
- [ ] Context propagated for cancellation?
- [ ] Race conditions avoided?
- [ ] `nil` properly checked for slices, maps, pointers?

#### Python
- [ ] Type hints used consistently?
- [ ] Proper exception handling (not bare `except:`)?
- [ ] Context managers used for resources (`with`)?
- [ ] Mutable default arguments avoided?
- [ ] Proper async/await (no blocking in async)?
- [ ] Proper logging instead of `print()`?

#### Java
- [ ] Resources closed via try-with-resources (no leaked streams/connections)?
- [ ] `Optional` used instead of returning `null` from APIs?
- [ ] Checked exceptions handled meaningfully (not swallowed or rethrown as `RuntimeException` without context)?
- [ ] `equals()` and `hashCode()` overridden together and consistent with `compareTo()`?
- [ ] Collections returned as immutable / defensively copied where mutation would break invariants?
- [ ] Concurrency primitives correct (`volatile`, `synchronized`, `AtomicX`, thread-safe collections); no double-checked locking bugs?
- [ ] Streams used without side effects in intermediate ops; terminal ops not ignored?
- [ ] Nullability annotated (`@Nullable` / `@NonNull`) and respected at boundaries?
- [ ] Dependency injection scopes correct (no singleton holding request-scoped state)?
- [ ] Logging uses parameterized form (`log.info("x={}", x)`) instead of string concatenation?
- [ ] Spring-specific: `@Transactional` placed on public methods, propagation/rollback rules correct, no self-invocation bypassing the proxy?
- [ ] JPA/Hibernate: no N+1 queries, lazy fields not accessed outside session, `@Transactional(readOnly = true)` on read paths?

---

## Phase 4: Business Logic Review

Analyze the changes from a product/business perspective:

1. Does the implementation correctly solve the intended problem?
2. Are there any edge cases not handled?
3. Is the user experience considered (error messages, loading states, empty states)?
4. Are there any business rules that might be violated?
5. Is the feature complete or are there missing pieces?
6. Are there any compliance implications (GDPR, HIPAA, PCI-DSS)?

---

## Phase 5: Summary & Recommendations

Present findings in this format:

### PR Risk Level
`[HIGH/MEDIUM/LOW]` - [Brief justification]

### Changes Overview
[Brief summary of what the PR does - 2-3 sentences]

### Critical Issues (Must Fix Before Merge)

| # | File | Line | Issue | Category |
|---|------|------|-------|----------|
| 1 | path/to/file | 42 | Description | Security/Bug/etc |

For each critical issue, include:
- **Issue**: Description
- **Why it matters**: Impact explanation
- **Current code**: Show problematic snippet
- **Suggested fix**: Show corrected code

### Major Issues (Should Fix)

| # | File | Line | Issue | Category |
|---|------|------|-------|----------|
| 1 | path/to/file | 42 | Description | Category |

### Minor Issues (Nice to Have)

| # | File | Line | Issue | Category |
|---|------|------|-------|----------|
| 1 | path/to/file | 42 | Description | Category |

### Positive Highlights
- [Good practices observed]

### Review Checklist
```
- [ ] No critical security issues
- [ ] No potential crashes or data loss
- [ ] Error handling is adequate
- [ ] Tests cover new functionality
- [ ] No breaking changes (or documented)
- [ ] Performance impact acceptable
- [ ] Code follows project conventions
```

---

**Ask:** "Do you approve proceeding with creating PR comments for these issues? Reply with 'yes' to proceed, 'yes, except #X' to skip specific issues, or let me know if you want to discuss any findings first."

---

## Phase 6: Create PR Comments (After Approval)

Once approved, create inline comments on the PR.

### Step 1: Get Required Information

```bash
# Get repo owner/name
REPO=$(gh repo view --json owner,name --jq '"\(.owner.login)/\(.name)"')

# Get PR number
PR_NUMBER=$(gh pr view --json number --jq '.number' 2>/dev/null)

# If no PR exists, create one
if [ -z "$PR_NUMBER" ]; then
  gh pr create --title "[Title]" --body "[Description]"
  PR_NUMBER=$(gh pr view --json number --jq '.number')
fi

# Get head commit SHA
HEAD_SHA=$(gh api repos/$REPO/pulls/$PR_NUMBER --jq '.head.sha')
```

### Step 2: Calculate Diff Position

The `position` is the line number in the DIFF, not the file.

```bash
# Get diff patch for a file
gh api repos/{owner}/{repo}/pulls/{pr_number}/files \
  --jq '.[] | select(.filename == "path/to/file") | .patch'
```

Position counting:
- Position 1 = first line after `@@` hunk header
- Count ALL lines (`+`, `-`, and context lines)
- Each `@@` hunk starts fresh

### Step 3: Create Inline Comments

Use severity labels:
- `**CRITICAL:**` - Must fix (crashes, security, data loss)
- `**MAJOR:**` - Should fix (bugs, performance, maintainability)
- `**MINOR:**` - Nice to have (style, suggestions)
- `**GOOD:**` - Positive feedback

```bash
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments \
  --method POST \
  --field body="**CRITICAL:** Issue description.

**Current code:**
\`\`\`
problematic code
\`\`\`

**Suggested fix:**
\`\`\`
fixed code
\`\`\`" \
  --field commit_id="{head_sha}" \
  --field path="path/to/file" \
  --field position={diff_position}
```

### Step 4: Fallback to General Comment

Use general PR comment only when:
- Issue spans multiple files
- Issue is about something missing
- Diff position cannot be calculated

```bash
gh pr comment {pr_number} --body "**MAJOR:** General issue description"
```

---

## Phase 7: Verification

After creating comments:

```bash
# List all comments
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments \
  --jq '.[] | "[\(.path):\(.position)] \(.body | split("\n")[0])"'

# Count
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments --jq 'length'
```

Report: "Created X inline comments. Review complete."
