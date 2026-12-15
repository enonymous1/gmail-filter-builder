# Gmail Filter Builder

[![CI](https://github.com/enonymous1/gmail-filter-builder/actions/workflows/test.yml/badge.svg)](https://github.com/enonymous1/gmail-filter-builder/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Build Gmail filters by filling in a form — no account, no sign-in, no server. Fill in what a message matches, check off what Gmail should do with it, then download one file and import it straight into Gmail.

**Live site:** https://enonymous1.github.io/gmail-filter-builder/

![Gmail Filter Builder — hero headline, round-trip steps, and the five template cards](docs/assets/hero.png)

## Description

Gmail's filter settings are a wall of small text fields. This app turns them into something you can see: pick what a message matches (From, To, Subject, Has the words, Doesn't have, Has attachment, Size) and what Gmail should do with it (Skip the Inbox, Mark as read, Star it, Apply a label, Categorize as, Forward it to, Delete it, Never send to Spam, Always / Never mark as important), stack up as many filters as you need, and export the set as Gmail's own import file.

The export uses Gmail's own filter format — an Atom feed with one `<entry>` per filter and `apps:property` entries for each criterion and action (for example `shouldArchive` for Skip the Inbox, and `size` + `sizeOperator` + `sizeUnit` for a size condition). That is the exact format Gmail produces under **Export filters** and accepts under **Import filters**, so a file from this app imports cleanly and can be re-exported later. The app can also read a Gmail export back in, so you can edit your existing filters here and re-export them.

Everything runs locally in your browser. There is no backend, no account, and no data sent anywhere. Filters autosave to this browser and survive refreshes, so the list is still there when you come back — the XML download is still the durable copy.

### Features

- Match fields (From, To, Subject, Has / Doesn't have words, Size, Has attachment) and action checkboxes (Skip the Inbox, Mark as read, Star it, Apply a label, Categorize as, Forward it to, Delete it, Never send to Spam, Always / Never mark as important)
- Five one-tap templates: Newsletters, Receipts & invoices, Social notifications, Big attachments, VIP sender
- Five starter examples — one for each template — show the shape of a filter; they are demo data only: importing your own filters replaces them, and they are never written to an export
- Live Gmail-search preview for the filter you are building (`from:(…) subject:(…) larger:10M …`)
- Filter list with edit, duplicate, and delete. List order is the order filters were added or imported in; each card shows its position in the export (1, 2, 3…), so the order you see is the order Gmail lists them in
- Cards / Table view toggle (cards are the default): the table shows # | Name | Matches | Actions | Edit Duplicate Delete, with Matches and Actions as pills capped at two rows, and sorting by # or Name (view-only — it never changes the model or the export)
- Action pills: a card above the list shows how many filters use each action — tap one to narrow the cards to that action (tap again to clear); view-only, so order and export are unchanged
- Search: a box under the action pills filters the cards as you type — name, address, subject, label, or any word in the Gmail search text; it combines with the action pills
- Export as `gmail-filters.xml` (download or copy to clipboard), with a live XML preview
- Import an existing Gmail `mailFilters.xml` export — drag the file onto the drop zone, browse for it, or paste the XML — and edit those filters. Exact duplicates (same match, same actions) are skipped and counted in the confirmation toast, so importing the same file twice changes nothing
- Clear all: one button empties the list, with a confirm first (even for just the starter examples); a cleared list stays empty on reload
- Light / Dark / Auto theme picker (Auto is the default and follows the OS live; the choice is stored as the mode, not the resolved theme); thin themed scrollbars; responsive down to mobile widths, with the filter list in two columns on wide displays
- **How it works** dialog (top row, next to the theme picker; deep-linkable as `#how-it-works`): why Gmail uses labels instead of folders, a short history of Gmail/filters/categories, an inline-SVG flow diagram of the export → edit → import round trip, the 1,000-filter limit and the review tools, and the privacy model — static content only, no external requests

### Screenshots

Captured from the live site with demo filters seeded.

| Light | Dark |
| --- | --- |
| ![Gmail Filter Builder in light theme — hero headline, round-trip steps, and the five template cards](docs/assets/hero.png) | ![Gmail Filter Builder in dark theme — hero headline, round-trip steps, and the five template cards](docs/assets/hero-dark.png) |

Desktop, light and dark (Auto follows the OS).

![Builder dialog with the Newsletters template loaded — match fields on the left, actions on the right, filter cards behind](docs/assets/builder-dialog.png)

The builder: what a message matches on the left, what Gmail should do on the right.

| Mobile, light | Mobile, dark |
| --- | --- |
| <img src="docs/assets/mobile-light.png" width="360" alt="Gmail Filter Builder mobile view in light theme — stacked hero and round-trip steps"> | <img src="docs/assets/mobile-dark.png" width="360" alt="Gmail Filter Builder mobile view in dark theme — stacked hero and round-trip steps"> |

Mobile view, light and dark.

### Review tools

For a list imported from Gmail — especially one near the 1,000-filter limit — three toolbar buttons review it and offer fixes. Nothing changes until you apply a fix; each one is listed separately, and the report refreshes after each one. Download the XML first as a backup.

- **Security check:** a heuristic review of the exportable filters. High risk: forwards mail to another address, or matches all mail and then deletes, hides, or forwards it. Medium risk: hides or deletes mail from sensitive senders (bank, password, security, …), or Never Spam + Skip Inbox together. Each finding has a View button that opens the filter in the editor so you can fix it there. The check never changes or deletes anything.
- **Merge Similar:** finds filters that can be combined or removed to free up space. *Merge:* same registrable domain + same other criteria + same actions → one filter (filters from a company's subdomains, like mail8/mail4/notifications5.creditkarma.com, merge together; the merged From lists each subdomain explicitly as an OR, and also matches future senders from those subdomains). *Exact duplicates:* identical criteria + actions → keep one. Each group has a Merge / Keep one button, and a Merge all button merges every group after a confirm.
- **Missing labels:** lists every filter that doesn't apply a label, and suggests one derived from the sender (the registrable domain, title-cased — "Creditkarma", "Apple", "ONE"). Each row has an Apply button and a View button; a filter with no sender gets View only. An Apply all button applies every suggestion after a confirm. Applying a label is a real change — it adds the label action, so the XML Gmail imports carries it.

Recording the YouTube tutorial for this tool? [docs/DEMO-SETUP.md](docs/DEMO-SETUP.md) lists every scripted scene with the exact state and how to reach it, and `demo/demo-filters.xml` is the 18-filter import that produces the Security check / Merge Similar / Missing labels states the 5 starters cannot.

### Known limitations

- **Autosave is local only.** The list autosaves to this browser's `localStorage` and survives refreshes, but there is no account, sync, or JSON backup yet — the XML download is still the durable copy. Clear your browser data and the working copy is gone.
- **Gmail's 1,000-filter limit is enforced in the app.** The row above the list shows `n / 1000`, and adding past 1,000 is refused with an error. Editing an existing filter at the limit still works.
- **Import reports what it skips.** Unknown properties and entries with neither match criteria nor actions are skipped with a reason instead of silently vanishing. An entry with actions but no criteria — a filter that matches all mail — imports so the Security check can flag it. Multi-label filters and `excludeChats` round-trip (there is no Exclude-chats checkbox in the builder, but an imported filter's setting is preserved through edits and re-export).
- **Import de-duplication is exact-match only.** A filter identical in criteria and actions to one already in your list — or earlier in the same file — is skipped and reported in the toast. Near-duplicates (same sender, different actions or criteria) still import; **Merge Similar** is the tool for those.
- **Large lists have no virtualization.** Cards and table rows are persistent elements keyed by filter id, so filtering and searching don't rebuild the list, but a 1,000-filter list still keeps 1,000 elements in the DOM. See [Staff review](docs/STAFF-REVIEW.md) for the full list.

## Prerequisites

- A modern browser: Chrome, Edge, Firefox, or Safari (current versions; the app uses `color-mix()`, `Blob` downloads, and the Clipboard API with an `execCommand` fallback)
- Git, if you want to clone the repository instead of downloading it
- Nothing else. There is no Node.js, no build step, no package manager, and no API key.

## Installation

```sh
git clone https://github.com/enonymous1/gmail-filter-builder.git
cd gmail-filter-builder
```

No install step — there are no dependencies to install. The whole app is `index.html`, `favicon.svg`, and the self-hosted fonts in `assets/fonts/` (plus this README, `LICENSE`, and an empty `.nojekyll` so GitHub Pages serves it as-is).

Alternatively, download the repository as a ZIP from GitHub and extract it. Either way, you have everything.

### Repository layout

```
gmail-filter-builder/
├── index.html            # The entire app: markup, CSS, and JavaScript in one file
├── favicon.svg           # Site icon (red filter funnel)
├── assets/fonts/         # Self-hosted DM Sans + JetBrains Mono (latin variable subsets, OFL)
├── README.md             # This file
├── AGENTS.md             # Per-repo agent notes: commands, boundaries, doc pointers
├── LICENSE               # MIT
├── .nojekyll            # Tells GitHub Pages not to run Jekyll
├── .github/
│   ├── workflows/test.yml  # CI: runs node --test on push / PR
│   └── dependabot.yml      # Monthly grouped GitHub Actions bumps
├── demo/
│   └── demo-filters.xml  # 18-filter import for the YouTube tutorial scenes
├── tests/
│   └── gmail-xml.test.js # node:test, zero deps: XML contract, validation, persistence, guards
└── docs/
    ├── STAFF-REVIEW.md   # Staff-level code review (2026-11-13) with dated notes per change
    ├── DEMO-SETUP.md     # Tutorial scene runbook (pairs with demo/demo-filters.xml)
    ├── workflows.md      # What CI runs, who publishes each action, and why
    └── assets/
        ├── architecture.svg   # Data-flow diagram (referenced below)
        ├── hero.png           # Hero screenshot, light, captured from the live site
        ├── hero-dark.png      # Hero screenshot, dark
        ├── builder-dialog.png # Builder dialog with the Newsletters template loaded
        ├── mobile-light.png   # Mobile view, light (Pixel 7 emulation)
        ├── mobile-dark.png    # Mobile view, dark (Pixel 7 emulation)
        ├── import-dialog.png  # Planned screenshot — not captured yet
        └── round-trip.gif     # Planned animated demo — not captured yet
```

## Local Development

Open the file directly — it works from `file://`, since the app makes no network requests at all: the typefaces are self-hosted in `assets/fonts/`, and if you open a lone copy of `index.html` without that folder they simply fall back to system fonts:

```sh
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

For behaviour closest to the deployed site (correct MIME type, no `file://` quirks), serve the folder instead:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no build and no watcher. There is a test runner: the Gmail XML contract, validation, persistence, search-query, and dialog code are covered by `tests/gmail-xml.test.js` (Node's built-in runner, zero dependencies), which executes the real scripts from `index.html` (the pre-paint theme resolution, then the app) in a stub DOM via the `window.__gmailFilterBuilder` test seam. Run it before committing:

```sh
node --test tests/gmail-xml.test.js
```

CI runs the same command on every push and pull request (`.github/workflows/test.yml`). Edit `index.html`, refresh the browser, and check the change — and run the tests whenever you touch `propsFor()`, `parseFiltersFromXML()`, `validateFilter()`, or the filter model. The remaining architectural weakness the staff review calls out is that the app is one ~2,800-line file with no modules and no types, so the review proposes splitting it into modules before the next feature lands.

### Manual smoke checklist

1. Load the **Newsletters** template (the builder dialog opens), tap **Add filter** — the dialog closes, a sixth card appears (the five starters plus the new one), and the XML preview regenerates.
2. Click **Download .xml** — the file contains `<feed xmlns="http://www.w3.org/2005/Atom">`, `<title>Mail Filters</title>`, and `shouldArchive` (not `shouldSkipArchive`) for a Skip-Inbox filter.
3. Import that same file back via **Import Filters** (drop the file or paste the XML) — the toast reports 1 duplicate skipped and the starter examples removed, leaving just your filter. Then **Clear all** and import the file once more — the filter reappears with Skip Inbox, Mark as read, and the Newsletters label intact.
4. Try adding a filter with no match and no action — the form shows an error and adds nothing.
5. Open the theme picker (top-right icon): Auto follows the OS light/dark setting live; Light and Dark pin the theme and survive a reload. No unreadable text in either mode.
6. Switch the list to **Table** view — the same filters appear as rows, and switching back to Cards shows the cards again.

## Deployment

This is a static site. Any static host works; GitHub Pages is the default.

### GitHub Pages (recommended)

1. Push `main` to GitHub (see the push commands in the release notes, or `git push -u origin main`).
2. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, Folder: `/ (root)`**.
3. The site publishes at `https://enonymous1.github.io/gmail-filter-builder/`. No build step runs; Pages serves `index.html` directly. The `.nojekyll` file is what keeps Pages from processing the site with Jekyll.

### Any other static host

Upload `index.html`, `favicon.svg`, and `assets/` (and `.nojekyll`, if the host is GitHub Pages) to the host's web root — Netlify Drop, Cloudflare Pages, Vercel, or any plain file server. No server-side code, environment variables, or redirects are needed.

## Usage

<!-- ANIMATED GIF — docs/assets/round-trip.gif (max 15 s, 1280×720)
     Place here, at the top of Usage. Must show the full round trip, no cuts:
     load the Newsletters template → Add filter → Download .xml → open Gmail
     Settings → Filters and Blocked Addresses → Import filters → the new
     filter appears. Record it on the real site with real Gmail; do not mock it.
     Replace this comment with: ![Full round trip: build a filter, export it, import it into Gmail](docs/assets/round-trip.gif) -->

1. Open the site.
2. Click **New filter** (or tap a template, or **Edit** on a card) to open the builder dialog. Fill it in, or edit what the template loaded.
3. Click **Add filter** (or **Save changes** when editing) — the dialog closes and the card joins the list. Edit, duplicate, and delete from the card or the table row. Closing the dialog with unsaved changes asks first.
4. Click **Download .xml** to save `gmail-filters.xml`.

### Import into Gmail

<!-- SCREENSHOT 2 — docs/assets/import-dialog.png (1280×720)
     Place here, directly under this heading. Must show Gmail's own import
     dialog: Settings → See all settings → Filters and Blocked Addresses →
     Import filters, with gmail-filters.xml selected and the filter list
     shown before clicking "Create filters". Capture in real Gmail.
     Replace this comment with: ![Gmail's Import filters dialog with gmail-filters.xml selected](docs/assets/import-dialog.png) -->

1. In Gmail on desktop: gear icon → **See all settings** → **Filters and Blocked Addresses** tab.
2. Click **Import filters**, choose the downloaded `gmail-filters.xml`, then **Create filters**.
3. Tick **Also apply filter to matching conversations** in Gmail if you want it to clean up mail you already have.

Import creates new filters — it does not overwrite your existing ones. Try it with one filter first before importing a large set, and stay under Gmail's 1,000-filter limit.

### Import existing filters into the app

Export your current filters from Gmail (same tab → **Export**), then in the app click **Import Filters**: drop the `.xml` file onto the zone, browse for it, or paste the XML. Imported filters are added to your list, where you can edit, duplicate, delete, and re-export them. Importing replaces the starter examples if they are still there — they are demo data and never appear in an export. Exact duplicates are skipped on import — importing the same file twice doesn't double the list, and the confirmation toast says how many were skipped. Near-duplicates (same match, different actions) are kept as-is; **Merge Similar** can combine or remove them afterwards.

## Architecture

The app is deliberately boring: one static file, no framework, no backend. The data flow is a straight line in both directions, with an in-memory list of plain filter objects in the middle.

![Data flow: builder UI and Gmail export both read and write the same in-memory filter list; export serializes it to Gmail's Atom XML, import parses that XML back into filters. No server, no storage.](docs/assets/architecture.svg)

- **Model:** an array of plain filter objects (`{ id, name, from, to, subject, has, hasNot, attach, sizeOp, sizeVal, sizeUnit, labels, excludeChats, example, actions }`). `example` marks the starter filters, which show in the list but never export. No class, no store — that is the first thing the staff review would change.
- **Export:** `buildXML()` serializes the model to Gmail's Atom-feed XML, with `escXml()` escaping every value. The property-name mapping is the load-bearing contract — see the table in the review.
- **Import:** `parseFiltersFromXML()` runs the reverse mapping through `DOMParser`, keeping Gmail's property names as the source of truth and the app's old names only as a backwards-compatibility fallback. `importXMLText()` then drops exact duplicates — identical criteria + actions (`dupKey`, the same key Merge Similar uses; the name is not in the XML, so it doesn't count) — against the current list and within the file itself, and reports the skipped count in the toast.
- **View:** `render()` reconciles persistent card and table-row elements (keyed by filter id) against the model — filtering and searching only toggle which elements show, they don't rebuild the list. Simple and correct at small sizes; wasteful past a few hundred filters (no virtualization, no `DocumentFragment`).

For the full analysis — what is solid, what is fragile, and what to fix first — read [docs/STAFF-REVIEW.md](docs/STAFF-REVIEW.md).

## Privacy

Everything runs locally in your browser. No account, no server, no analytics, no data sent anywhere — and no third-party requests at all: the two typefaces (DM Sans, JetBrains Mono) are self-hosted in `assets/fonts/`, and a Content-Security-Policy (`connect-src 'none'`) makes the browser enforce it. Filters autosave to `localStorage` on this device only.

## Contributing

Issues and pull requests are welcome. Keep the constraints that make this project what it is:

- Static only — no backend, no build step, no framework.
- The XML property names must match Gmail's export format exactly. If you touch `propsFor()` or `parseFiltersFromXML()`, verify the round trip with the checklist in [Local Development](#local-development).
- One clear change per pull request, with the automated tests passing (`node --test tests/gmail-xml.test.js`) and the manual checklist run.

## License

MIT — see [LICENSE](LICENSE).
