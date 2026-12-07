# File formats

Everything the toolkit reads and writes. All reads are non-destructive —
source exports are never modified; cleaned data goes to a new file or a
`.sqcproj` project.

## Studbook exports (input)

| Format | What it is |
|---|---|
| `.zims` | **ZIMS for Studbooks** export — semicolon-delimited rows with a `*`-prefixed metadata header. The primary input. |
| `.ped` | **PM2000 / PopLink** pedigree file — record lines plus `*SIRE` / `*DAM` / `*MOVE` / `*UDF` sections. SPARKS-era exchange format. |
| `.csv` | Comma-delimited studbook with the same `StudbookID;SireID;DamID;…` column set. |
| `.zip` | A bundle containing any of the above **plus** auxiliary files — everything inside is detected and merged automatically. |

Format is auto-detected on open (extension + content sniffing), so a
mislabelled file still loads.

## Auxiliary exports (merge after the studbook)

Load these **after** a studbook — they attach to the loaded animals:

- **Moves / event windows** — ZIMS *Demographics* or *Genetics* moves
  CSVs (`demographics.csv`, `genetics.csv`). Supplies acquisition and
  transfer dates. IDs not present in the studbook are reported, never
  silently dropped.
- **Census** — PMx exchange census (`Exchcens.txt`), one row per year.
  Feeds the Demographics tab and age-structure charts.

## Record fields

The core record: `StudbookID`, `SireID`, `DamID`, `Sex`, `BirthDate`,
`DeathDate`, `Location`, `LocalID`, `Name`, plus flags (dead,
selected, contracepted, lost-to-follow-up).

### Sex codes

Editing accepts the number, the word, or the phrase — exports always
write the canonical numeric code:

| Code | Meaning |
|---|---|
| 0 | Female (Fertile) |
| 1 | Male (Fertile) |
| 2 | Male (Sterile) |
| 3 | Female (Sterile) |
| 4 | Unknown (Sterile/Abnormal) |
| 5 | Unknown (Fertile) — also `f`, `u`, `unk`, `?` map here where unknown |
| 6 | Male (Contracepted) |
| 7 | Female (Contracepted) |

### Pseudo-IDs

These are parentage *constructs*, not animals — they appear in
SireID/DamID and are excluded from the living pool and the genetics:

- `WILD`, `WLD…` — wild-caught / wild parent
- `MULT`, `MLT…` — multi-sire/multi-dam candidate group (resolved to a
  list of candidate parents where known)
- `GROUP…` — group housing construct
- `UNK` / blank / `0` — unknown parent

### Dates

Canonical format is `YYYYMMDD`. The Clean tab repairs common variants
(`YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY`, partial dates). A date that
can't be parsed is flagged `bad_date`, not guessed.

## Output files

- **Cleaned exports** — `.zims` or `.ped`, same schema as input.
- **`RecFile.txt`** — PMx-format recommendations file (ranked
  candidate pairs) for import into PMx.
- **`.sqcproj`** — project file: studbook + aux files + manifest +
  coordinator contacts + programme state, one portable bundle.
- **Reports** — HTML / `.doc` / `.txt` / `.pdf`, plus anonymized or
  real-names AI briefing packs (see [[AI reports]]).
- **Diff CSVs** — Added / Removed / Changed rows between two exports.
