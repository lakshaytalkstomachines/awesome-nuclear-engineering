# Contributing

Thanks for helping make this list better! Please read these guidelines before opening a pull request. Following them keeps the list consistent and makes reviews fast.

## What belongs here

This is a curated list, not a collection of every link on the topic. Add a resource only if it is genuinely useful to nuclear engineers, students, or researchers, and if you would recommend it yourself. Good candidates include textbooks, courses, open-source codes and tools, datasets, standards, journals, and communities.

Please don't add:

- Resources that are paywalled with no meaningful free access, unless they are a widely recognised standard reference.
- Abandoned or unmaintained projects, broken links, or link shorteners.
- Promotional content, affiliate links, or your own work without a clear case for why it stands out.
- Duplicates of something already on the list.

## Entry format

Each entry is a single list item in this form:

```markdown
- [Resource Name](https://link.to/resource) - Short description of what it is and why it is useful.
```

- Use the resource's official name, and link to its canonical page (prefer `https`).
- Separate the link and description with ` - ` (space, hyphen, space).
- Start the description with a capital letter and end it with a period.
- Keep the description short and factual; one sentence is usually enough. Avoid marketing words like "best" or "amazing".
- Put the entry in the most relevant section, and keep the section's existing order (alphabetical unless the section says otherwise).
- If a new section is needed, add it to the table of contents as well.

## Pull request rules

- **One item per pull request.** This keeps discussion focused and makes each addition easy to review or revert. Fixes to existing entries (typos, dead links) can be grouped.
- Write the title and commit messages following the [commit convention](COMMIT_CONVENTION.md), for example `feat(simulation-codes): add OpenMC` or `fix(courses): update dead link for MIT OCW 22.01`. The title becomes the squash-merge commit.
- In the pull request description, briefly explain why the resource deserves a place on the list.
- Search existing issues and pull requests first to make sure the resource has not already been suggested.

## Checks before submitting

Please run these locally before opening your pull request:

1. **Lint the list** with [awesome-lint](https://github.com/sindresorhus/awesome-lint):

   ```sh
   npx awesome-lint
   ```

2. **Check that every link works**, for example with [markdown-link-check](https://github.com/tcort/markdown-link-check):

   ```sh
   npx markdown-link-check README.md
   ```

   Fix or remove any link that reports as dead before submitting. A scheduled workflow also scans the list weekly and opens an issue for any dead links it finds.

3. Read through the rendered Markdown on GitHub to make sure your entry looks right.

## Reporting problems

To suggest a resource without opening a pull request, use the **Suggest a resource** issue template. If you find a broken link, an outdated resource, or something that no longer belongs on the list, use the **Report a broken or outdated link** template or open a pull request that fixes it.

## License

By contributing, you agree that your contributions will be licensed under the same [license](LICENSE) as this project (Apache License 2.0).
