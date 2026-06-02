---
name: verify-pr-comments
description: Verify that PR review comments have been properly addressed, then reply to and resolve the threads after explicit user approval. Use as the follow-up to fix-pr-comments — verifies each fix against the original reviewer concern, scores confidence, and resolves GitHub review threads via GraphQL.
---

# Verify PR Comments Command

Verify that PR review comments have been properly addressed, then reply to and resolve the threads after your approval.

## Usage

```bash
# Verify current branch's PR
/verify-pr-comments

# Verify specific PR
/verify-pr-comments --pr 42

# Filter by reviewer
/verify-pr-comments --author octocat

# Filter by date (comments after this date)
/verify-pr-comments --since 2024-01-15

# Preview without resolving (dry run)
/verify-pr-comments --dry-run

# Combined options
/verify-pr-comments --pr 42 --author lead-dev --since 2024-01-01
/verify-pr-comments --pr 42 --dry-run
```

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--pr <number>` | auto-detect | PR number to verify |
| `--author <username>` | all | Filter comments by reviewer username |
| `--since <date>` | all time | Only comments after this date (YYYY-MM-DD) |
| `--dry-run` | off | Show what would be resolved without doing it |

---

## Verification Workflow

The PR review comments have been addressed. Follow this structured approach to verify the fixes and resolve the comments.

---

### Phase 0: Prerequisites Check

Before starting verification:

1. **Verify branch and working tree**:
```bash
git status
git branch --show-current
```

2. **Ensure you have latest changes**:
```bash
git fetch origin
git log --oneline HEAD..origin/$(git branch --show-current) | head -5
```

3. **Get repository context**:
```bash
gh repo view --json owner,name -q '"\(.owner.login)/\(.name)"'
```

4. **Check current CI status**:
```bash
gh pr checks --watch=false
```

5. **Verify you have permission to resolve threads**:
```bash
gh api user -q '.login'
gh pr view --json author -q '.author.login'
```

If any prerequisites fail, stop and inform the user before proceeding.

---

### Phase 1: Fetch All PR Comments

#### 1.1 Get PR Information
```bash
# Get PR number and details
PR_NUMBER=$(gh pr view --json number -q '.number')
gh pr view --json title,headRefName,baseRefName,state,reviews
```

#### 1.2 Fetch All Review Comments (REST API)
```bash
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments --paginate \
  --jq '.[] | {id, path, line: .line, original_line: .original_line, body, user: .user.login, created_at, in_reply_to_id, commit_id: .original_commit_id, diff_hunk}'
```

#### 1.3 Fetch Review Threads with Resolution Status (GraphQL)
```bash
gh api graphql -f query='
query($owner: String!, $repo: String!, $pr: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $pr) {
      reviewThreads(first: 100) {
        nodes {
          id
          isResolved
          isOutdated
          line
          path
          resolvedBy { login }
          comments(first: 10) {
            nodes {
              id
              databaseId
              body
              path
              line
              originalLine
              author { login }
              createdAt
              outdated
            }
          }
        }
      }
    }
  }
}' -f owner='{owner}' -f repo='{repo}' -F pr={pr_number}
```

#### 1.4 Identify Blocking Reviews
```bash
gh pr view {pr_number} --json reviews \
  --jq '.reviews[] | select(.state == "CHANGES_REQUESTED") | {author: .author.login, state, submittedAt}'
```

#### 1.5 Build Comment Inventory

Create a structured list of all comments with:

| Field | Description |
|-------|-------------|
| Comment ID | REST API ID for replies |
| Thread ID | GraphQL ID for resolution |
| File path | Location in codebase |
| Original line | Line number when comment was made |
| Current line | Current line (null if outdated) |
| Author | Who raised the issue |
| Status | resolved/unresolved/outdated |
| Original commit | Commit SHA when reviewed |
| Summary | Brief description of the issue |

**Flag any outdated comments** (where code has moved significantly):
```bash
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments \
  --jq '.[] | select(.position == null) | {id, path, body: .body[0:50]}'
```

---

### Phase 2: Analyze Code Changes for Each Comment

For each unresolved review comment:

#### 2.1 Get Original Context
```bash
# What the reviewer saw (diff hunk from comment)
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments/{comment_id} \
  --jq '{diff_hunk, original_commit_id, original_line, path}'

# Full file at time of review
git show {original_commit_id}:{file_path}
```

#### 2.2 Get Current State
```bash
# Current file content
git show HEAD:{file_path}

# Diff between reviewed version and current
git diff {original_commit_id}..HEAD -- {file_path}
```

#### 2.3 Identify Specific Changes
```bash
# Find commits that touched this file since the review
git log --oneline {original_commit_id}..HEAD -- {file_path}

# Get detailed changes
git show {commit_sha} -- {file_path}
```

#### 2.4 Check for Related Changes
```bash
# Find if similar patterns exist elsewhere (for consistency fixes)
grep -rn "pattern_from_comment" --include="*.{ext}" .

# Check for related files that might need same fix
git diff {original_commit_id}..HEAD --name-only
```

#### 2.5 Document Each Comment

For each comment, record:

```
### Comment #{n}: [Brief title]
- **Thread ID**: {graphql_thread_id}
- **Comment ID**: {rest_comment_id}
- **Author**: @{username}
- **Location**: {file_path}:{line_number}
- **Status**: unresolved / outdated
- **Original Issue**: [What reviewer asked for]
- **Changes Made**: [What code changes address this]
- **Changed Files**: [List of files modified]
- **Related Commits**: [Commit SHAs that address this]
```

---

### Phase 3: Verify Each Fix

For each addressed comment, perform comprehensive verification:

#### 3.1 Correctness
- [ ] Does the fix directly address the reviewer's concern?
- [ ] Is the implementation logically correct?
- [ ] Does it match the reviewer's suggestion (or is the alternative justified)?
- [ ] Are there any new bugs or issues introduced?

#### 3.2 Completeness
- [ ] Was the suggestion fully implemented?
- [ ] If partial, is there a documented reason?
- [ ] Are there similar issues elsewhere that need the same fix?
```bash
# Search for similar patterns that might need same fix
grep -rn "similar_pattern" --include="*.{ext}" . | grep -v "node_modules\|build\|dist"
```

#### 3.3 Side Effects
- [ ] Could this fix break existing functionality?
- [ ] Are there callers/consumers of changed code?
- [ ] Do type signatures still match?
```bash
# Find usages of changed functions/classes
grep -rn "function_or_class_name" --include="*.{ext}" .
```

#### 3.4 Test Verification
- [ ] Do existing tests pass?
```bash
# Run tests for affected files
npm test -- --findRelatedTests {file_path}
# or
pytest {file_path} -v
# or project-specific test command
```
- [ ] Were new tests added for the fix?
- [ ] Is test coverage adequate?
- [ ] Does CI pass on latest commit?
```bash
gh pr checks
```

#### 3.5 Code Quality
- [ ] Does the fix follow project style guidelines?
- [ ] Is it consistent with surrounding code?
- [ ] Is the code readable and maintainable?
- [ ] Are there any linting errors?
```bash
# Run linter on changed files
npm run lint -- {file_path}
# or project-specific lint command
```

#### 3.6 Conflict Detection
- [ ] Does this fix conflict with any other comment's fix?
- [ ] Are there contradictory suggestions that need resolution?
- [ ] If conflicts exist, document the chosen approach and rationale

#### 3.7 Assign Confidence Score

For each fix, assign a confidence level:

| Score | Criteria |
|-------|----------|
| **High** | Exact implementation of suggestion, tests pass, no side effects |
| **Medium** | Alternative approach that addresses concern, tests pass |
| **Low** | Partial fix, minor concerns, or needs discussion |
| **None** | Not fixed, incorrect fix, or introduces new issues |

---

### Phase 4: Summary Report

Present findings in this format:

---

#### PR Comment Verification Report

**PR #[number]**: [PR Title]
**Branch**: [head] -> [base]
**Verified at**: [commit SHA]
**CI Status**: Passing / Failing / Pending

---

##### Overview

| Metric | Count |
|--------|-------|
| Total Comments | X |
| Already Resolved | A |
| Properly Fixed (ready to resolve) | B |
| Fixed with Concerns | C |
| Not Fixed / Incorrect | D |
| Outdated (code moved) | E |
| Conflicting Comments | F |

---

##### Properly Fixed (High Confidence)

| # | Comment | File | Fix Summary | Confidence |
|---|---------|------|-------------|------------|
| 1 | [Original issue summary] | `path:line` | [What was done] | High |
| 2 | ... | ... | ... | High |

<details>
<summary>Detailed Analysis</summary>

**Comment 1** - Thread ID: `{thread_id}`
- **Reviewer**: @{username}
- **Issue**: [Full description of what was requested]
- **Fix Applied**: [Detailed explanation of the fix]
- **Verification**: [How correctness was verified]
- **Tests**: Passing

</details>

---

##### Fixed but Needs Attention (Medium Confidence)

| # | Comment | File | Concern | Confidence |
|---|---------|------|---------|------------|
| 1 | [Original issue] | `path:line` | [What needs attention] | Medium |

<details>
<summary>Detailed Analysis</summary>

**Comment X** - Thread ID: `{thread_id}`
- **Reviewer**: @{username}
- **Issue**: [What was requested]
- **Fix Applied**: [What was done differently]
- **Concern**: [Why this needs attention]
- **Recommendation**: [Suggested action]

</details>

---

##### Partial Fixes (Low Confidence)

| # | Comment | File | What's Done | What's Missing |
|---|---------|------|-------------|----------------|
| 1 | [Original issue] | `path:line` | [Completed part] | [Incomplete part] |

<details>
<summary>Detailed Analysis</summary>

**Comment X** - Thread ID: `{thread_id}`
- **Reviewer**: @{username}
- **Partial Implementation**: [What was done]
- **Still Needed**: [What remains]
- **Reason**: [Why it's partial, if known]

</details>

---

##### Not Properly Fixed

| # | Comment | File | Issue |
|---|---------|------|-------|
| 1 | [Original issue] | `path:line` | [What's wrong/missing] |

<details>
<summary>Detailed Analysis</summary>

**Comment X** - Thread ID: `{thread_id}`
- **Reviewer**: @{username}
- **Expected**: [What should have been done]
- **Actual**: [Current state]
- **Problem**: [Why fix is incorrect/missing]

</details>

---

##### Outdated Comments (Code Moved)

| # | Comment | Original Location | Current Location | Status |
|---|---------|-------------------|------------------|--------|
| 1 | [Issue] | `old/path:line` | `new/path:line` or N/A | [Addressed/Still relevant] |

---

##### Conflicting Comments

| Comments | Conflict Description | Chosen Approach |
|----------|---------------------|-----------------|
| #X vs #Y | [What conflicts] | [Which was implemented and why] |

---

##### Quality Metrics

| Metric | Value |
|--------|-------|
| Direct implementations (exact match) | X |
| Alternative approaches | Y |
| Lines changed for fixes | Z |
| New tests added | N |
| Files affected | M |

---

##### Recommendations

1. **Before resolving**: [Any pre-conditions]
2. **Additional improvements**: [Optional enhancements noticed]
3. **For reviewer**: [Anything reviewer should re-check]
4. **Technical debt**: [Any shortcuts taken that should be addressed later]

---

#### Interactive Options

**Choose an action:**

| Command | Description |
|---------|-------------|
| `yes` | Resolve all High Confidence fixes |
| `yes all` | Resolve High + Medium Confidence fixes |
| `show {number}` | Show full diff for comment #{number} |
| `test {number}` | Run tests related to comment #{number} |
| `skip {number}` | Exclude comment #{number} from resolution |
| `discuss {number}` | Add a discussion reply instead of resolving |
| `list pending` | Show all comments not being resolved |
| `proceed` | Execute resolution after review |

**Current selection**: [List comments that will be resolved based on user choice]

---

### Phase 5: Resolve Comments (After Approval)

#### 5.1 Pre-Resolution Checklist
- [ ] User has approved the resolution list
- [ ] CI is passing
- [ ] No merge conflicts
- [ ] All high-confidence fixes verified

#### 5.2 Reply and Resolve Each Thread

For each approved comment:

**Step 1: Post Reply**
```bash
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments/{comment_id}/replies \
  --method POST \
  -f body="[Reply message]"
```

**Step 2: Resolve Thread**
```bash
gh api graphql -f query='
mutation ResolveThread($threadId: ID!) {
  resolveReviewThread(input: {threadId: $threadId}) {
    thread {
      id
      isResolved
    }
  }
}' -f threadId='{thread_id}'
```

#### 5.3 Reply Templates

Use appropriate template based on fix type:

**Direct Fix (High Confidence)**:
```
Fixed in {commit_sha}.

{Brief description of what was changed}
```

**Alternative Approach (Medium Confidence)**:
```
Addressed with a slightly different approach:

{Explanation of what was done differently and why}

Let me know if you'd prefer the original suggestion instead.
```

**Partial Fix (Low Confidence)**:
```
Partially addressed:
- {What was done}
- {What wasn't done and why}

{Reason for partial implementation, if any}
```

**Won't Fix (with justification)**:
```
After consideration, keeping the current implementation because:

{Detailed reasoning}

Happy to discuss further if you disagree.
```

**Needs Discussion**:
```
I have a question about this suggestion:

{Question or clarification needed}

{Optional: what you've done so far}
```

#### 5.4 Batch Resolution (for many comments)

```bash
# Create array of thread IDs to resolve
THREADS_TO_RESOLVE=("thread_id_1" "thread_id_2" "thread_id_3")

for thread_id in "${THREADS_TO_RESOLVE[@]}"; do
  echo "Resolving thread: $thread_id"
  gh api graphql -f query='
  mutation ResolveThread($threadId: ID!) {
    resolveReviewThread(input: {threadId: $threadId}) {
      thread { isResolved }
    }
  }' -f threadId="$thread_id"
done
```

#### 5.5 Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `Thread already resolved` | Someone else resolved it | Skip, log as already done |
| `Permission denied` | Not author/maintainer | Ask user with permission to resolve |
| `Thread not found` | Invalid ID or deleted | Remove from list, continue |
| `Rate limited` | Too many API calls | Wait and retry with backoff |

```bash
# Check if thread is already resolved before attempting
gh api graphql -f query='
query($threadId: ID!) {
  node(id: $threadId) {
    ... on PullRequestReviewThread {
      isResolved
      resolvedBy { login }
    }
  }
}' -f threadId='{thread_id}'
```

#### 5.6 Post-Resolution Actions

After resolving comments:

1. **Verify resolution status**:
```bash
gh api graphql -f query='
query($owner: String!, $repo: String!, $pr: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $pr) {
      reviewThreads(first: 100) {
        nodes {
          isResolved
          path
        }
      }
    }
  }
}' -f owner='{owner}' -f repo='{repo}' -F pr={pr_number} \
--jq '.data.repository.pullRequest.reviewThreads.nodes | group_by(.isResolved) | map({resolved: .[0].isResolved, count: length})'
```

2. **Re-request review if there was a blocking review**:
```bash
# Get reviewers who requested changes
BLOCKING_REVIEWERS=$(gh pr view {pr_number} --json reviews \
  --jq '[.reviews[] | select(.state == "CHANGES_REQUESTED") | .author.login] | unique | .[]')

# Re-request review
for reviewer in $BLOCKING_REVIEWERS; do
  gh pr edit {pr_number} --add-reviewer "$reviewer"
done
```

3. **Post summary comment on PR**:
```bash
gh pr comment {pr_number} --body "## Review Comments Addressed

Resolved **X** review comments:
- High confidence fixes: A
- Medium confidence fixes: B

**Remaining unresolved**: C comments (see thread for details)

Ready for re-review. @{reviewer}"
```

---

### Phase 6: Final Summary

After all resolutions:

```
### Resolution Complete

**Resolved**: X comments
**Skipped**: Y comments (reasons listed above)
**Errors**: Z (if any)

**Next Steps**:
1. [Any remaining actions needed]
2. [Re-review status]
3. [Merge readiness]
```

---

## Error Recovery

If the process fails at any point:

1. **Log current state**: Note which comments were processed
2. **Check partial resolutions**: Some may have succeeded
3. **Retry failed items**: Use the thread IDs that failed
4. **Manual fallback**: Provide GitHub web UI links for manual resolution

```bash
# Generate web UI links for manual resolution
echo "https://github.com/{owner}/{repo}/pull/{pr_number}/files"
```

---

## Notes

- **Thread ID vs Comment ID**: Thread ID (GraphQL) is for resolution; Comment ID (REST) is for replies
- **Outdated comments**: May need to find new location or mark as obsolete
- **Permission**: Only PR author and maintainers can resolve threads
- **Rate limits**: GitHub API has rate limits; batch operations may need delays

---

## Use Cases

### After Addressing Review Feedback
```bash
# Made fixes, now verify and resolve
/verify-pr-comments
```

### Focus on Specific Reviewer
```bash
# Only verify comments from tech lead
/verify-pr-comments --author tech-lead
```

### Verify Recent Comments Only
```bash
# Skip old resolved issues, focus on recent feedback
/verify-pr-comments --since 2024-01-20
```

### Preview Before Resolving
```bash
# See what would happen without committing
/verify-pr-comments --dry-run
```

## Troubleshooting

### "No PR found for current branch"
```bash
# Specify PR number directly
/verify-pr-comments --pr 42
```

### "No unresolved comments found"
All comments are already resolved. Try removing filters to see all.

### "No write access"
You can view verification results but cannot resolve comments.
Contact repository admin for write access.

### "Thread already resolved"
Someone else resolved the comment. The command will skip it and continue.

### "Rate limited"
Too many API calls. Wait a moment and retry, or resolve remaining comments manually.

## Prerequisites

- **GitHub CLI** (`gh`) installed and authenticated
- Be in a git repository with GitHub remote
- Have a PR with review comments
- Have write access to resolve threads (PR author or maintainer)

Launch the verify-pr-comments agent to begin.
