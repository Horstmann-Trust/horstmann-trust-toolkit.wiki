# Programme management

The **Programme** tab (PedigreeGen) is the coordinator workflow —
managed list, draft recommendations, collections review, meeting
packs and the annual review loop.

![Programme tab](https://github.com/Horstmann-Trust/horstmann-trust-toolkit/wiki/images/pedgen-programme.png)

Sub-tabs: **Today** (the dashboard above), **Plan**, **Collections**,
**Record**, **Year**, **Setup**.

## Managed list

Per-animal statuses that shape every suggestion engine:

| Status | Effect |
|---|---|
| `paired` | Locked with partner — removed from mate + transfer suggestions |
| `planned pair` | Intended pairing — withheld from suggestions |
| `breed` / `do not breed` | Priority or exclusion in planning |
| `hold` / `transfer` | Movement flags |

Both partners lock automatically — one record covers the pair. Every
status carries who/when/why, and the whole list is audit-logged.

## This year's loop

The Today dashboard tracks the annual cycle as a checklist — each
step has an **Open →** jump to the right screen:

1. **Set up the programme** — name, species assumptions, coordinator
   details (Setup tab wizard)
2. **Refresh this year's studbook** — load the new export, diff
   against last year's snapshot
3. **Draft and approve recommendations** — the Plan screen optimises
   a season's pairings; review, adjust, mark as planned pairs
4. **Send collections their instructions & packs** — per-institution
   instruction packs from the Collections screen
5. **Reconcile the returned data** — review packs come back from
   institutions and merge with conflict checking
6. **Record breeding outcomes** — births/deaths/attempts into the
   Record screen
7. **Export the annual review pack** — the year-end bundle for the
   programme record

Cycles hold a census date + snapshot, so year-over-year comparison is
built in. The "In plain English" panel translates the programme record
into readable flags ("the programme has no name/facts yet", "1
irreplaceable animal has no pairing or attempt recorded"), and the
readiness triage sorts open issues into **Data**, **Population &
breeding** and **Administration** columns that can be acknowledged,
snoozed, resolved or assigned.

## Reports

Pair, mate-prospects, breeding-pairs and all-animals survey reports —
each exports HTML/.doc/.txt/PDF, a rich "Copy formatted" for email,
and an AI briefing pack (see [[AI reports]]). Coordinator notes from
the programme record (`status.notes`) feed into report headers, so
the rationale travels with the recommendation.
