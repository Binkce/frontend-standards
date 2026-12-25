# Major principles for organizing code in a React library

Defines where a file belongs in the packages shared by several applications. Read it before adding a component, a hook or a stylesheet to one of them.

This document is the library counterpart of [REACT-STRUCTURE-APPLICATION.md](REACT-STRUCTURE-APPLICATION.md). The rules about
duplication, private subcomponents, hook locality and one stylesheet per component are the same; what
changes is that a library has no pages, and that everything it exposes is a public contract.

The examples take a monorepo whose packages are named `@scope/tokens`, `@scope/ui`, `@scope/app-core`
and `@scope/app-ui`. Sections 1 to 8 are written for `@scope/ui`, the design system; section 9 says what
differs in the packages that only the applications share.

## 1. Avoid code duplication

As soon as two parts of the codebase need the same piece of logic, TSX, or styling, a second version
should not be copied: instead, create a reusable component and import it wherever needed.

The question to ask before writing code is not "where should I put this file?" but rather "who else
needs what I am currently writing?". The answer determines the file's location.

## 2. The public entry point

`packages/ui/src/index.ts` is the only surface consumers see. A component or a hook exists publicly
because it is exported there, and its props type is exported next to it.

Anything the entry point does not export is internal: it can be renamed, split or deleted without
warning anyone. Anything it exports cannot. Add an export deliberately, not because a file happens to
be finished.

Exports are sorted alphabetically, components first, hooks last. The file is read to answer "what does
this package offer?", so it stays scannable.

## 3. Components

A component lives directly at the root of `components/`, with its stylesheet beside it.

```text
packages/ui/src/
  components/
    Button.tsx
    Button.css
```

A component that owns private subcomponents gets a folder of its own, named after it.

```text
components/
  Icon/
    Icon.tsx
    Icon.css
    icons.generated.ts
  Button.tsx
```

This rule applies recursively: a subcomponent may itself have private subcomponents.

Two components that use each other are siblings, not parent and child. `DateField` renders
`DatePicker`, yet both are exported and both live at the root of `components/`: nesting one inside the
other would hide a public component inside a private folder.

A component that shows data exports its loading state from the same file, as `<Name>Skeleton`. It
renders the component's own markup and classes, so its background, border, icons, spacing and size
stay drawn while the data loads; only the text that comes from the data is replaced, by a `Skeleton`
bar in the colour of that text. The index exports it beside the component. A component that pulls a
chart library keeps its skeleton in `<Name>Skeleton.tsx`, next to it: a loading fallback sits in the
initial bundle, and must not bring the library with it. A skeleton takes what changes its frame (a
count of rows, a size, a variant, a tone) and, as optional props, the fixed text the application
already knows: a card title, column headers, field labels, tab labels, a placeholder, a button label.
Fixed text it receives is drawn as text; fixed text it does not receive is drawn as a bar, which keeps
the skeleton usable where that text is not known. A chart keeps its axes, its tracks and its legend dots, and
leaves out the marks drawn from the data. A skeleton plays no entrance animation, only the pulse of
its bars: a page mounts it more than once while it loads, and each mount would replay it. A component with nothing to load, such as a tooltip, a
chevron, a modal frame or an empty state, has none.

## 4. Hooks

A hook lives in `hooks/`, beside the other hooks, whatever consumes it.

```text
packages/ui/src/
  hooks/
    useChartTooltip.tsx
    useCountUp.ts
```

This differs from an application, where a hook used by one component stays next to it. Here every hook
is either exported, and therefore public, or used by more than one component; in both cases it belongs
to the package rather than to a single file.

A hook is not a component: it keeps its `camelCase.ts` name and never gets a `components/` subfolder.

## 5. Utilities

A plain function shared by several components, with no React in it, lives in `utils/`, in a camelCase file named after what it computes. A function that drives a render from outside any component, such as a page transition, lives there too.

```text
packages/ui/src/
  utils/
    chartAxis.ts
```

## 6. Shared stylesheets

A stylesheet used by several components, and owned by none of them, goes in `styles/`. Its name is
kebab-case, so nobody looks for a component file that does not exist.

```text
packages/ui/src/
  styles/
    chart-dot.css
```

## 7. Style organization

Each component owns its own style file, imported directly by that component. A single monolithic
stylesheet should be avoided.

This makes it immediately clear which class belongs to which component, and it prevents dead styles
from accumulating: when a component is removed, its style file disappears with it.

Values shared with the applications — colors, spacing, radii, typography, timings — do not live here
at all. They belong to `@scope/tokens`, and a component reads them through `var(--…)`. A raw value in
a component stylesheet is either local to that component, or a token that has not been created yet.

## 8. The documentation site

Every exported component has a page in a documentation site (Storybook, or an application of the repository), with live examples, its props and its styling API. The site reads the component sources directly, so it is the fastest way to work on a component. A component is then checked in the application that needs it.

A component is not done until its page shows it in its meaningful states, in both themes, and its skeleton under the loading state; the overview shows the skeleton as the component's thumbnail. Examples render it bare rather than inside a card or a page, deliberately: that is how a layout that silently depends on its parent gets caught. The skeleton under the loading state mirrors the first example: the same wrapper and width, the same fixed text and the same number of rows, steps or entries, so the two states can be compared at a glance.

## 9. The packages of the applications

Two applications of the same product share more than visual components. What they share goes to a package
chosen by what the code knows:

| Package           | Takes                                                                    | Never takes                                  |
|:------------------|:-------------------------------------------------------------------------|:---------------------------------------------|
| `@scope/ui`       | Visual components without domain: buttons, fields, tables, charts        | A domain concept, application data, a route  |
| `@scope/app-core` | Code without interface: API calls, loading state, routing, language      | A component, a text, an application's routes |
| `@scope/app-ui`   | Components that name a domain concept shared by the applications         | Application data access, a text              |

Code enters a package once a second application needs it, not before. Each package has a single public
entry point, as in section 2, and the same folders as above, plus two in `@scope/app-core`:

| Folder        | Package    | What lives there                                                       |
|:--------------|:-----------|:-----------------------------------------------------------------------|
| `api/`        | `app-core` | The frame of a request: error codes, resource state                    |
| `i18n/`       | `app-core` | How the language of the interface is chosen and stored                 |
| `hooks/`      | `app-core` | Hooks without interface: `useResource`, `useHistoryRoute`              |
| `components/` | `app-ui`   | One component per file, with its stylesheet beside it                  |
| `utils/`      | both       | Plain functions: dates, links                                          |

Dependencies go one way. `@scope/ui` and `@scope/app-core` import no other package, except the CSS
variables of `@scope/tokens` for the first; `@scope/app-ui` imports both. No package imports an
application.

Text, formats and assets always reach a package through props or arguments: renaming a sentence must
never touch it. A component of `@scope/app-ui` is checked in the applications that use it. It moves to
`@scope/ui`, with its page in the documentation site, the day an interface without that domain needs it.

## 10. Example of a complete structure

```text
packages/
  tokens/
    tokens.css
    base.css
    fonts.css
    fonts/
  ui/
    icons/
      envelope.svg
    scripts/
      build-icons.mjs
    src/
      index.ts
      components/
        Button.tsx
        Button.css
        DateField.tsx
        DatePicker.tsx
        Icon/
          Icon.tsx
          Icon.css
          icons.generated.ts
      hooks/
        useCountUp.ts
        usePersistedState.ts
        useTheme.ts
      styles/
        chart-dot.css
      utils/
        chartAxis.ts
  app-core/
    src/
      index.ts
      api/
        apiError.ts
      hooks/
        useResource.ts
      i18n/
        language.ts
      utils/
        dates.ts
  app-ui/
    src/
      index.ts
      components/
        AsyncBoundary.tsx
        SettingsCard.tsx
        SettingsCard.css
apps/
  docs/
    src/
      pages/
```
