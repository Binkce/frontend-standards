# Major principles for organizing code in a React project

Defines where a file belongs. Read it before adding a component, a hook or a stylesheet.

The front-end lives entirely under `src/app/`. Every path in this document is relative to that folder, unless it says otherwise, and every rule below applies inside it.

```text
src/
├── app/        the front-end: everything this document describes
└── main.tsx    entry point, mounts app/App.tsx
tests/          tests of the pure logic, beside src/ (section 8 of REACT-GOOD-PRACTICES.md)
```

## 1. Avoid code duplication

As soon as two parts of the codebase need the same piece of logic, TSX, or styling, a second version should not be copied: instead, create a reusable component and import it wherever needed.

The question to ask before writing code is not "where should I put this file?" but rather "who else needs what I am currently writing?". The answer to that question determines the file's location, and that is what the following sections describe.

## 2. Global components

Reserved for the application chrome: elements that frame every page and live outside the page content itself, such as the navigation bar and the footer. These live in a shared folder at the root of the front-end, outside of any specific page.

```text
app/
├── hooks/
│   └── useSession.ts
└── components/
    ├── AppHeader.tsx
    └── AppSidebar/
        ├── AppSidebar.tsx
        └── AppSidebar.css
```

## 3. Components shared between several pages

Building blocks used to compose the content of more than one page (sections, buttons, generic layouts) live in a `components/` folder at the root of `pages/`, next to the page folders. They differ from global components: they are part of the page content, not of the application chrome.

```text
app/
└── pages/
    ├── components/
    │   ├── Card.tsx
    │   └── Card.css
    └── users/
        └── UsersPage.tsx
```

A component only belongs in this shared folder once it is actually used by at least two different pages. The goal is not to anticipate future reuse: as long as a component is only used in one place, it remains local to that place.

## 4. Components belonging to a page or feature

Each page (or major feature) has its own folder containing:

* an entry file for the page itself (general structure and internal routing between subviews if the page contains several)
* a style file associated with this entry point
* a subfolder containing all components that only make sense for this specific page

```text
app/
└── pages/
    └── users/
        ├── UsersPage.tsx
        ├── UsersPage.css
        └── components/
            └── UserFormModal.tsx
```

A component that is only used by a single page should never live in the shared or global components folders, even if it is well designed and cleanly implemented. Its scope of use should remain visible through its location.

## 5. Subcomponents specific to a component

If a component requires a subcomponent that is only used by it, that subcomponent should be placed in a dedicated subfolder inside the parent component's folder.

```text
components/
└── ProfileCard/
    ├── ProfileCard.tsx
    └── components/
        └── ProfileAvatar.tsx
```

A component that has no private subcomponents does not need its own folder: it remains directly inside the folder that contains it, alongside its siblings.

```text
components/
├── ProfileCard/
│   ├── ProfileCard.tsx
│   └── components/
│       └── ProfileAvatar.tsx
└── SimpleBanner.tsx
```

This rule applies recursively: a subcomponent may itself have its own private subcomponents following the same logic.

## 6. Components shared between several elements of the same page

When a component, utility function, or style is used by at least two components on the same page, but neither component is its natural owner, it should be placed in a shared folder specific to that page (for example named `shared`), separate from the application's global components.

```text
pages/
└── users/
    ├── UsersPage.tsx
    └── components/
        ├── ActivitySection.tsx
        ├── OverviewSection.tsx
        └── shared/
            ├── StatBadge.tsx
            └── StatBadge.css
```

This shared folder may itself contain a subfolder dedicated to style files that are not associated with a component (layout classes or visual patterns reused across several different files). This avoids mixing actual components and simple stylesheets within the same folder: otherwise, one naturally expects to find a component file for every file in the folder and is surprised not to find one.

```text
shared/
├── StatBadge.tsx
├── StatBadge.css
└── styles/
    ├── layout.css
    └── table.css
```

## 7. Hooks

A hook follows the same locality rule as a component: it lives as close as possible to what consumes it.

* A hook used by a single component stays beside that component, inside its folder.
* A hook shared by several components of the same page goes in that page's `shared` folder.
* A hook that belongs to no page in particular, application state, browser APIs, anything the whole application can reuse, lives in `app/hooks/`.

```text
app/
├── hooks/
│   └── useSession.ts
└── pages/
    └── users/
        └── components/
            └── shared/
                └── useCountUp.ts
```

A hook is not a component: it keeps its `camelCase.ts` name and never gets a `components/` subfolder of its own.

## 8. Contexts and providers

A React context and the provider that supplies it belong to the component that owns them, and live in that component's folder, split in two files: the context and its type on one side, the provider component on the other. Splitting them keeps the provider a component like any other, and lets a consumer import the context without pulling in the provider.

```text
components/
└── Session/
    ├── SessionProvider.tsx
    └── sessionContext.ts
```

The hook that reads the context follows section 7: application-wide state means the hook goes in `app/hooks/`, even though the context itself stays with its provider.

## 9. Style organization

Each component owns its own style file, imported directly by that component. A single monolithic stylesheet containing all the CSS for an entire page should be avoided.

This rule provides two benefits. First, it makes it immediately clear which class belongs to which component, without having to search through a file containing hundreds of lines. Second, it prevents dead styles from accumulating over time: when a component is removed, its style file disappears with it instead of remaining orphaned inside a global stylesheet that nobody cleans up.

Stylesheets belonging to no component in particular (layout classes, visual patterns reused across several files) live in `app/styles/`.

## 10. Data access, routes and content

Everything that is data rather than interface lives in `app/data/`, in camelCase files:

* `app/data/api/` holds one module per resource (`users.ts`, `orders.ts`), each function returning a `Promise`. While there is no backend, the module reads and writes an in-memory store seeded from `mockData.ts`; it is the only importer of mock data.
* `app/data/routes.ts` declares every path once, with a `toPath` function and a `parsePath` function that turns the URL back into a typed route. The hook that reads it, `useRoute`, lives in `app/hooks/`.
* `app/data/pageTransitions.ts` says how the page moves between two routes, for an application with more than one kind of navigation.
* `app/data/content/` holds the user-facing text, one file per language (`en.ts`, `fr.ts`), and `app/data/content.ts` exports the one of the current language; components import only the latter. A site whose pages are long texts may have one content module per page instead (`home.ts`, `aboutUs.ts`), which holds every language.
* `app/data/formatters.ts` holds the display formatting, `types.ts` the domain types.

The language itself is not data: how it is chosen, stored and changed lives in `app/i18n/`.

```text
app/
├── data/
│   ├── api/
│   │   ├── problems.ts
│   │   ├── request.ts
│   │   └── users.ts
│   ├── content/
│   │   ├── en.ts
│   │   └── fr.ts
│   ├── content.ts
│   ├── formatters.ts
│   ├── mockData.ts
│   ├── routes.ts
│   └── types.ts
├── hooks/
│   ├── useResource.ts
│   └── useRoute.ts
└── i18n/
    └── language.ts
```

## 11. Imports and packages

Imports go one way: `pages/` reads from `components/`, `hooks/`, `data/` and `i18n/`, and only the file that chooses the page to show (`App.tsx`, or a `components/Workspace.tsx`) imports a page. The skeletons shown while a page loads import the skeleton of that page, never the page itself. Two pages never import each other: what they share moves up to `pages/components/`.

What a second application needs leaves the application for a shared package: [REACT-STRUCTURE-LIBRARY.md](REACT-STRUCTURE-LIBRARY.md) says which one takes it, and where the file goes. An application imports a package by its name, never by a path inside it, except for the stylesheets the package exports.

## 12. Example of a complete structure

```text
src/
├── main.tsx
└── app/
    ├── App.tsx
    ├── data/
    │   ├── api/
    │   │   └── users.ts
    │   ├── content/
    │   │   ├── en.ts
    │   │   └── fr.ts
    │   ├── content.ts
    │   └── routes.ts
    ├── hooks/
    │   ├── useRoute.ts
    │   └── useSession.ts
    ├── i18n/
    │   └── language.ts
    ├── styles/
    │   └── app.css
    ├── components/
    │   ├── AppSidebar.tsx
    │   ├── AppSidebar.css
    │   ├── Workspace.tsx
    │   └── Session/
    │       ├── SessionProvider.tsx
    │       └── sessionContext.ts
    └── pages/
        ├── components/
        │   ├── StatusBadge.tsx
        │   ├── FilterToolbar.tsx
        │   └── FilterToolbar.css
        └── users/
            ├── UsersPage.tsx
            ├── UsersPage.css
            └── components/
                ├── ActivitySection/
                │   ├── ActivitySection.tsx
                │   ├── ActivitySection.css
                │   └── components/
                │       └── ActivityRow.tsx
                ├── OverviewSection/
                │   └── OverviewSection.tsx
                └── shared/
                    ├── StatBadge.tsx
                    ├── StatBadge.css
                    └── styles/
                        └── table.css
```
