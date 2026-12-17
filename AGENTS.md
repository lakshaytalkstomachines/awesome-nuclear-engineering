# Agent Instructions

Instructions for AI coding agents (Claude Code, Codex, Copilot, Cursor and others) working in this repository. Human contributors are welcome to follow them too.

## Commit messages

Every commit and pull request title must follow [COMMIT_CONVENTION.md](COMMIT_CONVENTION.md). Read it before your first commit in a session. If the `commit-msg` hook is available, enable it with `git config core.hooksPath .githooks` so mistakes are caught locally.

## Keeping the commit convention current

`COMMIT_CONVENTION.md` must describe how this repository actually works. Update it **in the same pull request** as the change that makes it out of date. Check this list before you open a pull request. Update the convention when your change:

1. **Adds, renames, or removes a section of the list.** Section names are used as scopes, so update the scope examples if they mention that section.
2. **Introduces a kind of change no existing type describes.** Add the type to the Types table *and* to `TYPES` in `.githooks/commit-msg`. Do not invent a type in a commit message without adding it here first.
3. **Adds or changes automation that reads commit messages** (changelog or release tooling, commitlint, a CI check on PR titles). Document the new rule and keep the hook, the CI config, and the convention in agreement.
4. **Changes the merge strategy** (for example, from squash-merge to merge commits), since that changes whether the PR title or each commit is what lands on the main branch.
5. **Changes contribution rules that the convention refers to**, such as the one-item-per-PR rule in `CONTRIBUTING.md`.
6. **Follows a maintainer's request** in an issue, a review, or a direct instruction to change how commits are written.

Also update it if you notice that recent history on the default branch consistently uses a pattern the convention doesn't describe. Check with `git log --oneline -30`, and raise it in your pull request rather than silently rewriting the rules.

When you update the convention:

- Commit the change as `docs(commit-convention): <what changed>`, separately from other work in the same pull request.
- Keep the Types table, the `TYPES` list in `.githooks/commit-msg`, and the examples in sync with each other.
- Mention the update in the pull request description so a maintainer reviews it on purpose.

Do **not** update the convention for an ordinary resource addition, link fix, or typo fix: those are what the convention is for, not reasons to change it.

## Other rules

- Follow [CONTRIBUTING.md](CONTRIBUTING.md) for entry format and pull request rules, if present.
- Work on a branch and open a pull request; don't push to the default branch.
