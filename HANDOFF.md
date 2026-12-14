# FSA course site — status & notes

## What this is

A static mini-site with the slide decks for the "Financial Statement Analysis"
course (taught in English), converted from PowerPoint to a self-contained HTML
site for Jorge to share with students and update through the course.

Repo: `https://github.com/jorgegallud-boop/FSA` · live at
`https://jorgegallud-boop.github.io/FSA/`

Local working copy: `OneDrive - UVa\OTROS\Claude\FSA` (moved here 2026-09-09 from
`OneDrive - UVa\DOCENCIA\FSA\site`). The raw course materials stay in
`DOCENCIA\FSA`; when a deck changes, copy it into this repo's `source-pptx/` and
push. From 2026-09-10 Jorge works on this from **one machine only** (university),
so the folder can stay inside OneDrive; normal flow is edit → commit → push (no
`git pull` needed).

## How it is built (see README.md for the short version)

- `scripts/template.html` — the whole page (HTML/CSS/JS) with one `__*_JSON__`
  token per `data/*.json` file (deck, overrides, about, materials, glossary,
  accounts).
- `scripts/build_site.py` — substitutes the `data/*.json` files into the template
  and writes `index.html`. No content processing; just string replace.
- PWA static files at the repo root — `manifest.webmanifest`, `sw.js`, the icons
  — are **not** built; Pages serves them as-is. `scripts/make_icons.py` (Pillow)
  regenerates the icon set when the mark changes.
- `scripts/extract_pptx.py` — regenerates `data/deck_data.json` from
  `source-pptx/*.pptx` (needs `python-pptx`). Speaker notes are deliberately not
  extracted. `#`-prefixed speaker-cue text boxes are dropped.
- The **overrides layer**: `data/overrides.json` is merged over `deck_data.json`
  *in the browser* (`applyOverrides()` in the template). This is why re-running
  the extractor never disturbs the hand fixes. Keyed by unit id + 1-based slide
  number in `deck_data.json` (= the site number unless the unit uses `drop`).
- `.github/workflows/build.yml` — on every push touching `source-pptx/`,
  `scripts/`, `data/` or the workflow, CI rebuilds `index.html` (and re-extracts
  if a `.pptx` changed) and commits the result. So **no local Python is needed**
  for normal edits.

## Done in the second session (Claude Code)

- Repo moved into `FSA/site/` inside the course folder.
- Split the monolithic `build_site.py` into `template.html` + a tiny builder.
- Added the `overrides.json` layer and, on top of `deck_data.json`:
  - removed the `#faithful_image` speaker tag (U1);
  - fixed the "Unit 1 / introduction" divider capitalisation;
  - gave the six untitled PGC balance-sheet / income-statement screenshots real
    titles + captions (U2);
  - rebuilt the three PowerPoint T-account "shape" slides as CSS concept
    diagrams instead of broken HTML tables (U2 slides 6, 7, 12);
  - renamed the "TH" slides to "Talent Hackers …" and labelled the
    Talent Hackers / Catenon worked-example company (U4);
  - disambiguated the duplicate "Example 1/2/3" slide titles (U4).
- New **About the course** page (`#/about`), content in `data/about.json`,
  summarised from `00 UVa_GuiaDocente_2026_english_rev.docx`. Linked from the
  index footer.
- `index.html` now carries `<meta charset>` + viewport and per-view
  `document.title`; images have alt text and a "click to enlarge" hint.
- CI workflow added.

## Third session (2026-09-08)

- Pushed to GitHub; Pages live at https://jorgegallud-boop.github.io/FSA/.
- Added **per-unit exercise / reference pages** — separate routes
  `#/unitN/exercises` and `#/unitN/references`, content in `data/materials.json`
  (`.exercises` / `.references`), rendered by `renderExercises()` /
  `renderReferences()`. Linked separately from the index (sub-rows under the
  unit) and the deck top bar.
  - U2: MAPACHE / CUERDA / LINUX (financial statements) + two corporate-income-tax
    exercises, all transcribed from the `Exercises` .docx; CUERDA's given
    statements and the small CIT tables are rendered inline.
  - U3: the cash-flow exercise (`03 Exercise CF`) with its income statement, and
    TRES, S.A. (`03 Exercise complete` — a .docx despite the `.doc` extension)
    rendered as prompt + note pointing to the download (its comparative balance
    sheet / P&L / 6 notes / blank templates are large and left in the file only).
  - Reference material for U2: FS models (`02 Models` PDF + Excel) and the
    Spanish GAAP text (`02 SGAP.pdf`).
  - Source files copied into `site/materials/` with clean, space-free names and
    served by Pages as downloads. `.gitattributes` marks doc/docx/xlsx/pdf binary.
- `data/materials.json` is keyed by unit id; slide-number-independent, so it is
  unaffected by re-extraction. Only U2 and U3 have entries.

## Fourth session (2026-09-09)

- `01 Slides.pptx` refreshed (Jorge's course-evaluation edits).
- Jorge split the old 15-slide unit 4 into `04.pptx` ("Financial Analysis",
  3 slides) + `05.pptx` ("Profitability Analysis", 13 slides). Added `unit5` to
  `extract_pptx.py` FILES and to `ORDER`. The old `unit4` overrides moved to
  `unit5` verbatim (slide order matched); new `unit4` only fixes its divider.
- **`overrides.json` `_config.hidden`** = `["unit3","unit4","unit5"]`. Hidden
  units get no index row and no nav but still build and are reachable by direct
  `#/unitN/1` link (for previewing). Empty the list to publish. Wiring:
  `visibleUnits()` / `isHidden()` in the template.
- **Bug fixed:** `extract_pptx.py` `TITLE_LAYOUTS` matched by `startswith`, so
  `"título"` caught the normal content layout `"Título y objetos"` and, on the
  first real CI run of this (session-2) extractor, every content slide came out
  as a divider with its bullets/tables dropped. Now matches the layout name
  exactly. The workflow also re-extracts when `scripts/extract_pptx.py` changes,
  not only when a `.pptx` does.
- **Glossary** (`data/glossary.json`, `#/glossary`) and **PGC accounts**
  (`data/accounts.json`, `#/accounts`) support pages added. English. Accounts
  are a course-curated subset of the PGC Part-4 chart (English names from
  `02 SGAP.pdf`). Published 2026-09-09 (`_config.hiddenPages` now empty); linked
  from the index footer.

## Fifth session (2026-09-10)

- **Unit 1 trimmed to just the unit.** The three pre-unit slides (course-title,
  "Course programme", "Course evaluation") are dropped, so U1 now opens on its
  "Unit 1 — Introduction" divider like every other unit. Their substance already
  lived on the About page (Contents + Assessment); added one line there about the
  exam calendar. This retires the "course-evaluation slide" to-do.
  - New **`drop`** key in `overrides.json` (bool, removes a slide from the
    rendered deck). `applyOverrides()` collects dropped indices and splices them
    **after** applying every other keyed fix, so override keys stay aligned with
    positions in `deck_data.json` no matter what is dropped. `unit1` keys `1`,
    `2`, `3` = `{drop:true}`; keys `4`/`7` unchanged and still land correctly.
- **PWA / installable app.** `manifest.webmanifest`, `sw.js` and the icon set
  (`icon-192/512.png`, `apple-touch-icon.png`, `favicon-32.png`, `favicon.svg`)
  live at the repo root and are served by Pages as-is. `scripts/make_icons.py`
  (needs Pillow) regenerates the icons — an "FSA" serif wordmark, cream on teal.
  Head links + apple/theme-color meta + the SW registration are in
  `template.html`. SW = network-first for same-origin, cache-first for Google
  Fonts, offline navigations fall back to the cached `index.html`. Bump `CACHE`
  in `sw.js` to force old entries out. Install: Android/desktop Chrome from the
  manifest; iOS via Add to Home Screen (apple-touch-icon + `apple-mobile-web-app-
  capable`). Verified live 2026-09-10: SW active and controlling, cache populated,
  manifest + icons all 200. "Add to Home Screen" on a real phone still to confirm.
- **Glossary search.** `#/glossary` has a live filter box: `renderGlossary()`
  emits `.gl-search` + a clear button + a `.gl-nomatch` line; `wireGlossarySearch()`
  matches the query against the term (`<dt>`) only, not the definition
  (diacritic-folded via `foldText()`), hides non-matching items and empty
  sections, and hides the section-jump nav while a query is active. `#/accounts`
  is unchanged.
- **Glossary content.** Added Income / Expense / Collection / Payment to *Income
  statement items* (to teach that income ≠ collection and expense ≠ payment);
  expanded "Asset" / "Liability" with the economic-structure / financial-structure
  framing (use of funds vs origin of funds). Also linked the Weygandt textbook
  (About → Main references) to its authorised Campus Virtual copy; About list
  items now accept `{t, href, suffix}`.
- Office 145 now shows next to the email (index footer + About → Contact).
- **Full-screen key.** Press **F** anywhere (except in a text field) to toggle
  the Fullscreen API — `toggleFullscreen()` on the global keydown handler. The
  index blurb mentions it.
- **QR code (files only, not on the site).** `qr.svg` / `qr.png` at the repo
  root, generated by `scripts/make_qr.py` (needs `segno`) from
  `https://jorgegallud-boop.github.io/FSA/`. Jorge uses them in slides / handouts
  to send students to the site; there was briefly a `#/qr` page but he asked for
  it removed. `https://jorgegallud-boop.github.io/FSA/qr.png` is a stable URL.

## Sixth session (2026-09-11)

- **Audit-report footnote (U2 slide 4).** Jorge added an asterisk to "Audit
  report" in the abbreviated-accounts table plus a footnote textbox ("*The
  obligation to audit has its own thresholds, which are lower.") directly in
  `02.pptx`, matching a nuance flagged when reviewing that slide's content
  against TRLSC art. 257/258/263. Copied the refreshed `02.pptx` into
  `source-pptx/`, re-ran `extract_pptx.py` — confirmed via diff against the
  previous `deck_data.json` that this is the **only** change anywhere in the
  deck (same 27 slides, only slide 4's table + asides differ). A plain textbox
  extracts as an `asides` entry, which renders as the flagged dashed-border
  `.aside-note` pill (meant for speaker cues) — wrong look for a citation aimed
  at students. Used the existing override mechanism instead: `unit2."4"` sets
  `hideAsides: true` + `caption: "*The obligation…"`, so it renders as the
  quiet `.diagram-cap` line under the table, same as any other slide caption.
- **U2 exercises: Part 1 / Part 2 labels + a MAPACHE paragraph split.**
  `materials.json` unit2 exercise-set names are now "Part 1 — Financial
  statements (BS, P&L)" and "Part 2 — Corporate income tax (CIT)" (were
  "Financial statements" / "Corporate income tax"). Also mirrored a paragraph
  break Jorge added in `02.1 Exercises FS.docx` (split the tax-liability/payroll
  sentence from "MAPACHE has granted its employees a loan…" into its own
  bullet) — refreshed `materials/unit2-financial-statements.docx` from the same
  source file. Diffed both `.docx` paragraph-by-paragraph first to confirm that
  split was the only change.

## Seventh session (2026-09-16)

- **U2 Part 1 item order: CUERDA now before MAPACHE.** Jorge moved the whole
  CUERDA block (caption + both tables) in `02.1 Exercises FS.docx` to before
  the MAPACHE exercise; LINUX stays last. Checked with a body-order dump
  (paragraphs *and* tables interleaved, not just `python-docx`'s `.paragraphs`,
  which skips table cells and would have hidden this) and a table-by-table
  content diff — confirmed the reorder was the only change, every table and
  paragraph byte-identical otherwise. Reordered the `items` array in
  `materials.json` unit2.exercises.sets[0] to match (CUERDA, MAPACHE, LINUX)
  and refreshed `materials/unit2-financial-statements.docx` again.

## Eighth session (2026-10-28)

- **U2 Part 2, Exercise 1, point 8 reworded.** "entitled to tax deductions of
  €750" now reads "tax deductions of €750 pending application from previous
  years" (first drafted longer, trimmed at Jorge's suggestion), so it is clear
  they are carried-forward deductions (deferred tax asset, account 4742) whose
  asset must be derecognised. Changed in all three places so
  they stay in sync: `02.2 Exercises CIT.docx` (the master, edited in
  `DOCENCIA\FSA`), its copy `materials/unit2-corporate-income-tax.docx`, and
  `data/materials.json`.
- Pulled 8 commits from another session's penguin-favicon experiment (2026-10-22);
  they were reverted within the series, net diff empty.
- Reminder: the exams in `DOCENCIA\FSA\Examenes\` (reworked 2026-10-05) are
  deliberately **not** in the repo — confidential.

## Ninth session (2026-11-01)

- **Unit 2: finance leases.** Jorge's master is now `DOCENCIA\FSA\02 Slides.pptx`
  (renamed from `02.pptx`; the repo copy keeps the name `source-pptx/02.pptx`).
  New block before the grants: slide 24 "Finance leases (RMS 8th)" (definition +
  the LIS art. 106 rules), 25 exercise 8 (statement + lease schedule, from
  supuesto 9 of Sofía's `AEF\Otros\Sofía\Tema 2.2 Supuestos.pptx`), 26 its
  solution — **hidden in PowerPoint** and kept off the site. Grants exercises are
  now 9 and 10. Slides 1–20 unchanged, so the unit2 overrides (keys 4–14) still
  line up.
- **Hidden slides = off the site.** `extract_pptx.py` skips slides with
  `show="0"`. Because the repo (and Pages, which serves `source-pptx/`) is public,
  decks are copied in with `scripts/publish_pptx.py`, which deletes hidden slides
  from the copy and scrubs their titles from `docProps/app.xml`. Checked: no part
  of `source-pptx/02.pptx` contains the solution.

## Tenth session (2026-11-04)

- **Jorge renumbered the course.** Corporate income tax left unit 2 and is now
  unit 3, so the site went from 5 to 6 units: unit1 Introduction, unit2 Financial
  Statements I, unit3 Corporate Income Tax, unit4 Financial Statements II, unit5
  Financial Analysis, unit6 Profitability Analysis. Units 4-6 stay hidden in
  `overrides.json`.
- **Annex.** `03-4 Slides annex.pptx` (grants and financial assets at fair value)
  is a deck of its own, key `annex`, listed between units 3 and 4 and belonging to
  neither. The index now shows each unit's own number, and "–" for the annex, so
  it does not shift the numbering.
- `source-pptx/` file names now match the masters in `DOCENCIA\FSA`. Hidden
  solutions (03 Slides 13, annex 7-8) were removed by `publish_pptx.py`.
- Materials: the CIT sheet moved to unit 3; `04 Exercises.docx` joins the two old
  unit 3 sheets into `materials/unit4-cash-flow-and-changes-in-equity.docx`.
- 2026-11-11: **unit 4 published** (removed from `_config.hidden`; units 5-6 stay
  hidden). Its deck has no hidden slides and the exercise sheet has no solutions.
- 2026-11-11: `04 Models.xlsx` (typos fixed) published as
  `materials/unit4-sce-cfs-templates.xlsx` under unit 4 Reference material. Row
  heights fixed (multi-line cells were clipped) and each sheet prints on one page.
  Jorge's final `04 Exercises.docx` (exercise 1 wording fixed) is on the site, and
  the exercise 1 text in `materials.json` matches it.
- 2026-11-11: Jorge split the models PDF. `02 Models.pdf` (BS + P&L, 6 pages)
  replaces `materials/unit2-fs-models.pdf`; `04 Models.pdf` (SCE + CFS, the old
  pages 7-9, InDesign original with its own typos) is
  `materials/unit4-sce-cfs-models.pdf`.
- 2026-11-13: annex republished (slide 6 "Required" split into two bullets). Jorge
  deleted the hidden FV solution slides 7-8 from the master on purpose, so the
  master now has 6 slides and none hidden.

## Eleventh session (2026-11-23): unit 5 published, unit 6 gone

- **Jorge merged unit 6 into `05.pptx`** (financial analysis, profitability, growth;
  22 slides) and deleted `06.pptx`. The site now has units 1-5 + annex: `unit6` was
  removed from `extract_pptx.py` FILES, the template `ORDER`, `overrides.json` and
  `source-pptx/`. Its overrides (Talent Hackers titles etc.) moved to `unit5` with
  the same slide numbers. `_config.hidden` is empty: everything is published.
- 2026-11-25: Jorge reordered 05 (profitability now slide 7, growth 20, example 4
  at 21-22); the `unit5` overrides were renumbered to match.
- 2026-11-26: three 05 slides stay in Jorge's deck but off the site: the two
  sources-and-uses solutions (Examples 1 and 2) and the Orbis card of Talent
  Hackers / Catenon. `publish_pptx.py` drops them by CONTENT (`EXCLUDE`: a table
  with Origin and Use columns; the text "BvD ID") and stops if a rule matches no
  slide. Published 05 now has 19 slides; overrides renumbered (diagrams at 10-12).
- 2026-12-01: **Past exams page** (`#/exams`, footer link; content in
  `data/exams.json`, injected by `build_site.py` as `__EXAMS_JSON__`). Statements
  only, with the blank answer sheets, metadata cleared; solutions stay off the
  site (Jorge works them in class): `Examenes/2024 NEMAR.docx` ->
  `materials/past-exam-2024-nemar.pdf`, `Examenes/2026 ROSA_en.docx` ->
  `materials/past-exam-2026-ro.pdf` (PDF exported by Word from a metadata-cleared copy), one file each (statement + its blank
  answer sheets; Jorge preferred them unified). 2026-12-14: added
  `Examenes/2026 TRESA_en.docx` -> `materials/past-exam-2026-tre.pdf`, cut
  BEFORE its solution (the .docx carries the solution after the answer
  sheets). Hide the page with
  `_config.hiddenPages: ["exams"]`.
- **Diagrams drawn with shapes** (05 published slides 10-12: cash cycle, AMP sub-periods,
  inventory T-accounts) would extract as loose text notes, so the published copy
  gets them as pictures: after `publish_pptx.py` run
  `python scripts/rasterise_diagrams.py "source-pptx/05.pptx"` (Windows +
  PowerPoint; which shapes per slide is configured in the script by slide title),
  then `extract_pptx.py`. Repeat this every time `05.pptx` is republished.
- Materials: `materials/unit5-maturation-period-and-wcr.docx` = `05 Exercises.docx`
  (Sofía's Tema 5 supuestos 2 and 3 in English). `05 Exercises SOLUTIONS.docx`
  stays in DOCENCIA\FSA only. Terminology: average maturation period (AMP), working
  capital requirements (WCR, never NOF), Weygandt cost terms.
- Index: masthead is just "Financial Statement Analysis" (Jorge removed "Course
  slides" and the navigation blurb). Asides now keep their line breaks (`nl2br`).
- `about.json` Contents still lists the syllabus's 7 topics (not the 5 units).

## Not done / next steps

- Confirm "Add to Home Screen" gives a standalone window with the FSA icon on a
  real phone (Android Chrome / iOS Safari).
- `gh` is installed (portable, `%LOCALAPPDATA%\Programs\GitHubCLI\bin`) but not
  `gh auth login`'d in the bash context — the push works via git + Git
  Credential Manager. Old fine-grained PAT was revoked.
- Possible later: exercises/materials for U1 and U4; more reference material per
  unit as it comes up.
- Possible later: expand into a course hub (syllabus already on the About page)
  with the exercise sheets, Excel models and annual-report cases from the parent
  `FSA/` folder.

## Design decisions carried over (keep unless Jorge asks otherwise)

- English only, no Spanish strings on the page.
- Only the English course decks. `03 Auditoria.pptx` is a different course and
  stays out.
- Speaker notes not shown to students.
- Dense PGC reference screenshots kept as images with click-to-zoom, not rebuilt
  as tables. Clean numeric tables ARE real HTML tables.
- "Ledger" aesthetic: cool paper background, deep teal accent, hairline rules.
  Newsreader / Public Sans / IBM Plex Mono. Light + dark via CSS custom
  properties.
- Hash routing (`#/unit1/7`, `#/about`) so links are shareable.
