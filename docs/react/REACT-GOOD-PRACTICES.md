# React Good Practices

Defines how React, TypeScript and accessibility are written. Read it before implementing a feature.

The names of components, hooks and functions are examples: a project may name them otherwise, and says in its `AGENTS.md` which module plays each role.

## 1. Components

* **Favor composition.** Generic components receive their content through `children` (or slots via props) instead of accumulating configuration props. A section wrapper, a button, or a split layout should not know what it contains.
* **Variants live inside the component.** A visual variant is a prop mapped to a BEM modifier (`ghost` → `.button--ghost`), declared in the component's own CSS. Never restyle a shared component from the outside by overriding its classes in another file.
* **One component, one responsibility.** When a component grows a distinct concern (a decorative background, a scroll-driven panel), extract it into a subcomponent rather than letting the parent grow.
* **Stable keys.** Use a meaningful identifier as `key` (an `id` field, a title, a question), never the array index.
* **Presentation follows data, not position.** A component must not branch on an item's index to decide how to render it (`index === 2`). The variant belongs to the item in the data.
* **A set of records is a table.** Several items that share the same attributes (users, orders, invoices, sessions) are shown in a table, one column per attribute, never as a list of cards or of `<li>`. A list stays for prose (steps of a procedure, bullet points of a text) and for navigation. The attributes of a single record are shown as label and value pairs.
* **No data gets an empty state, in place of what is missing.** It has a title that names what is missing, a sentence on what will appear, and an action when the user can fill the space; that action then leaves the toolbar or the card header. On a page it replaces the whole content, toolbar and table headers included, never as a message inside a card. When only one card of a group lacks its data, it sits inside that card.
* **A design rule is documented with its Do and Don't.** The choices proper to a design system (which button for which action, where an explanation goes, what a status looks like) are written once, in its documentation and not here: the rule, its goal, a good and a bad example built with the real components, and a caption under each. A rule that governs no component is not a rule of the design system.

## 2. State and logic

* **Store the minimum, derive the rest.** Anything computable from props or existing state is computed at render time, not duplicated in another `useState`.
* **Reusable browser logic goes into custom hooks** (`useMediaQuery`, `useScrollProgress`). A hook owns its listeners and always removes them in the effect cleanup.
* **Scroll and resize work is throttled** with `requestAnimationFrame` (one pending frame at a time) and listeners are registered with `{ passive: true }` when they never call `preventDefault`.
* **Guard state updates.** Setters called from high-frequency events bail out early when the value has not meaningfully changed, to avoid useless re-renders.
* **Measure defensively.** Code that reads layout (`getBoundingClientRect`, `innerHeight`) runs before styles settle and on viewport sizes you did not anticipate. Clamp derived values so a degenerate measurement cannot produce an invalid argument.

## 3. Content and configuration

* **No copy in JSX.** All user-facing text lives in content modules exported `as const`; components only consume it. Renaming a sentence never touches a component. Its wording follows [UX-WRITING.md](../UX-WRITING.md).
* **No assets in JSX either.** Image and icon paths belong in the same content or configuration modules, next to the text they illustrate.
* **Routes are declared once** in a dedicated module and imported everywhere. No hardcoded URL strings in components. A typo becomes a compile-time error instead of a dead link.
* **No parallel arrays coupled by index.** When an item needs both content and assets (icon, image, href), they live together in one object. Never put them in two arrays that must stay aligned by position, and never in a lookup array read as `icons[0]`, `icons[1]`. Give the entries names.
* **Bind columns to fields.** When a table header list and a row shape must line up, express the binding in the data (`{ key: 'amount', label: 'Amount' }`) instead of relying on two lists staying in the same order.

## 4. TypeScript

* **Zero escape hatches.** No `any`, no `@ts-ignore`, no type assertions (`as X`); `as const` on data literals is the only allowed cast. If the types fight you, fix the model. A user-defined type guard (`value is Language`) replaces most assertions.
* **Props are typed with an interface named `[Component]Props`** in the same file. Optional props get defaults in the destructuring.
* **Accept `readonly` collections** (`readonly string[]`) so components work with `as const` data without copying.
* **Type custom properties by extending `CSSProperties`** rather than casting an object literal:

```ts
interface ProgressStyle extends CSSProperties {
  '--progress': number
}
```

## 5. Accessibility

* **Respect `prefers-reduced-motion` globally.** One rule in the root stylesheet neutralizes all animations and transitions; components never re-implement it locally. A page transition becomes a short fade.
* **Meaningful `alt` or empty `alt`.** Informative images get a real description; decorative ones get `alt=""`. Never a filename.
* **State is announced.** Expandable widgets carry `aria-expanded` and `aria-controls`; icon-only controls carry a descriptive `aria-label`, never a bare number; the active item in a set carries `aria-current`; dynamic visuals use `aria-live` when their change matters.
* **Heading levels follow the document outline.** A heading nested inside a titled section steps down a level; never pick a level for its size.
* **Targets fit a finger.** Every control is at least 24px in both directions. On a touch screen its hit area extends to 44px wherever that covers no neighbour, and its drawn size stays the same. The text of a field is at least 16px on a touch screen (see [CSS-DESIGN-TOKENS.md](../css/CSS-DESIGN-TOKENS.md), section 5.4).
* **Buttons are `type="button"`** unless they submit a form, and every interactive element remains focusable with a visible `:focus-visible` style.
* **A field says what it expects.** A field about the user carries its `autoComplete` token (`email`, `current-password`, `new-password`, `one-time-code`); a field about someone else, such as a customer or a colleague, carries `off`, so the browser never offers the user's own details. A code takes `inputMode="numeric"` and an amount `inputMode="decimal"`, which open the right keyboard on a touch screen.
* **A refused form places the focus on its first invalid field.** The errors are drawn first, then the focus moves, in one shared function: `flushSync` the state, then focus the first `[aria-invalid="true"]` of the form. An error is attached to its field through `aria-describedby`; only an error that belongs to no field is written at the top of the form, with `role="alert"`.

## 6. Data and navigation

* **Components never import mock data.** Every read and write goes through a function of the data access layer (`app/data/api/`) that returns a `Promise`, even while it is backed by an in-memory store. Swapping the mock for an HTTP call then touches that module only.
* **Every asynchronous read has three states.** Loading, error and ready are rendered through one shared boundary (`AsyncBoundary`), fed by one shared hook (`useResource`), with a retry on error. A component that only handles the happy path breaks the day the network is slow.
* **A page that fails never empties the screen.** An error thrown while rendering, or the code of a page that cannot be loaded, is caught by an error boundary: one around the page, so the navigation stays usable, and one around the whole application. The message offers to reload, because a page left open during a release asks for files that no longer exist. The boundary around the page is reset by the current path, so going to another page clears the error.
* **Each page loads its own code.** A page is imported with `lazy`, under a `Suspense` that shows its skeleton, so opening the application downloads only what the first page needs; only the page the application opens on may be imported directly. Reads that do not depend on each other start together, with `Promise.all`, never one after the other.
* **Loading follows the loading pattern of the Carbon Design System.** While a page loads, each component shows its skeleton (see [REACT-STRUCTURE-LIBRARY.md](REACT-STRUCTURE-LIBRARY.md)) and the boundary announces the load to screen readers through a status message. Text that does not depend on loaded data is drawn from the first frame, inside the skeletons too: a page title, column headers, field labels, a search placeholder, the label of an action. Only text that comes from the data, or whose presence or order depends on it, is a bar. The navigation appears all at once, never piece by piece: as bars while the session loads, then whole, before the content of the page. Nothing appears late in an empty space: a component shows a bar for each piece that is not there yet, then appears whole. Every application of a product loads the same way.
* **An action that is not instant shows its progress on the control that triggered it.** The button keeps its place, shows a spinner and a label that describes the state, such as `Saving…`, and is disabled; the other actions of the same form or dialog are disabled too, but only the one that was triggered loads. Success and failure are then told by the toast or the status message the application already uses.
* **A write returns what changed.** The API function returns the updated entity or list, and the component stores that result instead of recomputing it locally: the server stays the source of truth.
* **Business rules live behind the API.** Validation shown in a form is for the user's comfort; uniqueness, permissions and calculations are enforced by the data access layer, and later by the server. A figure that matters (a price, a tax, a balance) is computed once, by the backend: a component may regroup or sum what it displays, never recompute it.
* **An API error carries a code, never a sentence.** A function of the data access layer rejects with a typed error whose codes are those of the API contract, for the whole request or for one field. A single function turns a code into text, by field first, then by code, with a generic text for an unknown error. Tests assert the code, so a reworded message breaks none of them, and the backend can replace the mock without touching a screen.
* **The URL is the navigation state.** Which page, tab or record is shown is parsed from `window.location.pathname` through the routes module and changed with `history.pushState`, so a link can be shared, reloaded and walked back with the browser's back button. `localStorage` keeps preferences (theme, language), never the current page.
* **A link goes somewhere, a button does something.** Anything that opens a page with an address takes an `href` built by the routes module: navigation, tabs, breadcrumb, table row, menu item, calendar event. It can then be opened in a new tab, copied, and is announced as a link. No component handles that click: one listener, installed once by the router, turns a plain click on a known address into a navigation without reload, and leaves the others (modifier key, middle button, `target`, `download`, another origin) to the browser. Navigation is called directly only when it follows an action, such as the creation of a record. For the same reason, a handler never calls `stopPropagation` on a click that may come from a link.
* **A navigation is a page transition.** Every change of route renders through one shared function, with the kind of movement that matches it (see [CSS-DESIGN-TOKENS.md](../css/CSS-DESIGN-TOKENS.md), section 7.1). Nothing is awaited inside the transition, because the page is frozen while it renders: the code of a page is loaded before, and its data arrives after, under its skeleton.
* **A navigation places the focus and the scroll.** The focus goes to the title of the new page, to the opened item when coming back, and stays on the tab when changing tabs. A new page starts at the top; the browser's back button returns to the position left, kept per history entry. Pages never scroll or focus on their own when the route changes.
* **Dates travel as ISO 8601 strings and amounts as numbers.** Formatting for display (`Today, 9:42 AM`, `1.2 MB`, `$1,250.00`) happens at render time through shared formatters, never in stored data.

## 7. Security

* **The front-end holds no secret.** Anything in the bundle, including every environment variable the bundler exposes (`VITE_*`, `NEXT_PUBLIC_*`), is public. Permissions checked in the interface only hide controls; the server re-checks every request.
* **No raw HTML.** `dangerouslySetInnerHTML` is reserved for output of a sanitising library, such as a syntax highlighter; user or server text is always rendered as text.
* **Browser storage can throw.** Every `localStorage` and `sessionStorage` access is wrapped in `try`/`catch` and falls back to a default: private browsing and blocked cookies must not produce a blank page.
* **Exports are escaped.** A cell written to a CSV that starts with `=`, `+`, `-`, `@`, a tab or a carriage return is prefixed with `'`, so a spreadsheet never evaluates it as a formula.
* **Uploads are validated twice.** The client filters by type and size for the user's comfort; the server validates the content again, re-encodes images and serves files as attachments.
* **No inline script in `index.html`.** Boot logic lives in a file of `public/`, so a Content Security Policy can forbid inline scripts.

## 8. Tests

* **Pure logic is tested, components are looked at.** Calculations, parsers, formatters and access rules get unit tests under `tests/`, type-checked like the rest of the code; what the user sees is verified by running the app.
* **Expected values never come from the code under test.** Fixtures are written by hand or produced by the reference implementation (the backend), never generated from the front-end function they check.

## 9. Quality gates

* **`tsc`, `eslint`, and the production build must pass at all times.** A change is not done until all three are green.
* **Green gates are not proof it works.** A change that alters what the user sees is verified by running the app and looking at the result, not by the type-checker alone.
* **Dead code is removed immediately**: unused exports, variables, CSS rules, assets, and props are deleted in the same change that orphans them, not "later". A prop no caller passes is dead code, even when it has a default.
