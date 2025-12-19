**Presentation** : Husky is a git hook manager for JS/TS projects. Git hooks are actions that can be fired on git events (commit, push, ...).

Key benefits in the context of Transcendence are:
- quality: automatically runs formatters, linters and tests before commits or pushs. prevents bad commits before they reach the remote repository.
- quality: ensure the standard is respected acros team

Husky relies on git hooks

# Installation and configuration

Husky is installed at the project root.
It consists of following dev dependencies:
- `husky` (v9)
- `lint-staged` : ensures that checks run only on filed being commited
- `@commitlint/cli` : checks commit message
- `@commitlint/config-conventional` : set of rules for commits

Hooks are defined in `.husky` at project root.
Commit lint rules are defined in `commitlint.config.js` at project root

# Use cases

## `pre-commit` checks

- currently only run tests

## `prepare-commit-msg`

- supposed to add a list of modified files. To debug

## `commit-msg` checks

Our commit messages should be formatted in a conventional way, following schema
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**type** can be one of:
- `feat` adds a new feature
- `fix` solved a bug
- `refactor` 
- `style`
- `test` changes tests
- `chore` any maintenance task
- `revert`

> [!NOTE] 
> For the moment we don't follow strict semantic versioning for API docs.

## Do's & Don'ts

| ✅ Do | ❌ Don't |
| :--- | :--- |
| Rely on conventional commit rules |  |

## Resources

| Type | Ressource | Notes |
| :---: | :--- | :--- |
| 📄 | [Official Husky Docs](https://typicode.github.io/husky/) | Basic |
| 📦  | [config-conventional](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional) | Conventional config |
| 💡 | [Conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) | Rules of commit messages |

Legend: 📄 Doc, 📘 Book, 🎥 Video, 💻 GitHub, 📦 Package, 💡 Blog
