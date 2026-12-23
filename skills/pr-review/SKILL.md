---
name: pr-review
description: Review pull requests against the repository's target/base branch (e.g., main, master, or dev), verifying specs from PR descriptions or GitHub issues, project standards, automated test/lint status, and submitting feedback or applying fixes.
---

## Overview

Modular, automated pull request review workflow compatible with AI coding agents (Antigravity, Claude Code, GitHub Copilot, Codex, Cursor). Evaluates working/feature branches against the project's base branch (e.g., trunk `main`/`master` in Trunk-Based Development, `dev` in Git Flow, or the PR's configured target branch) across four pillars:
1. **Spec Alignment**: Task description and acceptance criteria from the PR description and/or GitHub issues.
2. **Project Standards**: Optional project docs when present (e.g., `CONTEXT.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`) and clean architecture.
3. **Automated Verification**: Local execution of linters, typecheckers, and test suites.
4. **Actionable Feedback**: Conventional comments with GitHub-ready suggestion blocks and interactive resolution choices.

---

## Process

### 1. Repository & Branch Inspection

1. Identify the active git repository root:
   ```bash
   git rev-parse --show-toplevel
   ```
2. Detect the current branch (or target PR if invoked while on the base/trunk branch):
   ```bash
   git branch --show-current
   ```
   - If currently on the base/trunk branch without a working branch checked out, resolve the PR/branch to review (e.g., via `gh pr checkout <number>` or inspect the PR diff directly via `gh pr diff` / MCP `pull_request_read`).
3. Resolve and update the base branch (`<base-branch>`):
   - Determine `<base-branch>` in priority order:
     1. Explicit base branch specified by the user, or the open PR's target branch (`gh pr view --json baseRefName -q .baseRefName` or MCP `pull_request_read`).
     2. Repository default/trunk branch (`git symbolic-ref refs/remotes/origin/HEAD`, e.g., `main` or `master` in Trunk-Based Development), or `dev` if the project uses a `dev`-branch workflow.
   - Fetch and set `<base-ref>` (typically `origin/<base-branch>`):
     ```bash
     git fetch origin <base-branch>
     ```
4. Check branch naming (only when a convention is documented):
   - Check if the repository defines a branch naming rule (e.g., in optional files like `CONTRIBUTING.md` or `CODING_STANDARDS.md`).
   - If a rule is documented and violated, flag **Branch Naming Violation** (`[WARNING]` or `[BLOCKER]` depending on project standards).
   - If no convention is documented (common in Trunk-Based Development), do **not** flag a violation; simply extract `<issue-number>` if the branch name happens to contain one (e.g., `feat/97-sign-up-screen`).
5. Capture git diff and commit log:
   ```bash
   git diff <base-ref>...HEAD
   git log <base-ref>..HEAD --oneline
   ```
   (Or use `gh pr diff <pullNumber>` / MCP `pull_request_read` when reviewing a remote PR directly.)
   Confirm diff is non-empty before proceeding.

---

### 2. Task Specification Retrieval

Retrieve the task specification via GitHub integrations (GitHub MCP server or `gh` CLI) using the following multi-tier fallback strategy:

1. **Tier 1 (Branch Number)**: Extract an issue number from the branch name, if present.
2. **Tier 2 (PR Description & Commit Messages)**: Check the open PR's title/body (`gh pr view` or MCP `pull_request_read`) and scan commit messages in the diff for `#<number>`, `Fixes #<number>`, or `Closes #<number>`. In Trunk-Based Development and small-batch workflows, a PR description (or clear commit history) can serve as the specification even when no GitHub issue exists.
3. **Tier 3 (Tool / CLI Search)**: If no linked issue is found and the PR description lacks sufficient context, query GitHub issues using:
   - MCP: `search_issues` or `list_issues` with keywords from branch name slug, PR title, or commit subjects.
   - Or GitHub CLI: `gh issue list --search "<keywords>"`
4. **Tier 4 (User Query)**: If neither a GitHub issue nor the PR/commit description provides enough context to determine requirements, prompt the reviewer directly:
   *"Could not determine the specification or matching GitHub issue for this change. Please provide the issue/PR number, link, or expected behavior."*

If a linked issue is identified, fetch its specification:
- MCP: call `issue_read(issueNumber, repo, owner)`
- CLI: `gh issue view <issueNumber>`
Extract the title, description, user story, acceptance criteria, and edge cases.

---

### 3. Automated Health & CI Checks

Dynamically detect and run project-defined checks in the repository root or component directory:

- **Node / JavaScript / TypeScript** (`package.json`):
  - Check for scripts: `lint`, `typecheck` / `tsc`, `test`.
  - Execute using detected package manager (e.g., `npm run lint`, `npm run typecheck`, `npm test`).
- **Python** (`pyproject.toml`, `setup.cfg`, `requirements.txt`):
  - Check for linter: `ruff check .` or `flake8`.
  - Check for test runner: `pytest`.
- **Go** (`go.mod`):
  - `go test ./...` and `golangci-lint run`.
- **Rust** (`Cargo.toml`):
  - `cargo check`, `cargo test`, `cargo clippy`.

Record all outputs, test counts, failures, and exit codes for the final report.

---

### 4. Code Standards & Architecture Review

Analyze the diff against project standards and best practices:

1. **Spec Alignment**:
   - Are all acceptance criteria implemented?
   - Is there scope creep (features added that were not requested)?
   - Are edge cases specified in the issue properly handled?
2. **Ubiquitous Language & Domain Models**:
   - Check if the project has optional domain/standards files (e.g., `CONTEXT.md`, `docs/domain.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`).
   - When present, verify terminology in variables, types, and UI strings matches required naming (e.g., avoiding forbidden synonyms).
3. **Architecture & Clean Code**:
   - Check adherence to project structure (e.g., feature encapsulation, layered router -> service -> repo).
   - Check for security issues: hardcoded secrets, API tokens, sensitive data logged to console.
   - Check for Fowler smells: duplicated code, dead code, oversized functions, missing error boundaries.
4. **Categorize Every Finding**:
   - `[BLOCKER]`: Critical bugs, unmet requirements from the issue, failing tests/lints, security leaks, breaking changes.
   - `[WARNING]`: Maintainability issues, missing edge-case unit tests, branch naming non-conformance (only when a project convention is documented).
   - `[NITPICK]`: Minor style, formatting, or optional refactoring.
   - `[PRAISE]`: Well-implemented logic, clean patterns, or thorough tests.

---

### 5. Report Generation

1. **Present Report**: Output the complete structured review report directly in the agent's chat or document/artifact view.
2. **Save Local Copy**: Save to `.reviews/review-<identifier>.md` (e.g., `review-#<issue-number>.md`, `review-pr-<pullNumber>.md`, or sanitized branch name) for offline reference across sessions.
   - Ensure `.reviews/` is git-ignored so reports are not committed by accident: if `git check-ignore -q .reviews/` fails, append `.reviews/` to `$(git rev-parse --git-path info/exclude)` (keeps the ignore local without modifying the repository's `.gitignore`; works in both regular repos and worktrees).

#### Report Template

```markdown
# PR Review: <branch-name> (Issue #<number> | PR #<pullNumber>)
**Base Branch:** <base-ref> | **Status:** [Approved | Changes Requested]

## 1. Task Summary & Diff Scope
- **Reference:** <Issue #<number> / PR #<pullNumber>> — <title>
- **Objective:** <brief summary of requirements>
- **Implemented:** <brief summary of what the author created/changed>

## 2. Automated Checks Status
- **Linter:** [Pass / Fail / Skipped]
- **Typecheck:** [Pass / Fail / Skipped]
- **Tests:** [Pass / Fail / Skipped] (<details of failures if any>)

## 3. Specification & Acceptance Criteria
- [x] <Requirement 1>: Implemented in `<file>`
- [ ] <Requirement 2>: Missing or incomplete

## 4. Standards & Architecture Conformance
- **Domain Language / Docs:** [Compliant / Non-compliant / N/A (no docs)]
- **Architecture / Conventions:** [Compliant / Non-compliant]
- **Branch Naming:** [Valid / N/A (no documented rule) / Invalid: <details>]

## 5. Required Action Items
- [ ] <Action item 1>
- [ ] <Action item 2>

## 6. Detailed Code Findings & GitHub Comments

### <SEVERITY> `<path/to/file>:<startLine>-<endLine>`
**Issue:** <Explanation of the problem and rationale>
**GitHub Suggestion:**
```suggestion
<exact code replacement>
```
```

---

### 6. Interactive Post-Review Actions

At the end of the review, prompt the reviewer to choose one of three actions:

```markdown
Review complete. How would you like to proceed?
1. Submit review to GitHub (post inline comments and submit review via MCP or gh CLI).
2. Fix issues locally in this branch (apply fixes, re-run tests, and offer to merge into <base-branch>).
3. Merge into <base-branch> (via PR or local merge, available only if 0 blockers and all tests pass).
```

#### Action Execution Details

- **If Option 1 (Submit to GitHub)**:
  - **Via GitHub MCP**:
    1. Create review: `pull_request_review_write(method: "create", owner, repo, pullNumber)`
    2. Add inline comments: `add_comment_to_pending_review(owner, repo, pullNumber, path, line, startLine, side: "RIGHT", body)`
    3. Submit review: `pull_request_review_write(method: "submit_pending", event: "REQUEST_CHANGES" | "APPROVE", body)`
  - **Via GitHub CLI (`gh`)**:
    - `gh pr review <pullNumber> --request-changes --body "<summary>"` or `--approve`
    - Or add comments using `gh api` or `gh pr comment`.

- **If Option 2 (Fix locally)**:
  1. Apply code modifications to resolve all blockers and warnings.
  2. Re-run automated tests and linter.
  3. When all checks pass, ask reviewer:
     *"All fixes have been applied and verified. Would you like to merge this change into `<base-branch>`?"*

- **If Option 3 (Merge into `<base-branch>`)**:
  - **Prerequisite**: Zero `[BLOCKER]` items and all automated checks green.
  - **Via PR (preferred when an open PR exists or `<base-branch>` is protected, e.g., in Trunk-Based Development)**:
    - Merge using the repository's configured strategy (`gh pr merge <pullNumber> --squash|--merge|--rebase` or MCP `merge_pull_request`).
  - **Local merge (when working without a PR on an unprotected `<base-branch>`)**:
    - Checkout `<base-branch>`, pull latest `origin/<base-branch>`, merge the working branch, and verify build/tests.
