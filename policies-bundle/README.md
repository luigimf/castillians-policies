# Terms & Privacy pages — handoff bundle

Jira epic **SD-3659**. Stories: SD-3660 (Terms & Conditions page + shared legal template), SD-3661 (Privacy & Cookie Policy page).

```
page/index.html            the template, self-contained — open it in a browser
content/legal-content.js   the legal copy, structured (window.CASTILLIANS_LEGAL)
specs/<key>/FE.md, BE.md   one folder per story
```

## page/index.html

A **reference implementation**, not production code. It is one self-contained file that opens offline. Switch documents with the tabs, or open it at `#/terms-and-conditions` or `#/privacy-policy`. Any section can be deep-linked as `#/<slug>/<section-id>`.

In production the routes are real paths: **`/terms-and-conditions`** and **`/privacy-policy`**, with the section anchor as a normal `#fragment`.

| In the bundle | In production |
|---|---|
| No menubar | The page renders **under the site's existing menubar** |
| No footer | The **platform footer** renders below the content |
| Copy in `content/legal-content.js` | **One content source** shared with the existing Terms/Privacy modals (decision on SD-3659) |
| Hash routes | Real routes, and the tabs are real links |

## content/legal-content.js

The copy as supplied on 1 Dec 2026, structured per document as `sections[] → blocks[]`. Block types:

| Type | Renders as |
|---|---|
| `p` | Paragraph, with an optional bold `lead` |
| `h3` | Numbered sub-heading (4.1, 15.1) |
| `list` | Lettered list **a., b., c.**, with nested `children` as **i., ii., iii.** Never bullets |
| `clauses` | Terms clauses **a.–gg.**, each with an optional i.–v. sub-list |
| `refs` | The Terms' i./ii. references to the other document |
| `table` | The sub-processor table |

Section `id`s are the public anchors. **Don't rename them once live**, because links in emails and contracts will depend on them.

## Open copy issues

Listed on SD-3659. Legal must confirm them before go-live. In short: two registered addresses, mixed `@castilleresources.com` / `@castillians.com` emails, link targets added where the source had none, dated GDPR and Internet Explorer wording, and no last-updated date on the Terms.
