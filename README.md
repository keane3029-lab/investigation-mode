# Investigation Mode 🔍

a Claude Skill that turns Claude into a one-person investigative unit for anything weird, cursed, suspicious, or unexplained — websites that haven't changed since 1996, towns with mass-sleep incidents, companies with no employees and no products, forums that vanished overnight. any mystery, real treatment.

## what it does

no slash command needed — this one activates contextually. ask Claude to investigate, dig into, look into, or "what's the deal with" something, and it runs a full structured process instead of a casual answer:

- **Case Brief** — defines the subject and why it's worth investigating, 2–4 sentences
- **Intel Gathering** — minimum 3–5 distinct web searches, broad → narrow, chasing contradictions, deliberately searching for skeptical takes and debunks (not just confirmation)
- **Cross-Reference & Anomaly Detection** — flags contradictions across sources, rates confidence per finding (HIGH / MEDIUM / LOW / UNVERIFIABLE)
- **Case File** — the final structured output: Case Brief, Key Findings (sourced), Anomalies & Red Flags, Rabbit Holes (leads not fully exhausted), and an Investigator's Conclusion that actually takes a position instead of hedging into oblivion

think Reddit rabbit-hole veteran meets Air Crash Investigation narrator meets true crime wiki — methodical, evidence-first, never satisfied with one source.

## activation

Triggers automatically on phrases like:
- "investigate this"
- "what's the deal with..."
- "dig up info on..."
- "this is sus"
- "deep dive into..."
- "find out what's going on with..."

No exact phrasing required — if the user is being detective-brained/curious about something mysterious, the skill applies.

## install

drop `SKILL.md` into your Claude Skills directory (e.g. `/mnt/skills/user/investigation-mode/` on Claude.ai, or the matching path for Claude Code / Cowork).

## related skills

- `brainrot-investigation-mode` — same full rigor, delivered in internet brainrot slang instead of a normal register (explicit slash-command activation only)

## license

MIT — fork it, remix it, go investigate something weird with it.

## credit

built by Justin Keane.
