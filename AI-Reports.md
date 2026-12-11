# AI reports

Both apps have an **AI report** tab, and every report window (pair
report, mate prospects, breeding pairs, all-animals survey) carries
briefing buttons. The idea: the app does all the maths and packaging;
you bring the AI of your choice for the prose and the judgement call.

## How it works

1. **Copy briefing** — a structured markdown pack is placed on the
   clipboard: INSTRUCTIONS (what the AI is being asked to produce) +
   COMPUTED FACTS (kinship, inbreeding, checks, pair scores — already
   calculated, no guesswork needed) + METHODOLOGY + the questions to
   answer.
2. Paste it into your AI tool — ChatGPT, Claude, Gemini, or a local
   Ollama model (see below).
3. Paste the reply back into the app → it **restores the real names**
   using the saved anonymization map and parses the reply's actions
   into a structured table, matched against the app's own
   deterministic check results.

## What gets anonymized

Before anything leaves your machine, the **anonymizer** replaces
identifiers with placeholders:

| Masked | Becomes |
|---|---|
| Institution / location names | `[INSTITUTION_001]`, `[INSTITUTION_002]`, … |
| House / enclosure names | placeholders |
| GANs (global accession numbers) | placeholders |
| Local / house IDs | placeholders |
| Studbook IDs — animal IDs and parent references | `[SBID_001]`, `[SBID_002]`, … |

**Not masked:** parentage *codes* (WILD, UNK, MULT, GROUP and
asexual codes) — they're conventions, not identities — and IDs
shorter than 3 characters (too likely to corrupt ordinary numbers in
the text).

Each placeholder is one consistent animal, so the AI can still reason
about every record — it just never learns the real number. Because
sire/dam references are masked with the same map, pedigree structure
stays intact in the AI's view. The placeholder map is persisted (in
QSettings, `HorstmannTrust/ai-shared`), so a report you generated
days ago can still be restored correctly.

## "Real names" variants

"Copy AI briefing (real names)" skips the masking entirely — the
reply needs no restore step, but real identifiers leave your machine
and go to whatever AI service you paste into. Choose per your
data-sharing agreement with the holding institutions. When in doubt,
use the anonymized variant — the analysis quality is identical; only
the names differ.

## Local models (Ollama)

If you run a local model via [Ollama](https://ollama.com), the app can
generate the reply itself — **localhost only, nothing leaves the
machine**. This is the most private option: no anonymization needed,
no external service, no data-sharing question at all. Quality depends
on the model you run; the deterministic facts in the briefing keep
even small models honest.

## Which briefings exist

- `qc_briefing` — StudbookQC: data-quality findings + context
- `gen_briefing` — PedigreeGen: whole-population genetics summary
- `collection_briefing` — per-institution holdings/returns
- `pair_briefing` — single proposed pairing
- `mate_briefing` — mate-prospects for one animal
