# Genetics reference

The numbers PedigreeGen computes and the thresholds behind every
verdict. All metrics follow the PMx conventions — kinship-based,
pedigree-only, no molecular data.

## Core metrics

| Metric | Meaning |
|---|---|
| **Kinship (K)** | Probability that two alleles at a locus, one drawn from each animal, are identical by descent. For a *pair*, pair kinship = expected **offspring inbreeding**. |
| **F (inbreeding)** | An individual's kinship between its own parents. 0 = unrelated parents, 0.25 = full-sib or parent–offspring mating. |
| **MK (mean kinship)** | An animal's average kinship with the living pool — how much pedigree it shares with everyone else. Below the mean → under-represented lineage → priority breeder. |
| **Gene diversity (GD)** | Heterozygosity retained vs the founders: `1 − mean pool kinship`, expressed as %. |
| **Founder genome equivalents** | `1/(2·meanMK)` — how many founder genomes the current pool effectively represents. |
| **Ne (effective size)** | Sex-ratio adjusted effective population size of the living pool. |
| **Founder representation balance** | `1/Σc²` over founder contributions — how evenly founder genomes are represented. |

## Kinship bands (pair verdicts)

The mate matrix and every pair assessment use these bands — pair
kinship = the inbreeding their offspring would carry:

| Band | Kinship | Verdict | Rough relationship |
|---|---|---|---|
| 🟩 Green | < 0.0625 | **Recommended** | less related than first cousins |
| 🟨 Amber | < 0.125 | **Acceptable** — moderate relatedness | ~first cousins |
| 🟧 Orange | < 0.25 | **Avoid** — inbred offspring | ~half-sibs |
| 🟥 Red | ≥ 0.25 | **Severely inbred offspring** | ~full-sibs / parent–offspring |

Thresholds: `K_OK = 0.0625`, `K_MARGINAL = 0.125`, deep red from
`0.25`. A colourblind-safe (Okabe–Ito) palette is one click away on the
mate matrix toolbar.

## What else shapes a pair's verdict

Kinship is necessary but not sufficient — the pair report weighs:

- **Breeding-age window** — derived from *this studbook's* real
  breeding records, not a hardcoded species constant. An animal "below
  range (2y < 6y)" or "above range (37y > 27y)" is outside the ages at
  which this population actually bred.
- **Lineage representation** — MK vs the pool mean; under-represented
  animals are favoured, over-represented ones penalised.
- **Proven-pair credit** — pairs that already produced offspring get a
  small bonus.
- **Managed-list locks** — `paired`/`planned pair`/`do not breed`
  animals are withheld from all suggestion engines (see
  [[Programme management]]).
- **Transfer needs** — pairings across institutions are flagged with
  the required move, e.g. `move 3012: HILLCREST → WESTMOOR`.
- **Inbred parents** — flagged so a recommended pairing doesn't
  quietly produce a pedigree bottleneck.

## Projections & scenarios

- **50-year GD decay** — gene diversity under a no-new-breeding
  assumption; the urgency curve for the programme.
- **What-if** — add/remove hypothetical pairs or animals and recompute
  GD and mean MK without touching the data.
- **Gene-drop simulation** — stochastic founder-allele survival over
  generations.

## Analysis caveats

- **Unknown parents** default to *unrelated founders* — conservative
  (can overstate GD); the toolbar lets you switch treatment and
  recompute.
- **MULT/GROUP pseudo-records** are excluded from the pool — they're
  parentage constructs, not individuals (see [[File formats]]).
- **Lost-to-follow-up** animals are excluded from "living" and the
  analysis pool.
- If the pedigree fails identity/acyclicity checks the pool metrics
  still display, but recommendations, scenarios and gene-drop results
  are **withheld** until the data is fixed — that's what the
  "Analysis blocked" warning means.
