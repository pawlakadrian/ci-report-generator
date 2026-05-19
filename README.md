# CI Nightly Report Generator

A simple web app for generating daily CI nightly reports. No installation required — just open `index.html` in a browser.

## Getting started

Open `index.html` in any browser (Chrome, Firefox, Safari, Edge).

## Usage

1. **Date** — defaults to today, editable manually.
2. **Versions** — defaults to `:33:` `:46:` `:50:` `:60:`. Remove any with ×, or add new ones by typing a label and clicking _Add version_ (or pressing Enter).
3. **Sections** — click a section (OSS, Headless, Experience, Commerce) to expand it, then click _+ Add issue_ next to the relevant version.
4. **Issue description** — the text field grows vertically as you type.
5. **Inline code** — select text and click `` `code` `` to wrap it in backticks. Without a selection, it inserts `` `code` `` at the cursor.
6. **Occurrence count** — if an issue appears multiple times, enter the count in the × field. It will appear in the report as `(x6)`.
7. **Nightly / Last deploy** — enter the version tag or commit SHA of the latest deploy.
8. Click **Generate Report**.

After generating you can:
- **Copy** — copy the report to clipboard, ready to paste (e.g. into Slack).
- **Download .txt** — save as a text file.

## Report format

```
:test_tube: CI Nightly Report — 2026-05-19
────────────────────
:package: OSS

:33:

* Build failed on node startup (x3)
* Missing env variable `DATABASE_URL`

:46:

* Flaky test in `auth.spec.ts`

────────────────────
:crescent_moon: Nightly:

Last deploy: v2.1.0
```

Sections and versions with no issues are omitted from the output.