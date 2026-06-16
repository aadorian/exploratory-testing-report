# Contributing

Thank you for contributing to **exploratory-testing-report**. This project provides a Cursor skill, report template, and sample ET session documentation.

## Ways to contribute

- Improve the skill instructions in `.cursor/skills/exploratory-testing-report/`
- Refine the report template or add filled examples
- Fix typos or clarify README documentation
- Report bugs or suggest enhancements via [GitHub Issues](https://github.com/aadorian/exploratory-testing-report/issues)

## Development setup

1. Fork and clone the repository
2. Copy the skill into your Cursor project or personal skills folder (see [README.md](README.md))
3. Test by asking Cursor to generate a report from sample session notes

## Commit messages

We follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <description>

[optional body]
```

### Types

| Type | When to use |
|------|-------------|
| `feat` | New skill behavior, template fields, or user-visible capability |
| `fix` | Bug fix in skill, template, or docs |
| `docs` | README, CONTRIBUTING, examples only |
| `chore` | Tooling, GitHub templates, housekeeping |
| `refactor` | Restructure without behavior change |

### Scopes

| Scope | Area |
|-------|------|
| `skills` | `.cursor/skills/exploratory-testing-report/` |
| `template` | `templates/` |
| `examples` | Sample filled reports |
| `github` | `.github/` issue and PR templates |

### Examples

```text
feat(skills): add severity column to defects section
docs: clarify observations table rules in README
chore(github): add bug report issue template
fix(template): correct date format placeholder
```

## Pull requests

1. Create a branch from `main`
2. Keep changes focused
3. Use conventional commit messages
4. Open a PR with a clear summary and test plan (how you verified the skill or template)

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). Be respectful and constructive in all interactions.
