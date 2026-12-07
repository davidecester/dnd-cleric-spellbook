# STATE.md

Where the project stands right now, so a new session can pick up without a long handoff prompt. Rules live in `CLAUDE.md`, features in `README.md`; this file only holds the current state, recent work and open questions. Update it in every PR.

_Last updated: 2026-12-07 (PR #27)_

## Character now

- Caelian Vàel, **Cleric 7**, Wisdom 23, Charisma 14 (code defaults; a browser with older saved state may still show an old level until it's changed in Settings).
- Domains: **Earth + Balance**.
- Caps at Cleric 7 / WIS 23: 0th 6; 1st 6+1 domain; 2nd 5+1; 3rd 3+1; 4th 2+1. Spell DC 16/17/18/19/20 for 0–4th.

## Recent work

The last few PRs in more detail. Every PR is listed in "History" below.

- #27: #26 merge date in History; handoff prompt must be ready to send (ask the next topic first, no placeholders) and name a descriptive branch.
- #26: this file (with the full history) and the `CLAUDE.md` rule to keep it updated.
- #25: `CLAUDE.md` rule to suggest a new session with a handoff prompt (topic change, long conversation, or `/context` above 65%).
- #24: prepare caps on every spell level header; Prepared Today reworked (Spell DCs & slots panel with caster level, DC hint and Show more slot table; list headers show prepared/max in red while slots are empty, still-to-cast/max once full; domain slot in its domain colour; uncastable spells under "Can't cast · remove").
- #23: level up to Cleric 7.

## Decisions to remember

- Book text: never use pirated copies (e.g. hosted PDFs of *Spell Compendium*). If book text is needed, the user pastes it.
- The user says "Merge" before any PR is merged.
- Prepared Today shows no "used" label: cast spells go grey and the header count goes down.
- Context-size hook script: not wanted for now. The user checks `/context` and shares the number.

## Open / undecided

- Whether to add a hook so Claude can see context usage itself (user is thinking about it).

## Branches kept for later

- None.

## History

Every PR, oldest first (merge date). Add one line per PR; never remove lines.

- #1 (2026-09-24): first upload of the spellbook.
- #2 (2026-09-25): first Claude patch.
- #3: new font and behaviour — closed, not merged.
- #4 (2026-09-25): full spell descriptions.
- #5 (2026-09-26): cleric spell slots aligned with D&D 3.5 RAW.
- #6 (2026-09-26): prepare the same spell more than once (quantity stepper); added `CLAUDE.md`.
- #7 (2026-10-13): default level Cleric 6.
- #8 (2026-10-16): inline SVG icons everywhere (fixed off-centre close button).
- #9 (2026-10-16): `CLAUDE.md` records allowed domains and the domain-swap checklist.
- #10 (2026-10-16): editable Charisma setting; last text-glyph icons replaced; Nature/Earth domain versions recorded.
- #11 (2026-10-17): domain spells, tabs, badges and power cards coloured by domain.
- #12 (2026-10-17): Domain settings: swap domains or add an optional third.
- #13 (2026-10-17): Nature (Shaman) 1st–5th level spells from *Oriental Adventures*.
- #14 (2026-10-17): Earth + Balance become the default domains (Earth replaces Magic).
- #15 (2026-10-22): domain power cards stacked; exact numbers in spell descriptions.
- #16 (2026-10-22): innate spell cards full width at every screen size.
- #17 (2026-10-22): track cast spells on Prepared Today.
- #18 (2026-10-23): cleaner Prepared Today rows (Used controls in the card, scroll lock).
- #19 (2026-10-23): Use spell button in the card; single New day reset.
- #20 (2026-10-23): Prepared Today one-line intro, separated sections, secondary info behind Show more.
- #21 (2026-11-27): `CLAUDE.md` new branch per update, delete after merge.
- #22 (2026-11-27): `CLAUDE.md` clear branch names from the start.
- #23 (2026-12-07): level up to Cleric 7.
- #24 (2026-12-07): prepare caps per level; clearer Prepared Today.
- #25 (2026-12-07): `CLAUDE.md` suggest a new session with a handoff prompt.
- #26 (2026-12-07): `STATE.md` with full history; rule to keep it updated.
- #27: #26 merge date; handoff prompt complete (no placeholders) with a descriptive branch name.
