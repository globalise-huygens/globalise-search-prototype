# Query syntax prototype, + menu version 3 (`unified/proposal3/`)

The same prototype as [`../proposal2/`](../proposal2/README.md), with a more compact **+** menu that
still lists everything the search can do. Only `app.js` (the menu), `index.html`, `proposal3.css` and
`guide.html` are its own; query expansion and the snippets on their scans come from `../proposal2/`,
the rest from `../proposal/`.

```bash
cd /path/to/globalise-search
python3 -m http.server 8000
# open http://localhost:8000/unified/proposal3/
```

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
  `any ending*`, `similar~1`, `(group)`, `(near each other)~5`, `NOT IN kind`. The examples are in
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

The examples on the start page no longer use `*` fields or regions.
