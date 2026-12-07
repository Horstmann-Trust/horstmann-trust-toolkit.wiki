# Troubleshooting

## "Windows protected your PC" / SmartScreen

The installer isn't code-signed, so SmartScreen flags it. Click
**More info → Run anyway**. Nothing is UPX-packed, which keeps most
antivirus heuristics quiet, but an occasional false positive is
possible — check the file's SHA against the release page if in doubt.

## macOS refuses to open the app

Unsigned builds trip Gatekeeper. Fixes, easiest first:

1. Use the **`Install.command`** inside the `.dmg` — it installs to
   `~/Applications` and clears the quarantine flag.
2. Or: try to open → **System Settings → Privacy & Security →
   "Open Anyway"** → open again.
3. Or in Terminal:
   `xattr -dr com.apple.quarantine "/path/to/StudbookQC.app"`

Note: on macOS 15+ the old right-click → Open shortcut no longer
bypasses Gatekeeper — the Settings path (or `xattr`) is required.

## "Load a studbook first, then merge…"

You opened an **auxiliary** file (moves CSV or census) before a
studbook. Aux files attach to loaded animals — open the `.zims`/`.ped`
first, then merge the aux export. See [[File formats]].

## A .zip won't load — "No studbook found"

The zip must contain at least one studbook export (`.zims` or `.ped`).
A zip of only moves/census files isn't openable on its own.

## "Analysis blocked — invalid pedigree"

The pedigree failed identity or acyclicity checks — an animal that is
its own ancestor, or a duplicate/self-referential ID. Pool metrics
still show, but recommendations, scenarios and gene-drop results are
withheld. Fix the flagged records in **StudbookQC → Validate** (the
`cycle`/`duplicate` findings point straight at the records), reload,
and the engines unlock.

## MULT/GROUP rows "excluded"

Not an error — those rows are parentage constructs, not individuals.
They're removed from the living pool and the genetics but remain in
the records. One info-line per load is normal.

## The mate matrix is empty or tiny

Only **living, sexed** animals appear (males × females). Dead, LTF,
unsexed (code 4/5) and managed-list-locked animals are excluded.
"Include ineligible" greys in the excluded pairs for reference.

## Where settings and projects live

- **App settings** (window state, contacts, AI anonymizer map):
  Windows registry under `HKEY_CURRENT_USER\Software\HorstmannTrust`;
  macOS `~/Library/Preferences/org.horstmanntrust.*.plist`. Safe to
  delete to reset an app.
- **Projects** — `.sqcproj` files wherever you saved them; they bundle
  the studbook + aux files + contacts + programme state, so they're
  portable between machines.
- **Reports/exports** — wherever you chose in the save dialog; nothing
  is written to hidden folders.

## The launcher says an app "isn't next to it"

HTToolkit expects the sibling apps beside it: `StudbookQC.exe` /
`PedigreeGen.exe` in the same folder on Windows, or the `.app`
bundles in the same folder on macOS. If you moved one app out of the
installed set, move it back (or launch the apps directly — the
launcher is optional).

## Getting help

- **F1** in either app → help centre + walkthroughs + guided tours.
- [Issues](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/issues)
  for bugs — include the file format, the tab you were on, and any
  error text. Never attach real studbook exports; the demo book or a
  hand-trimmed `.zims` is enough to reproduce most things.
