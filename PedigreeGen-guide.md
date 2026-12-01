# PedigreeGen guide

## Genetics engine

- Full kinship matrix → gene diversity, founder genome equivalents,
  mean kinship, mean inbreeding, effective population size,
  generation time
- 50-year GD decay projection under no new breeding
- Founder contribution analysis (wild-caught vs unknown-parentage)
- F / MK distributions, age–sex pyramid, genetic anomaly flags

## Mate matrix

PMx MateRx-style grid: living males × females, cells coloured by
kinship band (green recommended → red severely inbred). Click a cell
for a plain-English pair assessment: relatedness, breeding-age window
(derived from this studbook's real breeding records), proven-pair
credit, lineage representation, transfer needs. Small navy dots mark
pairs the draft engine has suggested for review.

## Recording pairings

- Pair report → **Record pairing** (one pair)
- Optimizer output → **Mark as planned pairs** (whole plan)
- Programme → Plan → **Managed list** → `paired` / `planned pair`

Recorded pairs are withheld from all suggestion engines and appear in
the breeding-pairs report with conflict flags.

## Recommendations

Ranked candidate pairs exportable as `RecFile.txt` (PMx format) or a
Lineage-format table.

## Visualisation

3D pedigree map (generation rings, filters, ancestor/descendant
highlight), family trees, census demographics, what-if scenarios and
gene-drop simulation.
