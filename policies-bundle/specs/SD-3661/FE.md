# SD-3661 — Privacy & Cookie Policy page (FE)

Route `/privacy-policy`. Public, unauthenticated, indexable. Title `Privacy & Cookie Policy | Castillians`.

Uses the **SD-3660 template unchanged**. The active tab is *Privacy & Cookie Policy*. The meta line reads *Last updated 16 September 2024* (date in ink 600), then the company line.

## Numbering
- Unnumbered **Overview**, then sections **1–18**.
- h3 sub-sections **4.1, 4.2, 4.3, 15.1**: Bricolage 18/700, number in ink with a 34px minimum width.
- **Lists are lettered**: grid `40px 1fr`, letter **a., b., c.** in Bricolage 700, ink, 12px gap.
- **Nested lists**: grid `34px 1fr`, **i., ii., iii.** in ink 600, 8px gap.
- An optional lead-in (`lead`) is ink 700, followed by body text.
- **Never bullets.**

## Sub-processor table (#sub-processors)
- `table-layout: fixed`. Columns 26% / 42% / 32%: **Sub-processor · Purpose · Hosting location**.
- No outer box and no header fill. th: Bricolage 13/600, `--gray-700`, bottom-aligned, 2px `#E5E5E5` bottom rule, 12px bottom padding.
- td: 14px vertical padding, top-aligned, 1px `#EDEDED` bottom rule. Column 1 ink 600, others `--ink-700` 500.
- Wrapper `overflow-x: auto`, table `min-width: 560px`.

## Anchors
`#overview`, `#contact-point`, `#information-you-give`, `#information-about-you`, `#how-we-use`, `#legal-basis`, `#disclosure`, `#your-obligations`, `#third-party-access`, `#entity-transfers`, `#data-security`, `#data-storage`, `#sub-processors`, `#data-minimisation`, `#your-rights`, `#cookies`, `#third-party-transfers`, `#complaints`, `#changes`.

`#cookies` is linked from the Terms introduction.

---
Jira: SD-3661 · Epic: SD-3659
Prototype: `Legal Pages.dc.html` · Bundle: `page/index.html`
