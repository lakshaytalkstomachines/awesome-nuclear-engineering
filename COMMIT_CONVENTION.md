# Commit Convention

This repository uses [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Every commit message, and every pull request title (it becomes the squash-merge commit), follows this format:

```text
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

## Types

| Type       | Use it for                                                                 |
| ---------- | -------------------------------------------------------------------------- |
| `feat`     | Adding a new resource or a new section to the list.                       |
| `fix`      | Fixing a broken link, a wrong description, a typo in an entry, or a bad category. |
| `remove`   | Removing a resource that is dead, abandoned, or no longer belongs.        |
| `docs`     | Changes to documentation other than list entries (README intro, CONTRIBUTING, this file). |
| `style`    | Formatting only: ordering, whitespace, punctuation, lint fixes. No content change. |
| `refactor` | Reorganising sections or moving entries without adding or removing any.   |
| `ci`       | GitHub Actions and other automation (link checks, awesome-lint).          |
| `chore`    | Repository maintenance: hooks, config files, licence, metadata.           |
| `revert`   | Reverting an earlier commit. The body says `This reverts commit <sha>.`   |

## Scopes

The scope is optional. When the change touches one section of the list, use that section's name in lowercase kebab-case, for example `feat(reactor-physics): add OpenMC`. For files other than the list, use the file's short name, such as `docs(contributing)` or `chore(hooks)`.

## Subject line

- Use the imperative mood: "add OpenMC", not "added OpenMC" or "adds OpenMC".
- Start in lowercase and do not end with a period.
- Keep the whole first line at 72 characters or fewer.
- Name the resource or section, so the history can be searched by name.

## Body and footers

- Separate the body from the subject with a blank line and wrap it at 72 characters.
- Explain *why* the change was made when it is not obvious, for example why a resource was removed.
- Reference issues in a footer: `Closes #12` or `Refs #34`.
- Mark a breaking change (such as renaming or removing a whole section that others link to) with `!` after the type or scope and a `BREAKING CHANGE:` footer.

## Examples

```text
feat(simulation-codes): add OpenMC
fix(courses): update dead link for MIT OCW 22.01
remove(simulation-codes): drop unmaintained XYZ simulator

The repository has been archived since 2019 and its download links 404.

Closes #18
docs(contributing): explain the one-item-per-PR rule
refactor!: split "Software" into "Codes" and "Data"

BREAKING CHANGE: anchors to #software no longer exist.
```

## One change per commit

Keep each commit to one logical change. Adding one resource is one `feat` commit; fixing three dead links can be one `fix` commit.

## Local check (optional)

A `commit-msg` hook in [`.githooks/`](.githooks/commit-msg) rejects messages that don't match this convention. Turn it on once per clone:

```sh
git config core.hooksPath .githooks
```

## Keeping this file current

This convention is a living document. The rules for when it must be updated, written for both human and AI contributors, are in [AGENTS.md](AGENTS.md#keeping-the-commit-convention-current).
