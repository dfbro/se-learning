# 📚 Git Commit Message Cheat Sheet

> A quick reference for writing clean and consistent Git commit messages using the **Conventional Commits** specification.

---

# 📝 Commit Message Format

## Basic

```text
<type>: <short description>
```

Example:

```text
feat: add user authentication
fix: resolve Docker build failure
docs: update README
```

## With Scope (Optional)

```text
<type>(scope): <short description>
```

Example:

```text
feat(auth): add OAuth login
fix(api): validate request body
docs(readme): update installation guide
```

---

# 🚀 Commit Types

## ✨ feat

**Use when:** Adding a new feature.

```text
feat: add dark mode
```

---

## 🐛 fix

**Use when:** Fixing a bug.

```text
fix: prevent application crash
```

---

## 📖 docs

**Use when:** Documentation changes only.

```text
docs: update README
```

---

## 🎨 style

**Use when:** Formatting changes that do **not** affect code behavior.

Examples:
- Formatting
- Indentation
- Whitespace
- Missing semicolons

```text
style: format source code
```

---

## ♻️ refactor

**Use when:** Improving code structure **without changing functionality**.

```text
refactor: simplify authentication logic
```

---

## ⚡ perf

**Use when:** Improving performance.

```text
perf: optimize database queries
```

---

## ✅ test

**Use when:** Adding or updating tests.

```text
test: add integration tests
```

---

## 📦 build

**Use when:** Changing the build system or dependencies.

Examples:
- npm
- Gradle
- Maven
- Docker image
- Build scripts

```text
build: upgrade Node.js version
```

---

## 🤖 ci

**Use when:** Changing CI/CD configuration.

Examples:
- GitHub Actions
- GitLab CI
- Jenkins
- Azure Pipelines

```text
ci: add GitHub Actions workflow
```

---

## 🔧 chore

**Use when:** General maintenance tasks that aren't features or fixes.

Examples:
- Update dependencies
- Rename files
- Clean unused code

```text
chore: update dependencies
```

---

## ⏪ revert

**Use when:** Reverting a previous commit.

```text
revert: revert login feature
```

---

# 💥 Breaking Changes

If your commit introduces a breaking change:

```text
feat!: remove legacy authentication API
```

or

```text
feat(api)!: remove legacy endpoint
```

---

# ✅ Good Commit Messages

```text
feat: add password reset feature

fix: handle empty input correctly

docs: improve installation guide

refactor: extract database helper

perf: reduce API response time

test: add user service tests

build: upgrade Gradle to 9.0

ci: cache dependencies in GitHub Actions

style: apply formatter

chore: remove unused assets
```

---

# ❌ Bad Commit Messages

```text
fix

update

changes

asdf

commit

work

done
```

---

# 💡 Best Practices

- Use the imperative mood:
  - `add`
  - `fix`
  - `update`
  - `remove`

- Keep the description short (around 50 characters).

- Don't end the description with a period.

- Use lowercase unless proper nouns are required.

- Make each commit represent **one logical change**.

---

# 📌 Quick Reference

| Type | Purpose |
|------|---------|
| ✨ `feat` | New feature |
| 🐛 `fix` | Bug fix |
| 📖 `docs` | Documentation |
| 🎨 `style` | Formatting only |
| ♻️ `refactor` | Code restructuring |
| ⚡ `perf` | Performance improvements |
| ✅ `test` | Tests |
| 📦 `build` | Build system & dependencies |
| 🤖 `ci` | CI/CD configuration |
| 🔧 `chore` | Maintenance |
| ⏪ `revert` | Revert previous commit |

---

Happy committing! 🚀