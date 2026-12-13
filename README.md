# Marketing-Led Revenue Initiatives Dashboard

A one-page static dashboard of the action plans each Akij Resource SBU and central
marketing team logs in the Google Sheet
"Activities for Achieving the Revenue Target (Responses)", tab **Initiatives**.

No build step: the whole site is `index.html`.

## Deploy on Vercel
1. Put `index.html` (and this README) in a new GitHub repository, at the root.
2. In Vercel: **Add New… → Project**, import the repository.
3. Framework preset: **Other**. Leave the build command and output directory empty.
4. Deploy. Every push to the repository redeploys it.

## How the data stays current
- On every page load (and when you press **Refresh from sheet**) the page downloads
  the Initiatives tab as CSV straight from Google Sheets and redraws everything.
  The badge at the top says **Live from sheet** when that worked.
- This needs the sheet to stay shared as **Anyone with the link can view**.
- If the download fails (sheet made private, offline, or opened as a local file),
  the page shows the built-in snapshot (13 Dec 2026) and the badge says **Snapshot**.
  Hover the badge to see why the live load failed.
- New rows, new months and changed targets are picked up automatically, as long as
  the tab keeps a header row with a "Function:" cell, the target column to its
  right and the activities column after that.

## Settings (top of the script in index.html)
- `SHEET_ID`, `SHEET_GID`, `SHEET_TAB`: which sheet and tab to read.
- `AUTO_REFRESH_ON_LOAD`: set to `false` to show only the snapshot until Refresh is pressed.
- `THEMES`: keyword rules that tag each initiative with a theme. Edit them to change
  how initiatives are grouped.

## How the numbers are worked out
- Units whose name starts with "Brand" count as SBU brands; the rest are central teams.
- The SBU brand target is the sum of the brand rows. Central team targets overlap with
  brand targets, so they are not added.
- Each unit's free-text plan is split into initiatives by its numbering or bullets
  (or by paragraph / sentence when it has none).
- "Open items" are initiatives or plan notes containing phrases such as
  "not decided", "not fixed", "to be confirmed", "planning stage" or "initial phase".
