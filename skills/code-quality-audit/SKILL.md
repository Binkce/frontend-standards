---
name: code-quality-audit
description: Use when the user asks for a code quality audit of a React and TypeScript project, for example after a feature that touches many files or before a production release.
argument-hint: "[folder]"
disable-model-invocation: true
---

# Code Quality Audit

Checks a codebase against its conventions and its product documentation, and reports what it finds. It changes nothing: corrections wait for an approval.

Scope: `$ARGUMENTS`. Without a folder, the audit covers the entire codebase: the design system, the front-end applications and the shared modules.

## Conventions

They are the documents published with this skill, in the `docs/` folder of `@binkce/frontend-standards`. In a project that installs the package, that folder is `node_modules/@binkce/frontend-standards/docs/`. Read them all before the first check:

| Document                               | What the code is checked for                            |
|:---------------------------------------|:--------------------------------------------------------|
| `CODE-GUIDELINES.md`                   | Whitespace, punctuation, braces                         |
| `NAMING-CONVENTIONS.md`                | Names of folders, files, classes, variables and symbols |
| `UX-WRITING.md`                        | Wording of every visible text                           |
| `react/REACT-STRUCTURE-APPLICATION.md` | Place of each file in an application                    |
| `react/REACT-STRUCTURE-LIBRARY.md`     | Place of each file in a shared package                  |
| `react/REACT-GOOD-PRACTICES.md`        | React, TypeScript, accessibility, data, security, tests |
| `css/CSS-DESIGN-TOKENS.md`             | Design tokens, responsive design, shared styles         |

When these documents are not installed, audit against the conventions the project documents itself. The report names the documents that were read.

## Audit Checklist

- Verify that the code still complies with each document listed above.
- Check for the absence of unused components, dependencies, variables, functions, imports, or files. Start with `npx --yes knip`, which reads every package and application, then `npx --yes knip --include-entry-exports --include exports` for what a package exports and nothing uses. Search for usages before reporting a lead: some results are expected, such as generated types or a script run by hand. Those the project already knows belong in its `knip` configuration, so propose adding them there. An export used only inside its own file is not dead code: only its `export` is unnecessary.
- Check for the absence of circular dependencies with `npx --yes knip --cycles`.
- Check for the absence of unused or unnecessary CSS rules. `knip` does not read them.
- Verify that no colour is defined directly in CSS: every colour must come from a design token, never a hex code, an `rgb()` function, or a named colour, except within the token declarations themselves.
- Verify that no reusable style value (spacing, border radius, typography, duration) is hardcoded in a CSS file. Any value used in a second file must become a token in the root stylesheet, in accordance with `css/CSS-DESIGN-TOKENS.md`.
- Verify that the code contains no `any`, no `@ts-ignore`, and no type assertions. The use of `as const` on a data literal is the only permitted exception. As this rule is enforced by ESLint, also check for any `eslint-disable` comments that bypass it.
- Identify any duplicated code and, where appropriate, recommend refactoring it into reusable components or modules. Start with `npx --yes jscpd --min-lines 10 --min-tokens 70 --ignore "**/node_modules/**,**/dist/**,**/*.generated.ts" --format typescript,tsx,css --reporters console <source folders>`, or `npx --yes jscpd` alone when the project has a `.jscpd.json`. It finds copied code only: also look for the same logic written in two different ways.
- Review the size and complexity of components, functions, hooks, and CSS files to identify elements that should be split, simplified, or consolidated into smaller and more maintainable units, while minimising the complexity of logic and control structures as much as possible.
- Verify that all front-end applications comply with the design system of the project. Identify any inconsistencies between the design system and its implementation across the applications. Ensure that each application follows the components, variants, layouts, states, interactive behaviours, and user experience guidelines defined in the design system. Also identify local components and CSS overrides that unnecessarily bypass shared components or styles.
- Verify consistency between the front-end applications and the product documentation, when there is one, particularly its requirements and its decision log. Identify discrepancies in both directions:
  - Documented but unimplemented features, distinguishing planned features from missing features.
  - Implemented but undocumented features.
  - Features whose implementation differs from the documented specifications.
  - Modified or removed features whose documentation has not been updated.
  - Implemented features that are still marked as planned in the documentation.
  - Requirements or decisions that have become obsolete.

  For the Binkce applications, the product documentation is the `binkce-docs` repository: the requirements are in `product/requirements/`, the decision log is `product/decision-log.md`.

  The documentation must evolve alongside the applications and maintain a comprehensive, reliable, and up-to-date inventory of their features. Every addition, modification, or removal of a feature must be accompanied by an update to the relevant documentation, while preserving the decision history.

  For each discrepancy identified, determine whether the correction should apply to the code, the documentation, or both. Do not automatically assume that the documentation is correct or that the existing implementation is valid. When the expected behaviour is unclear, submit the issue for approval before making any changes.
- Verify accessibility in accordance with section 5 of `react/REACT-GOOD-PRACTICES.md`: every interactive element must be reachable and operable using the keyboard, have a visible focus indicator, and, for icon-only controls, have an accessible name. No ARIA role may interfere with the native semantics of its element.
- Verify security in accordance with section 7 of `react/REACT-GOOD-PRACTICES.md`: no secrets in the bundle, no raw HTML injection, every browser storage access must be guarded, and all data exported to files must be properly escaped.
- Verify tests in accordance with section 8 of `react/REACT-GOOD-PRACTICES.md`: every calculation, parser, formatter, and access rule must be tested, starting with those that produce an amount or a permission. Also identify skipped tests and expected values produced by the code under test.
- Verify error handling in accordance with section 6 of `react/REACT-GOOD-PRACTICES.md`: no error may be swallowed. Identify every empty `catch`, every promise whose rejection is ignored, and every failure the user is not told about. A guarded browser storage access that falls back to a default is not a finding.
- Run `npm audit --omit=dev` and report any vulnerabilities in production dependencies.
- After a production build, compare the size of the bundles with the size budgets of the project. Report any budget that is exceeded, and any budget raised since the previous audit without a reason in its commit.

## Audit Report

The report is written to `audit-YYYY-MM-DD.md` at the root of the repository. It is never committed, and it is kept until the next audit, which starts from it. It opens with the date, the audited commit (`git rev-parse --short HEAD`), and the checks that could not be run.

The audit must report all identified issues, anomalies, and inconsistencies, ranked by severity.

Each finding must specify:

- Its identifier: the initial of its severity and a number, such as `H-1` or `M-3`.
- Its location, as `path/to/file.tsx:line`, in code that has been opened and read. The output of a tool or a search is a lead to verify, not a finding. For something missing, cite the code that needs it.
- The applicable rule, convention, requirement, or decision, where one exists.
- The nature of the identified issue or discrepancy.
- The technical, functional, or visual consequences.
- The recommended correction.
- The scope of the correction: code, design system, documentation, or a combination of these.
- The effort of the correction, as defined below.

An issue repeated in several places is one finding that lists every location.

### Severity and Effort

| Severity | Meaning                                                                                                |
|:---------|:-------------------------------------------------------------------------------------------------------|
| Critical | Exposes or loses data, shows a wrong amount or figure, or makes an application unusable                |
| High     | Breaks a feature, a permission, or keyboard access, or contradicts a requirement                       |
| Medium   | Breaks a convention or duplicates code, at a real maintenance cost, without preventing the user's task |
| Low      | Worth correcting when the file is next modified                                                        |

| Effort | Meaning                                                           |
|:-------|:------------------------------------------------------------------|
| S      | One place                                                         |
| M      | Several files of one application or package                       |
| L      | Several applications or packages, or a change of the API contract |

### Intentional Exceptions

The report ends with the patterns that look like defects but are intentional. Each one gives its location, the reason to keep it, and who decided it: a convention, a recorded product decision, or the owner's answer to a previous finding. When the intent is unclear, ask instead of listing it here.

### Following Audits

When a previous report exists, the audit starts from it:

- Look first at what has changed since the audited commit: `git diff --stat <commit>..HEAD`.
- Check every open finding against the current code. An identifier never changes, even when the severity does, and is never reused.
- Mark a finding as resolved only after confirming it in the code.
- Move a finding the owner chose to leave as it is to the intentional exceptions, and do not report it again unless the code or the reason has changed.

When no previous report is available, say so in the report.

## Approval

No changes to the code, design system, or documentation may be made until the audit findings have been presented and the proposed corrections have been approved.
