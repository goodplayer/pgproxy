# Development Guidelines

These guidelines apply to all developers and LLM coding agents (Claude Code, pi agent, etc.) working in this repository (pgproxy, a Go project).

## 1. Language Policy

1. **All documentation, code comments, doc comments, commit messages, PR titles/descriptions, and issue discussions must be written in English.**
2. When touching existing non-English documentation or comments, translate the parts you modify into English; do not add new non-English content.

## 2. Branching Strategy

1. `master` is the trunk branch and must always remain buildable with tests passing.
2. **Every feature must be developed in its own branch.** Committing or pushing directly to `master` is forbidden.
3. Branch naming convention:
   - `feature/<short-description>` — new features
   - `fix/<short-description>` — bug fixes
   - `refactor/<short-description>` — refactoring
   - `docs/<short-description>` — documentation changes
4. Create new branches from the latest `origin/master`:
   ```bash
   git fetch origin
   git checkout -b feature/my-feature origin/master
   ```
5. One branch, one concern. If you spot an unrelated problem, open a separate branch for it instead of smuggling the fix into the current change.

## 3. Commits and Change Documentation

1. Keep commits small and focused; one logical change per commit. Commit messages should be short imperative titles in Conventional Commits form (`feat: ...`, `fix: ...`, `refactor: ...`, `test: ...`, `docs: ...`, `chore: ...`).
2. **This repository merges PRs with squash on GitHub, so intermediate commit messages are discarded on merge. Do not rely on git history as the record of a change.**
3. **Record change details in documentation, not in git commits.** Every PR that changes behavior must update `ChangeLog.md` with what changed, why, and how it was verified; update `README.md` or relevant docs when user-visible behavior or usage changes. The documentation is the persistent changelog — the squashed commit may just carry the PR title.
4. Before pushing, the following local checks must pass:
   ```bash
   gofmt -l .          # no output
   go vet ./...
   go build ./...
   go test ./...
   ```

## 4. GitHub Code Review and Merging

1. When a feature branch is done, **push the branch to GitHub and open a Pull Request**. GitHub is the only entry point for code review and merging.
2. The PR description must state (in English): motivation, implementation highlights, and how to verify (test commands / manual steps).
3. Review happens on the GitHub PR; keep discussion and review feedback in the PR.
4. Merge conditions: at least one reviewer approval and all CI checks green.
5. **Merging is performed by GitHub** (squash merge, per repository settings). Never merge a feature branch into `master` locally and push.
6. Delete the remote feature branch after merge.

## 5. Go Coding Standards

1. Code must be formatted with `gofmt`/`goimports`.
2. Handle errors explicitly; never ignore returned `error` values. Wrap errors with distinguishable context (`fmt.Errorf("...: %w", err)`).
3. New or changed logic must come with tests; prefer table-driven tests in the corresponding package's `_test.go` files.
4. Exported types and functions require doc comments (in English).
5. Changes to core paths (protocol handling, SQL translator) must include tests or verification notes covering MySQL/PostgreSQL protocol behavior.

## 6. Rules for LLM Coding Agents

1. Read this file (`AGENTS.md`) before starting work and follow all of the processes above.
2. Only make the changes the task requires. If additional work seems necessary, list it and discuss first — do not just do it.
3. When semantics or behavior are uncertain, look it up and verify before acting.
4. Before delivering, run the local checks listed in section 3 yourself and report the results in the PR/reply.
5. All output you author (comments, docs, changelog entries) is in English.

