<div align="center">
  <h1>PR Review</h1>
  <p>An agent skill for reviewing pull requests against any target/base branch, verifying specs from PR descriptions or GitHub issues, project standards, automated checks, and submitting feedback or applying fixes. <a href="skills/pr-review/SKILL.md">Read the skill</a></p>
</div>

Run a structured, repeatable pull request review across Trunk-Based Development (`main`/`master`), Git Flow (`dev`), or custom base branches without hardcoding repository conventions.

## Install

Install for Claude Code, Codex, Antigravity CLI, or another [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

```sh
npx skills add eduardo-de-bastiani/pr-review-skill
```

## Usage

Ask your agent to use `pr-review` on your current branch or target PR. If your agent supports skill slash commands, type `/pr-review`.

At the end of the review, the skill asks how you want to proceed: submit inline feedback to GitHub, fix issues locally and re-run checks, or merge into the base branch (via PR or local merge).

## Features

- Dynamic base-branch resolution supporting Trunk-Based Development (`main`/`master`), Git Flow (`dev`), and open PR target branches.
- Multi-tier specification retrieval from branch names, PR descriptions, commit history, and GitHub issues (via GitHub MCP or `gh` CLI).
- Automatic detection and execution of project linters, typecheckers, and test suites across Node/TS, Python, Go, and Rust.
- Optional conformance checks against project docs (`CONTEXT.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`) only when present.
- Structured review reports with GitHub-ready suggestion blocks saved locally to `.reviews/` (automatically excluded via `.git/info/exclude` when not already ignored).
- Interactive post-review actions to submit GitHub reviews, apply local fixes, or merge via PR/local workflow.

## License

[MIT](LICENSE).
