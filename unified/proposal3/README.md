# Query syntax prototype, + menu version 3 (`unified/proposal3/`)

The same prototype as [`../proposal2/`](../proposal2/README.md), with a more compact **+** menu that
still lists everything the search can do. Only `app.js` (the menu, the page without a landing page), `index.html`, `proposal3.css` and
`guide.html` are its own; query expansion and locating snippets on their scans come from `../proposal2/`,
the rest from `../proposal/`.

```bash
cd /path/to/globalise-search
python3 -m http.server 8000
# open http://localhost:8000/unified/proposal3/
```

## The page

- **No landing page.** The page opens on the results, on the Documents tab. Without a search it
  lists all documents, **shuffled with a seed that changes daily** (`DAILY_SEED`, a
  `function_score` with `random_score` on `_seq_no`, about 15 ms). Without a query every document
  scores the same, and Elasticsearch would return them in index order: the first page was ten
  documents from inventory 1968. Oldest first would open on wrongly dated documents (two "1600"s
  taken from amounts in the title). A daily seed is the same for everyone on a day, so paging,
  the back button and shared links keep working. The sort menu calls it "Shuffled (no search
  yet)"; once there is a query it is "Relevance" again. The facets on this page give an overview
  of the whole collection.
- **Two columns, centred** (at most 1360px wide). Under the banner and the header, the facets have
  their own column, starting level with the bar; the bar, the + menu and the results share the
  other. The + menu is part of that column, so it pushes the results down and never covers the
  facets.
- **Annotations are not clickable.** Clicking a tagged word in a snippet no longer adds it to the
  search; it opens the scan, like the rest of the snippet.
- **No "Read annotated text" or "Open in viewer"** on document results (`actions: false` in
  `../render.js`). The title opens the viewer at the document, a snippet or its scan number at
  that scan.
- **No scan thumbnails** next to the snippets; the scan number (`Scan 371`) still links to the
  viewer at that scan.
- **Small screens (below 960px):** one column. The facets are a full-screen panel behind a
  **Filters** button next to the sort, which shows how many filters are on (`Filters (2)`).
  Picking a value searches straight away; **Show results** or Escape closes the panel. Below
  640px undo and redo are hidden from the bar (the keyboard shortcuts still work), the placeholder
  is shorter, the brand and the guide link share a line, the archive breadcrumbs show only the
  inventory's own entry (the others were cut down to "De…"), and the menu rows stack.

## The menu: an index plus one detail line

The menu tries to be comprehensive (so people know what exists) without being long. It lists
every item but explains almost nothing inline:

- **One line on how searching works** at the top: words search the text, a field such as
  `place:` searches what is tagged, a picked suggestion is one record in all its spellings. Plus
  a link to the full guide.
- **Rows, in this order:** Match (how words are matched) · Combine · Documents · Mentions
  (persons with role, occupation, status and ethnicity; then place, ship, organisation, event,
  concept).
- **Fields show their own syntax** (`person:`, `year:`), with no separate label. Where the field
  name and the plain word differ, the menu uses the plain word as the field: `occupation:` (alias
  of `profession:`) and `ethnicity:` (alias of `identity:`; the detail line and the guide say these
  are the Company's labels for ethnic or religious groups, the thesaurus's ethno-religious
  appellations).
- **Match and Combine show what an operator does, not an example:** `"exact phrase"`,
  `* any letters`, `? one letter`, `similar~1`, `(group)`, `(near each other)~5`, `NOT IN kind`. The examples are in
  the detail line's **Try**. The proximity hint says the 5 can be changed and that the brackets
  take any number of words, phrases and mentions (also with OR).
- **Every field that has suggestions says what it finds without picking**, which differs per
  field: names containing the text (person, ship, organisation on their tabs; settlement,
  archive), the words inside a tagged person or place (role, occupation, status, ethnicity,
  place), the text as written (person, ship, organisation in documents), an exact type name
  (event), or nothing (documenttype; concept outside the Thesaurus tab).
- **One detail line at the bottom.** Pointing at a chip (after 120 ms, so moving the pointer down
  across other chips doesn't change it), focusing it with the keyboard, or tapping it once on a
  touch screen shows what it does, an example to **Try** (adds it to the query), and **more ↗**,
  a link to that item's section in [`guide.html`](guide.html). A click, Enter, or a second tap
  adds the chip itself.
- **The values stay in the autocomplete**: event types, concepts, statuses and so on are not
  listed in the menu.

The guide is meant as a reference for one item at a time, reached from the detail line, not as
something to read in full.

Compared with version 2, these are gone:

- the "any person / place / ship / group / event" items (`person:*` etc.): heavy on the server;
- the "Any person" etc. suggestions in the autocomplete (`configureSuggestions({ any: false })` in
  `../proposal/suggest.js`; the other versions keep them) and in the pill popover, where "Any person
  containing …" is now "Every person whose name contains …" (that is `person:coen`, not a wildcard);
- the text regions (`header:( … )`, `margin:( … )`), from the menu, the pill popover and the
  autocomplete (`regions: false`);
- `NOT IN place:*` is shown as `NOT IN place`: a bare field name after `NOT IN` now means "any
  annotation of this kind" (in `../proposal/query.js`, so all versions accept it; `place:*` still
  works there). The field name is coloured as a field in the bar.

