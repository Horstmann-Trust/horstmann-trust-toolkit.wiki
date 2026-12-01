# AI reports

Both apps have an **AI report** tab and briefing buttons inside every
report window.

## How it works

1. **Copy briefing** — a structured markdown pack (instructions +
   computed facts + methodology) goes to the clipboard. Locations,
   house names, GANs and local IDs are **anonymized** first —
   `[INSTITUTION_001]` style placeholders, never studbook IDs.
2. Paste it into your AI tool (or run a local Ollama model —
   localhost only, nothing leaves the machine).
3. Paste the reply back → the app **restores the real names** using
   the saved map and parses actions into a structured table matched
   against the deterministic check results.

## "Real names" variants

"Copy AI briefing (real names)" skips masking — the reply needs no
restore step but real identifiers leave your machine. Choose per
your data-shar
