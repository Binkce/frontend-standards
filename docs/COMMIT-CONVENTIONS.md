# Commit Conventions

Defines how a commit message is written and what belongs in a single commit. Read it before committing.

## 1. Subject line

A fixed vocabulary for the start, so no time is spent choosing it, then a short description of what changed:

```
<Verb> <category>: <what changed>
```

Imperative mood, sentence case, no trailing period, 72 characters at most. The description names the thing touched, in the words a reader would search the history for: `git log --grep` and `git blame` only work when a subject says more than its category. No issue number, no prefix taxonomy.

### 1.1. Verbs

| Verb       | Use                                          |
|:-----------|:---------------------------------------------|
| `Add`      | something that did not exist before          |
| `Update`   | something that existed and changed           |
| `Fix`      | something that was wrong                     |
| `Remove`   | something deleted and not replaced           |
| `Refactor` | structure reworked, behaviour left identical |

A rename is an `Update`. There is no `Rename` verb.

### 1.2. Categories

| Category        | Covers                                          |
|:----------------|:------------------------------------------------|
| `features`      | What the user can do                            |
| `design`        | What the user sees                              |
| `format`        | Whitespace only, `git diff -w` comes back empty |
| `config`        | Build, lint, TypeScript, IDE, dependencies      |
| `documentation` | Files under `docs/`, `AGENTS.md`, `README.md`   |
| `assets`        | Fonts, icons, logos, images                     |

```
Add features: invoice export as CSV
Update design: dashboard card spacing
Fix config: strict mode in tsconfig.app.json
Refactor features: dashboard views read the period from context
Update format: style rules applied by ESLint
Add documentation: breakpoint table
Remove assets: unused hero images
```

## 2. What belongs in one commit

One commit is one reason to change, under one verb and one category.

* **A `format` commit contains nothing else.** `git diff -w` on it comes back empty, so a reviewer can skip it entirely. Reformatting a file you are also changing goes in a commit of its own, before the change.
* **A dependency bump is a `config` commit**, separate from the code that adapts to it when that code is more than a few lines.
* **Documentation follows the code in the same commit** when it describes the change; a documentation-only rewrite is its own `documentation` commit.
* **Every commit passes the quality gates of `AGENTS.md`.** A commit that breaks the build, even one fixed by the next, makes `git bisect` useless.
* **Split by intent, not by file.** A feature touching ten files is one commit; two unrelated fixes in the same file are two.
