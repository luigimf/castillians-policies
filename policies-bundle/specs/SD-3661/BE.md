# SD-3661 — Privacy & Cookie Policy page (BE)

No API and no writes. The page is static content.

## Content
- Served from the **same content source** as SD-3660. It is shared with every existing Privacy view: the `manager-sign-up` modal, the engineer sign-up modal, and My profile → Privacy Policy.
- Shape: `content/legal-content.js` → `privacy`. The sub-processor table is a `table` block with `head[3]` and `rows[n][3]`.
- `updated` ("16 September 2024") is stored with the text. **Publishing new text without updating the date is refused**, because the date must never lag the copy.

## Routing
- `GET /privacy-policy` → 200, server-rendered or prerendered.
- The footer's **Privacy** link and any cookie banner link point here. The cookie banner links to `/privacy-policy#cookies`.

## Not in scope
Menubar, footer, the change-notification email mentioned in section 18.

---
Jira: SD-3661 · Epic: SD-3659
Prototype: `Legal Pages.dc.html` · Bundle: `page/index.html`
