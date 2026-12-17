# Detailed Portfolio for TRMNL

Up to 6 holdings with price, today's change, your cost, total gain/loss and the 52‑week range.
You type tickers and costs into a Google Sheet and `GOOGLEFINANCE` fills in quotes (delayed up to
~20 minutes). TRMNL polls the sheet's CSV export, and `src/full.liquid` does the rest: formatting,
total gain/loss and the 52‑week bar. No script, no API key, nothing on AWS.

```
Your Google Sheet "Portfolio" tab ──CSV export──▶ TRMNL plugin (src/*.liquid, polls hourly)
```

## 1. The sheet

1. Download [`sheet/portfolio.csv`](sheet/portfolio.csv). In a new Google Sheet, **File → Import →
   Upload** it and choose **Replace current sheet**. You get the
   headers, the formulas and six example holdings.
   (Or build it by hand: paste `sheet/header.tsv` into **A1** and `sheet/row2.tsv` into **C2**, then
   copy C2:G2 down to row 7.)
2. Replace the examples: type a ticker in column A and your cost per share in column B for each holding (rows 2–7). Order =
   panel position: rows 2–4 are the top row, 5–7 the bottom. Leave the other columns alone. A ticker
   Google doesn't know leaves its row blank and shows "No data for this ticker".
3. **File → Settings → Calculation → Recalculation: "On change and every hour"**, so quotes refresh
   while nobody has the sheet open.
4. **Share → General access → Anyone with the link → Viewer.** TRMNL can't log in, so the sheet must
   be readable by link. Anyone who has the link can see your holdings; it's long and unguessable,
   but don't post it.

The template reads the columns by position (A ticker, B cost, C name, D price, E change %,
F 52‑week low, G 52‑week high), so don't insert or reorder them. The date and time in the slide's
header are when TRMNL rendered it, in your TRMNL time zone.

## 2. The TRMNL plugin

Install **Detailed Portfolio** in TRMNL and fill in its two settings:

- **Sheet ID**: the long ID in your sheet's URL, between `/d/` and `/edit`.
- **Tab ID**: the number after `gid=` in the URL when the Portfolio tab is open (`0` for the first tab).

The plugin polls
`https://docs.google.com/spreadsheets/d/<Sheet ID>/export?format=csv&gid=<Tab ID>` every hour.
Opening that URL in a private browser window should download the CSV; if it asks you to log in,
the sheet isn't shared by link. TRMNL passes the CSV to the template as `data`, a list of rows
(row 0 = headers).

### Running your own copy

To change the markup, create a private plugin from this folder with
[trmnlp](https://github.com/usetrmnl/trmnlp): `trmnlp login`, then `trmnlp push`. `id:` in
`src/settings.yml` is the plugin that `push` updates: remove it to create a new plugin of your own.

## Preview locally

With Docker running, from this folder:

```sh
docker run --rm -p 4567:4567 -v "$PWD:/plugin" trmnl/trmnlp serve   # http://localhost:4567
docker run --rm -v "$PWD:/plugin" trmnl/trmnlp build --png          # _build/full.png
docker run --rm -v "$PWD:/plugin" trmnl/trmnlp lint
```

The preview uses the sample rows under `variables:` in `.trmnlp.yml`, not the live sheet.
`custom_fields:` there reads the Sheet ID from the `SHEET_ID` environment variable (pass `-e SHEET_ID`).

Known cosmetic issue: on the 1‑bit render, a few centred labels can look bold. They land on
half pixels, and the black‑and‑white conversion thickens them.
