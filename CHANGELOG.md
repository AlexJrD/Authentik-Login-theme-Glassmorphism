# Changelog

All notable changes to this theme are documented in this file.

Format: [Semantic Versioning](https://semver.org/) (MAJOR.MINOR.PATCH).

## [V4.3.0] — 2026-12-20 (Agents tab themed)

### Added

- **Agents tab** (user interface, `ak-user-agents-page` / `ak-user-agent-list` / `ak-user-agent-form`):
  glass card, transparent table/toolbar/pagination, glass buttons with the accent colour on
  *Create Agent* and a muted red *Delete*, glass *Create Agent* modal (scoped to this page only,
  other modals untouched), styled form fields.
- Mobile: agent rows become cards (Name | Expires, actions top right), like the other settings lists.
- All in a dedicated `AGENTS-START` / `AGENTS-END` block before section 8. Delete the block to revert.

### Verified

- No existing rule changed (258 rules before, 292 after, 0 removed, 34 added, all agent-related).
- Mobile checked on the empty state only (no agent exists yet); populated rows not yet checked.

---

## [V4.2.2] — 2026-12-20 (mobile user tables use the full width)

### Changed

- Sessions, Consent, MFA devices and Tokens cards on phones are now laid out on 2 columns
  (e.g. Last used | Expires, Name | Type), long fields (IP, Permissions, Identifier) span the
  full row. The content no longer hugs the left edge.

---

## [V4.2.1] — 2026-12-20 (CSS consolidation, no visual change)

### Changed

- The three top-level `:root` blocks (easy customization, forced dark palette, PatternFly /
  Authentik variables) are merged into a single `:root` block in section 0.
- Table of contents and a note on the deliberate use of `!important` added at the top of `theme.css`.

### Verified

- Same 254 rules in the same order, same 143 custom properties and values; computed styles of
  all custom properties identical before/after in the browser. Desktop checked after publishing.
- Kept on purpose: `!important` everywhere it was (needed to override Authentik shadow-root
  styles); `ak-user-settings-mfa .pf-c-card` appears in 2 rules because they layer different
  properties (border/blur, then transparent background).

---

## [V4.2.0] — 2026-12-20 (mobile settings tabs and tables, CSS clean-up)

### Changed

- **User settings tabs on phones** (User details, Sessions, Consent, Credentials, Connected
  services): the menu now spans the full width as a 2-column grid of buttons, the current tab
  highlighted in blue, the last odd tab on a full row.
- **Sessions, Consent, MFA devices and Tokens tables on phones**: one card per row with the
  column label above each value, checkbox on the left and actions at the top right. Nothing is
  cut off and no horizontal scrolling is needed. Admin tables keep the compact layout with
  readable headers (sort icons no longer truncate them).

### Fixed / cleaned

- `MOBILE-FIX` block rewritten: duplicate rules merged (admin header, header tools groups),
  tab rules consolidated. Block is now `V4.2.0`.

---

## [V4.1.1] — 2026-12-20 (mobile app library as an icon grid)

### Changed

- **Application library on phones**: the one-app-per-row list (about 2,800px tall with 46 apps,
  Home Assistant at the very bottom) is now a 4-column grid of icons with the name on at most
  two lines. Same groups and titles, no more endless scrolling. Below 768px only; the desktop
  card layout is untouched.
- Grid rules live in a dedicated `LIBRARY-GRID-START` / `LIBRARY-GRID-END` block at the end of
  `theme.css`. Delete the block to get the list back.
- The per-app "⋮" menu of the list rows is hidden in the grid (use the desktop view for it).

---

## [V4.1.0] — 2026-12-19 (mobile layout of the user settings and admin interface)

### Fixed

- **User settings on phones (fields squeezed / cut)**: the vertical tabs (User details,
  Sessions, Consent, Credentials, Connected services) took half of the screen and every
  form row kept its 150px label column, leaving the inputs about 30px wide. Below 768px
  the tabs now sit above the content on several rows (all five visible down to 320px),
  labels are above the fields and inputs are full width.
- **Tables (sessions, consents, MFA devices, admin lists)**: compact cells, words are no
  longer cut in the middle, the Actions column stays reachable (horizontal scroll inside
  the table only when really needed, never on the whole page).
- **Admin interface on phones**: the page header (title + "User interface" button, bell,
  settings, user menu) overflowed the screen (page 600px wide on a 390px display); it now
  wraps on a second line. Toolbars and search fields are full width with buttons wrapping.
- Modals and side drawers never exceed the viewport width.

### Notes

- Everything is contained in one block at the end of `theme.css`, delimited by
  `MOBILE-FIX-START` / `MOBILE-FIX-END`, and wrapped in `@media (max-width: 768px)`:
  desktop rendering is unchanged. Delete the block to roll back.
- Checked with the page emulated at 320, 360, 390, 412 and 600px on 17 screens
  (user library and settings, 15 admin pages, login flow): no horizontal page overflow.

---

## [V4.0.1] — 2026-10-20 (fixes after testing on Authentik 2026.8.4)

### Fixed

- **"Powered by authentik" still visible**: Authentik escapes `<`, `>` and `&` in the
  document copy of the Custom CSS (`_json_script_escapes`), and `<ak-brand-links>`
  renders in the light DOM, so the selector using the `>` combinator never matched.
  All `>` combinators removed from the theme; footer rules rewritten for the light DOM.
- **"Not you?" link blue on the WebAuthn / code / Duo MFA screens**: the link is
  slotted from nested authenticator stages that don't use `ak-flow-card`; now white.
- **Horizontal scroll on the user dashboard on phones**: the "Admin interface" pill
  pushed the user menu off-screen; compact pill below 768px, ellipsis below 400px.
- User menu ("Sign out") kept above the library search bar (header stacking context).

### Changed

- 10px spacing between field labels and inputs on login / MFA / prompt stages.
- README: new desktop screenshots (identification, password, WebAuthn, dashboard),
  compatibility table marked as tested on 2026.8.4, contributor note on escaping.

---

## [V4.0] — 2026-10-20 (Authentik 2026.8.x, responsive rebuild)

### Context

Authentik 2026.8 renders the login page as a CSS grid inside the shadow root of
`<ak-flow-executor>` (wrapped in a new `<ak-drawer>`), and appends the Brand Custom
CSS to **both** the document and **every** web-component shadow root. V3.1.x rules
such as `.pf-c-login { display: flex }`, the `position: fixed` card on
`::part(main)` and `overflow: hidden` on `html, body` now fought that grid: the
card was pushed off-centre (to the right, below the logo box) and long forms could
not scroll on phones.

### Changed — login layout

- Layout now **built on Authentik's native grid**: the theme only re-tunes
  `--ak-c-login*` variables, centres the card row and hides the 75dvh spacer.
- Card width via `--glass-card-width` (30rem), 16px gutters on phones (12px < 560px).
- `sidebar_left` / `sidebar_right` layouts: full-height glass panel.
- Background painted on `body::before` on **every** viewport (Authentik hides it
  below 35rem) and on every non-admin page.
- Logo: `--glass-logo-size` square envelope (220px) that shrinks with the viewport
  height (`clamp(72px, 22dvh, 220px)`, 64px on landscape phones).
- Language picker: centred glass pill in the header row on every viewport,
  glass dropdown via `appearance: base-select` (from VULGA01 2026.5 fix).

### Changed — stages

- All stage styling scoped through `ak-flow-card` (plus `:host()` aliases for the
  three nested authenticator-validate stages) instead of long `:host(...)` lists.
- Social login buttons re-targeted to the 2026.x `<fieldset name="login-sources">`
  (the old `.pf-c-login__main-footer-links` selectors no longer match anything).
- "Stay signed in?" Yes / No side by side, stacked on phones.
- Inputs at 16px (no iOS zoom), 44px min touch targets, autofill kept glassy.
- 10px spacing between field labels and inputs (identification, password,
  MFA code, prompt stages).
- User menu (Sign out) kept above the library search bar (header stacking fix).
- Only the "Powered by authentik" footer item is hidden; Brand footer links stay.

### Removed

- Global `.pf-c-form-control`, `.pf-c-button.pf-m-control`, `.pf-c-input-group`,
  `.pf-c-list.pf-m-inline` rules that leaked into the admin interface.
- Dead selectors (`ak-interface-user-presentation`, `.pf-c-login__container`,
  `.pf-c-login__main-footer-links`, `.pf-c-page::before` backgrounds...).
- `overflow: hidden` / fixed heights on `html`, `body`, `ak-flow-executor`.

### Merged from upstream / forks

- VULGA01 `b939f92` + `0003939` (2026.2 / 2026.5): logo size, background-wrapper
  overlay, glass locale picker.
- PloxPlox: user interface background; Anthony6444: slant hiding;
  WaYyTempest: app icon `object-fit`; sudoBrandino: `-webkit-` prefixes.

### Stats

| Metric | V3.1.3 | V4.0 |
|---|---|---|
| Lines | 3222 | 1853 |
| Login layout strategy | fixed-position card | native Authentik grid |

---

## [V3.1.2] — 2026-05-20 (brand logo size)

### Changed

- **Brand logo size cap raised** from `140×70 px` to `220×220 px` (square envelope).
  Square logos (e.g. ZarAuth crown + wordmark) now display at their full intended
  size instead of being squeezed into a landscape 140×70 frame.
- `object-fit: contain` preserves the aspect ratio — landscape wordmarks still fill
  the width 220 with auto-adjusted height; portrait logos do the opposite. Only
  the bounding box grew.
- `margin-bottom` increased from `12px` to `16px` for slightly more breathing room
  between the logo and the page title.

### Recommended source asset

- **At least 600×600 px** (3× the display size) for crisp rendering on HiDPI/Retina
  screens.
- **PNG with transparent background** so the glass effect shows through.
- File weight **< 50 KB** after optimization (TinyPNG or similar).

### Stats

- No new CSS rules added or removed.
- Single rule modified at line ~2660 (`.branding-logo, .pf-c-brand img, ...`).
- Brace balance: 260 / 260 ✅ unchanged.

---

## [V3.1.1] — 2026-05-20 (cleanup release)

### Refactor — code hygiene, no behavioral change

- **Deduplicated** redundant `:host(...)` rule blocks introduced during iterative
  patches: merged the two `:host(ak-flow-card)` blocks into one, merged the two
  `:host(ak-locale-select)` blocks (layout + color + select styling now in a single
  cohesive rule), merged `:host(ak-form-static) .links a` definitions.
- **Merged** the two `@media (max-width: 768px)` blocks into a single consolidated
  block at the bottom of the file. The mobile rules for `pf-c-form__actions` and
  `ak-stage-user-login` buttons that were in the first block now live alongside
  the rest of the mobile overrides.
- **Consolidated** the two `:root` "shadow-piercing" CSS variable blocks (login-flow
  vars + form/table/tooltip vars) into one. Now all PatternFly variables live in a
  single `:root` block in the "PATTERNFLY CSS VARS" section.
- **No selector or property removed** — only structural cleanup. The cascade order
  is preserved; visual output is byte-for-byte identical to V3.1.

### Documentation

- Added **mobile screenshots** to the README (login identification, login password,
  dashboard, user settings) in a 2×2 table layout.
- Renamed README section "Previews" with explicit subsections **🖥️ Desktop** and **📱 Mobile**.
- Updated all version references from `V3.1` to `V3.1.1`.

### Stats

| Metric | V3.1 | V3.1.1 |
|---|---|---|
| Lines | 3177 | ~3167 (−10) |
| Brace balance | 266 / 266 | 260 / 260 ✅ |
| `:host(ak-flow-card) {` blocks | 2 | 1 |
| `:host(ak-locale-select) {` blocks | 2 | 1 |
| `@media (max-width: 768px)` blocks | 2 | 1 |
| Mobile screenshots | 1 | 4 |

---

## [V3.1] — 2026-05-20 (Authentik 2026.2.3 compatibility fork)

### Context

Authentik 2026.x introduced a major refactor of its frontend components, adding a new Shadow DOM wrapper layer (`<ak-flow-card>`, `<ak-flow-input-password>`, `<ak-form-static>`, `<ak-locale-select>`, etc.) and switching some elements to PatternFly v5 conventions. Many CSS rules in V3.0 that targeted the old structure stopped matching anything. This release audits the V1.1/V3.0 codebase against Authentik 2026.2.3's actual DOM and replaces dead selectors with `::part()` routes that work from the document level.

### 🔴 Hard bugs fixed

- **Invalid `:contains()` pseudo-class** removed (was jQuery syntax, never worked in CSS — silently dropped 3 rules including "Powered by authentik" hide). Replaced by the existing `.pf-c-list.pf-m-inline` fallback.
- **Broken CSS block at line ~1860** — 7 free-floating CSS declarations and 2 stray closing braces that left brace count unbalanced (180 `{` vs 182 `}`). Removed entirely.
- Brace count now balanced (252 / 252).

### 🟠 Dead code / duplicates cleaned

- 9 groups of duplicated CSS rules eliminated (~120 lines).
- `:host(ak-user-settings-source-oauth)` (host name doesn't exist) → replaced by the real `:host(ak-user-settings-source)`.
- `:host(ak-interface-user) .pf-c-page__header-tools-item a.pf-c-button.pf-m-secondary` (the admin button is slotted via `<slot name="extra">`, not inside header-tools-item) → removed.
- Stray duplicate background-rule blocks for `:host(ak-library-impl), :host(ak-interface-user)` → consolidated.
- Triple comment banner "FIX DASHBOARD MOBILE" → single banner.

### 🟢 New Authentik 2026.x components supported

These web components were introduced/changed between 2025.10 and 2026.2.3:

| Component | Coverage |
|---|---|
| `<ak-flow-card>` | Transparent wrapper around each stage; titles + helper text styled |
| `<ak-form-static>` | Avatar + username block on password/MFA stages — glass-styled |
| `<ak-flow-input-password>` | Replaces the old `.pf-c-input-group` — glass blur on password input |
| `<ak-locale-select>` | Language picker centered horizontally at the top via `left: 50vw + translateX(-50%)` |
| `<ak-tabs vertical="">` | Vertical tabs in user settings — uses `.pf-c-tabs__link` (not `__button` as in 2025.x) |
| `<ak-empty-state>` | Loading/empty states centered with text styling |
| `<ak-spinner>` | Web component spinner colored white |
| `<ak-nav-buttons>` | Top header tools wrapper |
| `<pf-tooltip>` | PatternFly v5 tooltip with CSS variables for theme |
| `pf-m-block` variant | Block-level buttons on all MFA/login stages — text wraps, full-width |
| `pf-m-icon` variant | Password input variant — glass styling |
| `<fieldset class="pf-c-form__group pf-m-action">` | New form action wrapper recognized |

### 🟢 Dashboard improvements (2026.x)

- `<fieldset part="app-group">` — new app group styling (transparent, white headers, no separator)
- `<div part="card-wrapper">` — new card wrapper transparency
- App card `⋮` action menu (`<menu popover>`) — glass-styled via `ak-library-impl::part(card-header-actions-menu)` with full sub-parts (action, publisher, description, action button)
- Hidden the new 2026.x `<div part="background-default-slant">` decorative element that conflicted with our full-viewport background

### 🟢 Login flow fixes

- **No more vertical scroll on login** — body/html locked to `100vh; overflow: hidden` when `<ak-flow-executor>` is present; the `<main>` glass box uses `position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%)` for true viewport centering.
- **No more horizontal scroll inside the box** — `overflow-x: clip` (stricter than `hidden`) absolutely prevents scrollbar creation even when child elements force their width.
- **Long button labels wrap** — buttons like "Sélectionnez une autre méthode d'authentification" wrap on multiple lines instead of overflowing.
- **Main box widened to 600px max-width** for desktop, comfortable for long French labels.
- **Locale picker centered on every viewport** — desktop, tablet, mobile portrait/landscape — using viewport units (`50vw`) instead of percentage-of-containing-block.
- **Palo Alto / brand logo centered** via `ak-flow-executor::part(branding)`.

### 🟢 User Settings + Dashboard background

- **Full-viewport background image** moved from `.pf-c-page` (which lives in a shadow root that doesn't receive Custom CSS) to `html, body` directly.
- **All inner wrappers transparentified** via `::part(page)`, `::part(page__header)` so the body's fond shows through.
- **Admin panel still gets its opaque background** via `:host(ak-interface-admin) .pf-c-page` — fond stays invisible there.

### 🟢 PatternFly CSS variables at `:root` for shadow-piercing

Form inputs, tables, tooltips, cards, buttons, empty states — all themed via `--pf-c-*` and `--pf-v5-c-*` variables that inherit through every shadow boundary. This is the only way to style deeply nested elements (like `<input>` inside `<ak-form-element-horizontal>` inside `<ak-user-stage-prompt>` inside `<ak-user-settings-flow-executor>` inside `<ak-user-settings>`) that have no exposed `part`.

### 🟢 Mobile responsive improvements

- Locale picker centered horizontally at the top (`left: 50vw + translateX(-50%)`) — never off-screen.
- Tables in user settings get horizontal scroll on small screens via `::part(table-container)`.
- Table cell font-size and padding reduced on mobile.
- Login `<main>` glass box has stronger blur (`backdrop-filter: blur(18px) saturate(140%)`) on mobile.
- Buttons wrap their text on small viewports to avoid overflow.

### 📊 Stats

- Lines: **2273 → 3032** (cleanup + 2026.x additions)
- Brace balance: **180/182 ❌ → 252/252 ✅**
- Invalid CSS removed: 3 `:contains()` rules + 1 broken syntax block
- `ak-user-settings-source-oauth` (non-existent host): **4 occurrences → 0**
- New shadow component selectors: **~25 new `::part()` routes**

---

## [V3.0] — 2025 (original VULGA01 release)

Original glassmorphism theme by [VULGA01](https://github.com/VULGA01).
Tested on Authentik 2025.10.3.

See the [original repository](https://github.com/VULGA01/Authentik-Login-theme-Glassmorphism) for V3.0 history.
