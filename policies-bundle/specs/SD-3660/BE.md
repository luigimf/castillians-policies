# SD-3660 — Terms & Conditions page (BE)

No API and no writes. The page is static content.

## Content
- The Terms copy is served from **one content source** shared with the existing Terms modals (`manager-sign-up`, engineer sign-up). Which source that is gets decided on SD-3659 before build.
- The shape follows `content/legal-content.js` → `terms`: `{ slug, title, updated|null, sections: [{ id, num, title, blocks[] }] }`.
- `updated` is null today. When legal supplies a date, it is stored with the text and changes only when the text does.

## Routing
- `GET /terms-and-conditions` → 200, server-rendered or prerendered so the text is indexable.
- The footer's **Terms & Conditions** link points here.

## Not in scope
Menubar, footer, email notifications.

---
Jira: SD-3660 · Epic: SD-3659
Prototype: `Legal Pages.dc.html` · Bundle: `page/index.html`
