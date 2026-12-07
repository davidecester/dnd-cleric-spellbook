# STATE.md

Where the project stands right now, so a new session can pick up without a long handoff prompt. Rules live in `CLAUDE.md`, features in `README.md`; this file only holds the current state, recent work and open questions. Update it in every PR.

_Last updated: 2026-12-07 (PR #26)_

## Character now

- Caelian Vàel, **Cleric 7**, Wisdom 23, Charisma 14 (code defaults; a browser with older saved state may still show an old level until it's changed in Settings).
- Domains: **Earth + Balance**.
- Caps at Cleric 7 / WIS 23: 0th 6; 1st 6+1 domain; 2nd 5+1; 3rd 3+1; 4th 2+1. Spell DC 16/17/18/19/20 for 0–4th.

## Recent work (merged)

- #26: this file, plus the `CLAUDE.md` rule to keep it updated.
- #25: `CLAUDE.md` rule to suggest a new session with a handoff prompt (topic change, long conversation, or `/context` above 65%).
- #24: prepare caps on every spell level header; Prepared Today reworked (Spell DCs & slots panel with caster level, DC hint and Show more slot table; list headers show prepared/max in red while slots are empty, still-to-cast/max once full; domain slot in its domain colour; uncastable spells under "Can't cast · remove").
- #23: level up to Cleric 7.
- #16–#22: mark spells as used, innate spells full width, domain powers layout, branch naming and cleanup rules.

## Decisions to remember

- Book text: never use pirated copies (e.g. hosted PDFs of *Spell Compendium*). If book text is needed, the user pastes it.
- The user says "Merge" before any PR is merged.
- Prepared Today shows no "used" label: cast spells go grey and the header count goes down.
- Context-size hook script: not wanted for now. The user checks `/context` and shares the number.

## Open / undecided

- Whether to add a hook so Claude can see context usage itself (user is thinking about it).

## Branches kept for later

- None.
