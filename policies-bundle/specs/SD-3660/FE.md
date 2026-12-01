# SD-3660 — Terms & Conditions page + shared legal template (FE)

Route `/terms-and-conditions`. Public, unauthenticated, indexable. Title `Terms & Conditions | Castillians`.

## Frame
- Renders **under the site menubar** and **above the platform footer**. It has no header or footer of its own.
- No side panel, no table of contents, no print button, no "read next" card.

## Header band
- `#F8F8F8`, with a 2px `#E5E5E5` rule beneath. Padding `64px clamp(20px,5vw,60px) 40px`, max width 1284px.
- Eyebrow **LEGAL**: Bricolage 14/600, uppercase, 1.2px tracking, `--gray-700`.
- Title: Bricolage `clamp(36px,5vw,52px)`/700, 106% line height, −1px tracking.
- Meta: Montserrat 14/500 `--gray-700`. *Last updated <date>* only when the document has a date. Then *Castille Resources Limited · C 36907 · Malta*.

## Tabs
- 44px tall, `padding: 0 16px`, Bricolage 16px, radius 6px, no border, 4px gap.
- Active: `#FFFFFF`, `inset 0 0 0 1px #E5E5E5`, ink, weight 700. Inactive: transparent, `--gray-500`, weight 600.
- Each tab is an `<a>` to its route. Transitions use `300ms cubic-bezier(0.35,0,0.25,1)`.

## Body
- One column, max 780px. Padding `56px … 96px`. Sections are 48px apart, with `scroll-margin-top` set for the menubar height.
- h2: Bricolage 26/700, number in ink with a 28px minimum width.
- p: Montserrat 15/500, 175% line height, `--ink-700`, `text-wrap: pretty`.
- Clauses: grid `40px 1fr`. Letter in Bricolage 700, ink. 1px `#EDEDED` rule above each, 16px vertical padding.
- Sub-items (i.–v.): grid `34px 1fr`, numeral ink 600.
- **No red text.** Links: ink 600, 2px `#E5E5E5` underline with 3px offset, ink on hover.
- Auto-link emails (`mailto:`), `http(s)` URLs and `castillians.com`.

## Anchors
`#introduction`, `#agreement`, `#agreement-a` … `#agreement-gg`.

## Reuse
The template is shared with SD-3661. Build it once, with the document passed in as data.

---
Jira: SD-3660 · Epic: SD-3659
Prototype: `Legal Pages.dc.html` · Bundle: `page/index.html`
