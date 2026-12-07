# PedigreeGen guide

The genetics half of the toolkit — kinship matrix, gene diversity,
mate planning, programme-cycle workflow. See [[Genetics reference]]
for what the metrics and thresholds actually mean.

## Genetics engine

![Animals tab](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/wiki/images/pedgen-animals.png)

The header panel shows the PMx-style pool summary: living pool size,
founders, gene diversity retained, founder genome equivalents, mean
inbreeding/kinship, effective size. The **Animals (F & MK)** table
lists every animal's inbreeding and mean kinship with a plain-English
reading ("under-represented — priority breeder" … "over-represented
lineage").

Also computed: 50-year GD decay projection under no new breeding,
founder contribution analysis (wild-caught vs unknown-parentage),
F/MK distributions, age–sex pyramid, and genetic anomaly flags.

## Mate matrix

![Mate matrix](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/wiki/images/pedgen-matematrix.png)

PMx MateRx-style grid: living males × living females, cells coloured
by pair kinship band — **green recommended (<0.0625) → amber
acceptable (<0.125) → orange/red avoid → deep red severely inbred
(≥0.25)**. Click a cell for a plain-English pair assessment:
relatedness, breeding-age window (derived from this studbook's real
breeding records), proven-pair credit, lineage representation,
transfer needs. Small navy dots mark pairs the draft engine has
suggested for review.

Toolbar: location filter, breeding-age-only filter, "Include
ineligible" (greys in locked/unsexed pairs for reference), zoom, an
Okabe–Ito **colourblind palette**, PNG/CSV export. Rows below the
grid take a manual sire×dam pair, a per-animal **mate report**, the
**breeding pairs** history report and the **all-animals survey**
(which produces the "no usable mate" watchlist).

## Breeding suggestions

![Breeding suggestions](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/wiki/images/pedgen-suggestions.png)

Ranked candidate pairs with kinship, prior offspring and a one-line
verdict each — recommended/acceptable plus pros and cons
(under-represented lineages, breeding-age flags, inbred parents,
required transfers). Exportable as `RecFile.txt` (PMx format) or a
Lineage-format table. **Optimize plan…** runs the whole-season
pairing optimiser.

## Recording pairings

- Pair report → **Record pairing** (one pair)
- Optimizer output → **Mark as planned pairs** (whole plan)
- Programme → Plan → **Managed list** → `paired` / `planned pair`

Recorded pairs are withheld from all suggestion engines and appear in
the breeding-pairs report with conflict flags.

## Visualisation

![3D pedigree map](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/wiki/images/pedgen-3dmap.png)

**3D map** — the pedigree as generation rings: founders on top, each
generation dropping a level; lineages fan out like a web. Click a node
to highlight the animal, its ancestors and descendants; filter by
location/sex/living. Plus family trees, census demographics, what-if
scenarios and gene-drop simulation.

## Programme

The coordinator workflow — managed list, annual cycle, collections
review, meeting packs. See [[Programme management]].
