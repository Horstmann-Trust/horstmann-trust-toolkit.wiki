# StudbookQC guide

## Loading

Accepts `.zims` (ZIMS for Studbooks export), `.ped` (PM2000/PopLink,
SPARKS exchange), CSV, and zipped exports — format auto-detected.
Auxiliary moves/census exports merge into the loaded book; unmatched
IDs are reported, never silently dropped.

## Records & cleaning

- Full editable record grid — double-click any cell, with a change log
- Sex codes shown as plain descriptions (`1` → "Male (Fertile)" etc.);
  editing accepts numbers, words or phrases; exports always write the
  canonical numeric codes
- One-click fixes for date formats, dead/alive flags, pseudo-IDs and
  more — each fix lists exactly which records it changed
- Export cleaned data back to `.zims` or `.ped`

## Validation

The rule set checks pedigree integrity (missing parents, impossible
dates, sex conflicts, cycles), completeness and consistency — graded
Error / Warning / Info with the affected animal, field and
explanation for every finding.

## Diff exports

Compare against a second export — Added / Removed / Changed records
across all checked fields.

## Zoo queries

Findings grouped by holding institution with a ready-to-send email per
institution listing only their records (optionally with GANs).
