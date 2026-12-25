# CSS Design Tokens

Defines how design tokens are organized and named, and how the stylesheets of the components use them. Read it before writing CSS.

Token names and values are examples: each project declares its own in its root stylesheet, and records the decisions behind them (palette, measured breakpoints, rounded shapes, stacking levels) in the README of the package or application that owns them.

## 1. Two kinds of tokens

**Generic scales** are reusable across unrelated contexts, so any component can pick a rung that fits. They're named with the `xs/sm/md/base/lg/xl/2xl/3xl/4xl` convention:

- `--font-size-*` / `--line-height-*`
- `--spacing-*` (consumed by `padding`, `margin`, and `gap` alike; it's a general-purpose space scale, not gap-specific)
- `--border-radius-xs` / `--border-radius-sm`, read only through the shape tokens of section 10

**Specific-purpose tokens** describe one exact role. Per [NAMING-CONVENTIONS.md](../NAMING-CONVENTIONS.md) they still lead with the property, and the element they serve becomes the category (`--spacing-section`, `--padding-card`, `--height-navbar`, and so on). Collapsing them into a generic scale would remove information for no benefit. Each one has a single job, and a future reader should be able to tell what it's for from its name alone.

Rule of thumb: if a value is genuinely interchangeable between many unrelated components, its category is a scale step (`--spacing-lg`). If it has one specific structural job, its category is the element it belongs to (`--spacing-section`).

## 2. Word choice: spacing vs. gap vs. padding

These aren't interchangeable. Each names what the token actually does, and each one is the property half of the name:

- **spacing** for a token used across several CSS properties, whether it's a generic scale (`--spacing-*`) or a specific-purpose value (`--spacing-section` might back `gap`, `padding`, *and* `margin` depending on the component)
- **gap** for a token always consumed via the CSS `gap` property (`--gap-card-grid`)
- **padding** for one always consumed via `padding`/`padding-*` (`--padding-card`)

Pick the word that matches the property the token is actually used with, and rename it the day that stops being true.

## 3. Font-size / line-height pairing

A font-size step gets a matching line-height token (`--font-size-lg` + `--line-height-lg`) **when its text wraps**. The pair sits next to the other in the root stylesheet rather than in two separate blocks, so the relationship is visible at a glance.

Leading is a property of running text, not of every string on screen. Single-line interface text, including labels, table cells, buttons, breadcrumbs, and numbers in a card, should keep the font's natural leading. Forcing a body value like `1.6` onto it does nothing for readability and inflates every control, on elements that never wrap. A dense interface can legitimately end up with almost no paired steps at all; that is the scale fitting the product, not a rule being ignored.

So: set a line-height when the text can run to a second line, and leave it alone otherwise. When a design needs a leading the scale doesn't offer, keep it as a component-local custom property rather than borrowing a mismatched rung. And a step whose line-height nobody uses should lose it. An unused token is not a promise worth keeping.

## 4. Sizing units

Sizes that belong to the design, including font sizes, spacing, radii, component widths, and heights, are declared in `rem`, so they follow the reader's browser font-size preference. The root stylesheet sets `html { font-size: 100% }`: pinning the root to `16px` would defeat the whole point, leaving every `rem` locked to a size the reader never chose.

Values that are not typographic stay in `px`, because they should not grow with the text: border widths, focus outlines, blur radii and shadow offsets, backdrop textures and the hairlines in gradients, and sentinel values such as a circle radius. Breakpoints are not in `px`: container queries are in `rem` and media queries in `em`, because both describe the room the text needs, and that room grows with the reader's text size (section 5.2).

A `rem` value carries **at most three decimals, and its last decimal is always `5`**: `0.75rem`, `1.125rem`, `2.875rem`. Whole numbers are fine too. This is a readability rule, not an arbitrary one: since 16 is a power of two, a size divides into three decimals or fewer exactly when its pixel value is even, and every such value ends in `5`. So the rule reduces to a single test: **design sizes land on even pixels**.

An odd pixel size therefore has no clean `rem` form and must move to a neighbouring even value. It sits the same distance from both, so the direction is a design decision, not arithmetic; round up unless doing so would collide with a token that is already in use. Where two steps of a scale end up on the same value, that is the scale telling you it had a redundant rung. Collapse it rather than keeping two names for one size.

## 5. Responsive design

A component adapts in three ways, in this order. First its sizes slide between a minimum and a maximum. Once a minimum is reached, the layout is reorganised instead of shrinking further. And on a touch screen, the area that answers a finger grows, whatever the width, while a control keeps the size it is drawn at.

### 5.1. Fluid tokens

Some tokens slide with the viewport width: the page margins, the large gaps, the headings and the header height. Each is a `clamp()` between its phone value and its desktop value, interpolated between two viewport widths fixed once for the project, here `375px` and `1440px`:

```css
:root {
  --gap-page-layout: clamp(1rem, 0.648rem + 1.502vw, 2rem);
}
```

The two bounds follow the even-pixel rule of section 4. The middle term is derived from them, and is the only `rem` value allowed more decimals: its slope is `(max - min) / (1440px - 375px) × 100vw`, its intercept `min - slope × 375px`. Recompute both whenever a bound changes, never adjust them by hand.

Running text does not slide: a phone is read as closely as a desktop. Nothing goes under the smallest step of the scale.

A `clamp()` never exceeds 2.5 times its minimum and always keeps a `rem` in its middle term: text sized by `vw` or `cqi` alone does not grow when the reader zooms.

An application that needs more fluid tokens, such as the display titles of a marketing site, adds them in its own root stylesheet, on the same range. A token never changes value inside a media query.

Components never repeat this logic. They consume `var(--gap-page-layout)` once, and it resizes on its own. A component-local media query that redeclares a size is the sign that a fluid token is missing.

### 5.2. Container before viewport

A breakpoint comes from the content, never from a device: it is the width under which the parts no longer fit, that is their minimum useful widths plus the gaps and the padding, measured with the longest real content and rounded up. Before adding one, check that the layout cannot do without: a wrapping row, or `repeat(auto-fit, minmax(min(100%, <minimum>), 1fr))`, reorganises on its own. The `min(100%, …)` is required, otherwise the column overflows a container narrower than its minimum.

A component reorganises against the width of its container, with `@container`, not against the screen. A card in a 400px column must behave the same on a phone and on a 1920px monitor. A block-level component that reorganises declares `container: <block-name> / inline-size` and `width: 100%` on its own root, and its rules target its elements; a query cannot restyle the element that is the container. The `width` is required: a container's content no longer counts toward its own width, so in a parent that sizes it by content (a flex row, a centred column) it would fall to zero. A query names its container, so that it never matches another one by accident. A few containers are open to the components they hold, for a layout that cannot be a container itself, such as a grid laid out by its parent: the content of the page, the body of a card, the footer of a modal. The project lists them, with the component that declares each one.

Never put `container-type` on an element whose width comes from its content (an inline element, a flex item in a row, an absolutely positioned box): its width would fall to zero.

Container breakpoints are in `rem`, because the room a layout needs grows with the text. They are written as ranges, `(width < 30rem)`, always in the same direction: the base rules describe the wide layout, and each query takes room away. Two values cover most components, such as `30rem` (rows go to columns, actions take the full width) and `48rem` (steps stack vertically). A component whose content breaks elsewhere uses its own measured value.

When content, not width, decides the layout, the component measures itself. A segmented control switches to a column when its options overflow and switches back once the width they need returns. A table turns its rows into cards when its columns, at the width their content needs, no longer fit: six columns of dates and two columns of text do not break at the same width, so no breakpoint suits both.

### 5.3. Viewport breakpoints

Media queries remain for what depends on the screen itself: the application shell, navigation, modals and floating windows. Their values are in `em`, which follows the reader's text size as `rem` does in a container query, and are written as ranges too, `(width < 37.5em)`. Components that need one reuse the values of the project rather than inventing a nearby one. Few are needed: one under which the navigation becomes a bottom bar and the modals become sheets, one under which a sidebar becomes a drawer.

CSS custom properties cannot be used inside a media or container query, so the values are repeated literally. A table is therefore their single definition: for each breakpoint of sections 5.2 and 5.3, its value, its container, and what stops fitting under it.

### 5.4. Touch

`@media (pointer: coarse)` in the root stylesheet raises what a finger needs, whatever the width:

| Token               | Role                                     | Fine pointer       | Touch   |
|:--------------------|:-----------------------------------------|:-------------------|:--------|
| `--size-target`     | Smallest side of anything that is tapped | 1.5rem             | 2.75rem |
| `--font-size-input` | Text typed in a field                    | the interface size | 1rem    |

**A control has one drawn size, on every screen.** The height of a button, a segmented control, a dropdown trigger or a field (`--height-control-*`) never depends on the pointer: an interface that swells on a tablet loses its density and its alignments.

What grows is the hit area. A control drawn smaller than `--size-target` takes a shared class, such as `.touch-target`, which extends its area with a pseudo-element without changing how it looks. Four cases differ:

* **Narrow controls side by side**, such as the options of a segmented control, extend in height only: in width, the area of one would cover its neighbour.
* **A control in a dense cell**, such as the add button of a calendar day, keeps its drawn size as its area when a larger one would cover what is next to it, and never goes under 24px.
* **The rows of a list and the days of a calendar** take `--size-target` as their height, since they touch each other and leave no room around them.
* **A text field** keeps its drawn size as its area: an `<input>` holds no pseudo-element, and its label already gives it the focus.

Text fields use `--font-size-input`: under 16px, iOS zooms the page when a field gets focus.

Hover is an extra, never the only way. What appears on hover is hidden inside `@media (hover: hover) and (pointer: fine)` only, and shows on focus too; everywhere else it is visible at rest. Neither the width nor the user agent says whether a screen is touched.

### 5.5. Screen edges and keyboard

Every page declares `viewport-fit=cover` and `interactive-widget=resizes-content` in its viewport meta. Backgrounds then reach the edges of the screen, and what touches an edge keeps its content clear of the notch and the home indicator with `max(<design padding>, env(safe-area-inset-*))`. The shared components that touch an edge (navigation, modal, floating window, toasts) do it once for everyone.

A full-height layout uses `100dvh`, a full-height section of a page `100svh`, each after a `100vh` line for older browsers: `100vh` alone starts under the toolbar of a phone browser.

Android shrinks the page when the keyboard opens; iOS only covers it. A hook measures what is covered through `window.visualViewport`, and the page frame and the modal expose it as a custom property, such as `--inset-keyboard`, so that a message field, the actions of a sheet and a floating window stay above the keyboard. A bottom bar hides meanwhile.

### 5.6. Minimums

Content is never cut, clipped or covered. When it no longer fits, it wraps or the layout is reorganised. The exceptions are the content that is by nature an excerpt (a conversation preview, a file name) and the breadcrumb, which keeps only the parent and the current page on a phone. The smallest supported viewport is `320px`.

## 6. Custom properties as a component API

Beyond global tokens, a component can expose custom properties as its public styling surface:

```css
.button {
  background-color: var(--bg-button, var(--color-primary));
  width: var(--width-button, auto);
}
```

A parent then tunes it by setting those variables, never by overriding the component's declarations from another file:

```css
@container toolbar (width < 30rem) {
  .toolbar__action {
    --width-button: 100%;
  }
}
```

These variables are part of the component's contract: they follow the same `--[property]-[category]` format as global tokens, with the component as the category (`--bg-button`, `--width-button`). Give every one a fallback, itself a token when it is a colour, and document them next to the rule that consumes them. A state suffix goes at the end of the category, after the component (`--bg-button-hover`).

## 7. Motion tokens

Durations are `--transition-*`. A curve is an `--easing-*`; when it is a spring or any curve `cubic-bezier()` cannot express, it is written with `linear()`, sampled over the `--transition-*` that shares its name, so the two are always used together:

| Curve             | Duration              | Shape                                          | Used for                               |
|:------------------|:----------------------|:-----------------------------------------------|:---------------------------------------|
| `--easing-spring` | `--transition-spring` | damped spring, slight overshoot                | presses, thumbs, chevrons, popovers    |
| `--easing-slide`  | `--transition-slide`  | cubic-bezier(0.32, 0.72, 0, 1), fast then soft | a selection that moves between options |

A selection, in a segmented control or in tabs, slides as one block: both edges move together. It moves only when the selection changes: when the width changes, it follows its option at once, otherwise a window being resized would replay the animation at every step. Change a sampled curve by sampling it again, never by editing its points by hand.

A token that scales or stretches an element (`--scale-*`) falls back to `1` under `prefers-reduced-motion`, at the end of the root stylesheet, so a component never repeats it; the transitions themselves are already neutralised by the global rule.

### 7.1. Page transitions

The movement of a navigation says where the user is going. One function drives every page transition, through the View Transitions API when the browser has it; the code that navigates only chooses the kind:

| Kind    | Navigation                                                  | What moves                                                |
|:--------|:------------------------------------------------------------|:----------------------------------------------------------|
| `slide` | A page opened from another one, and the way back            | The page, by a short distance                             |
| `panel` | A list and its detail under the same header                 | What is below the header; the opened item's title travels |
| `tab`   | Tabs of one set, in the direction of their position         | What is below the header, by a shorter distance           |
| `fade`  | Unrelated sections, a page that loaded late, reduced motion | Nothing: the page fades in place                          |

* **Only the page moves.** The navigation and the header bar of the application are never named, so they stay live. The page header stays still under `panel` and `tab` when both pages are at the top, and moves with the page otherwise. A bar that stays on screen above a sliding page has an opaque background, since the page slides under it.
* **A name exists only during a transition.** `view-transition-name` is set when the transition starts and removed when it ends: the same name twice on a page cancels the transition. An item hidden by the scroll of its list does not travel. When a list stays beside its detail, nothing leaves the page: the detail fades in place without sliding.
* **Back is the same movement, reversed.** The kind and direction are given for the forward step; the browser's back button inverts them. Focus goes to the title of the detail on screen, and to the item that was opened when only the list is.

## 8. Adding a new token

Per [NAMING-CONVENTIONS.md](../NAMING-CONVENTIONS.md): a value used in more than one CSS file becomes a variable in the root stylesheet. A value used in exactly one file can stay local to that component's stylesheet. Before adding a new root token, check whether it truly belongs to an existing generic scale (extend that scale) or is genuinely single-purpose (name it after its job, following the word-choice guidance above).

Raw colors are the exception that admits no local escape hatch: every color comes from the palette in `:root`. A one-off hex buried in a component stylesheet is how a palette stops being one.

## 9. Colour

Colours come in three layers. Hex values live in the first two. A component reads the last layer only.

| Layer         | Example tokens                                                                      | Read by     |
|:--------------|:------------------------------------------------------------------------------------|:------------|
| Brand palette | `--color-brand`, `--color-accent-1`, `--color-on-brand`                             | role tokens |
| Neutral scale | `--color-white`, `--color-100` to `--color-10`                                      | role tokens |
| Role tokens   | `--color-primary`, `--color-surface-*`, `--color-success`, `--color-chart-series-*` | components  |

* **The palette comes from the brand guidelines.** Its values are copied, never adjusted in the code. A lighter colour is a palette colour at an opacity, so it follows the page in dark mode instead of becoming a new colour.
* **Every text colour is measured on its background.** Each brand colour has its own text colour (`--color-on-brand`), and each pair holds at least 4.5 to 1. A brand colour that does not reach it on the page is never used for text there: a darker role token is.
* **The neutral scale inverts in dark mode**, so a role token that reads a step of it follows the theme on its own. What must stay dark or light whatever the theme, such as the text on a brand colour, a scrim or a shadow, reads a constant.
* **A role token says what a colour is for, never which one it is.** A badge background is named by its meaning (`--color-surface-tag-positive`, `-pending`, `-warning`, `-neutral`).
* **Success and danger are for statuses only**, never for a chart series or a decoration. Each has a colour for text, icons and fills, and a pale surface behind it.
* **Chart series have one order**, shared by every chart. A chart takes them in order and never skips one to pick a colour it prefers. A series that reads as a success or a failure comes last.
* **A raised surface steps up one shade in dark mode**, where a shadow does not read: a modal, a dropdown or a floating window is lighter than what it covers, and so are the fields it holds.

A new need gets a role token that points at the palette. A component never reads a palette colour because it happens to look right: the day the role changes colour, nothing should have to be found by its hex.

## 10. Shape

The shape of a corner is decided once for the whole design system, never component by component: one default for buttons, fields, cards, modals, tooltips and dropdowns, then a closed list of exceptions, such as pills, chart bars, message bubbles and the dots that mark a value.

The default and its exceptions are read through shape tokens (`--border-radius-control`, `--border-radius-pill`, `--border-radius-circle`), so a change of style is one edit. A new exception is added to the list first.

Surfaces of the same family share one style. Everything that opens above the page (dropdown, menu, calendar, tooltip, floating window) reads the same background, text, shadow and hover tokens.

## 11. Stacking

What floats above the page takes a level, never a number chosen to win over its neighbour:

| Level | Token               | What sits there                                      |
|:------|:--------------------|:-----------------------------------------------------|
| 100   | `--z-index-header`  | The navigation bar that stays above the page         |
| 200   | `--z-index-modal`   | Modals and drawers                                   |
| 300   | `--z-index-popover` | Dropdowns, menus, calendars, tooltips, the skip link |
| 400   | `--z-index-toast`   | Toasts, which stay readable above a modal            |

A level read by several files is in the root stylesheet; one with a single reader stays in its file. A popover is above a modal because it can open from one. A part that must pass just above or below another of the same component adds or subtracts 1 with `calc()`.

Inside a component, `1` and `2` order its own parts. They compete with the rest of the page unless the component forms a stacking context, with `isolation: isolate` for instance.

## 12. Component stylesheets

* **One unique BEM block per component.** Two components must never share a block name, even across pages. All CSS is bundled globally, so `.card` defined twice is a silent collision. Prefix when in doubt (`product-card`, `profile-card`).
* **Animations are utilities, not copies.** When several components share an animation, it lives once as a utility class or shared keyframes that components parameterize; never duplicate keyframes or opacity/transform boilerplate.
* **One shared rule beats N component copies.** When several components declare the same block of typography, extract it into a shared class with modifiers for the differences rather than repeating the declarations.
