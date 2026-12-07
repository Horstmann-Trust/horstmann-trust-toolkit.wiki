# StudbookQC guide

Load a ZIMS/PMx export, run the full QC rule set, fix what's fixable,
export a clean file. Everything is read-only against the source —
cleaned output goes to a new file or a `.sqcproj` project.

## Loading

Accepts `.zims` (ZIMS for Studbooks export), `.ped` (PM2000/PopLink,
SPARKS exchange), CSV, and zipped bundles — format auto-detected.
Auxiliary moves/census exports merge into the loaded book; unmatched
IDs are reported, never silently dropped. See [[File formats]] for
the field reference, sex codes and pseudo-ID conventions.

## Get started

The landing tab: what the tool does, the demo book, and the
walkthroughs. The fastest safe tour is `sample_exports/demo.zims` —
67 synthetic animals across four institutions, deliberately seeded
with real-world data problems.

## Validate

![Validate tab](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/wiki/images/studbookqc-validate.png)

Two panels:

- **Data quality summary** — PMx-style metrics: pedigree completeness
  at 1/2/3 generations, missing birth dates, pseudo-founders,
  WILD-coded parents, estimated dates, distinct locations, date range.
  Blue figures are clickable and jump to the affected records.
- **Issues table** — every finding graded **Error / Warning / Info**
  with severity, rule id, animal and a plain-English message. Click a
  row to locate the record in the grid below. Filters cover severity
  plus tunables like minimum parent age and maximum living age.

The 26-check rule set covers pedigree integrity (missing parents,
impossible dates, sex conflicts, cycles, MULT handling), completeness
(missing dates/IDs/locations) and consistency (dead flags vs dates,
moves chronology, duplicate and near-duplicate IDs, sterile breeders,
location spelling variants).

## Clean

One-click fixes for date formats, dead/alive flags, pseudo-IDs and
more — each fix lists exactly which records it changed before and
after, so nothing happens silently. Records are also fully editable:
double-click any cell. Sex fields accept numbers, words or phrases;
exports always write the canonical numeric codes.

## Zoo queries

Findings grouped by holding institution with a ready-to-send draft
email per institution listing only their records (optionally with
GANs) — built for the "please confirm/fix your data" round that
precedes every breeding-plan cycle.

## Diff exports

Compare against a second export — Added / Removed / Changed records
across all checked fields. The standard "what did Species360 change
since last year's export" check.

## Convert

Format conversion between `.zims`, `.ped` and CSV — handy when a
collaborator needs the SPARKS/PM2000 layout or a spreadsheet-friendly
dump.

## Export

Cleaned data writes back to `.zims` or `.ped`; the project bundle is
`.sqcproj`. Reports export to HTML/.doc/.txt/PDF plus AI briefing
packs — see [[AI reports]].
