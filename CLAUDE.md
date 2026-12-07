# CLAUDE.md

Standalone D&D 3.5 Cleric spellbook for Caelian Vàel (Aasimar cleric; default domains Earth + Balance, changeable in settings). Plain HTML/CSS/JS, no build step, no dependencies. See `README.md` for features and `STATE.md` for where things stand now (current character, recent PRs, open questions).

## Layout

- `index.html`: page shell. Loads `css/styles.css`, `js/spells.js`, `js/app.js`.
- `js/spells.js`: `DATA` object with the Cleric list and one `DATA.<domain>` list (levels 1–9) for every allowed domain.
- `js/app.js`: all app logic (slots, preparation, innate spells, domain powers, rendering). State is saved to `localStorage` under `caelianSpellbook`. Character settings (Cleric level, Wisdom, Charisma) live in `state.character`, with inputs on desktop (`charLevel`, `wis`, `cha`) and mobile (`mobileCharLevel`, `mobileWis`, `mobileCha`). The chosen domains live in `state.domains` (2 or 3 ids, default `["earth","balance"]`), picked in the Domains settings (`domainSettings`, `mobileDomainSettings`).

## Git workflow

- Never commit directly to `main`.
- Start a new branch from the latest `main` for each update the user asks for. Give it a clear name from the start that says what the change is, so it never needs renaming (cloud sessions can't rename branches). Use `claude/` plus a few words in kebab-case, e.g. `claude/prepared-show-more`, `claude/nature-domain-spells`. Avoid vague names like `claude/fix` or `claude/update-2`, and don't reuse an old branch for unrelated work.
- Open a pull request into `main` for every update. While the update is still in progress, add new commits to the same branch and PR and keep its title/description covering everything in it.
- Once the PR is merged, its branch is deleted. GitHub does this when the repo setting "Automatically delete head branches" is on. Otherwise delete it (`git push origin --delete <branch>`). If that's refused (cloud sessions may not be allowed to delete branches), tell the user which branch is left. Delete the local branch too. The next update gets a new branch.
- Keep a branch only when the user says so: an update they don't want merged, one kept for a later decision, or one exploring a different direction. It keeps its original name. Say in its PR which of these it is and why it's kept.
- Write commit messages that state exactly what changed (e.g. which values were corrected).

## Starting a new session

Tell the user when it's time to start a new session, and give them a prompt to paste into it. Do this when:

- the user moves on to a topic unrelated to the current work (e.g. from UI layout to a new domain's spells);
- the conversation is long: it has already been compacted/summarized once, or it covers several merged PRs;
- you notice you are re-reading files or losing track of earlier decisions.
- the user reports `/context` usage above **65%** (Claude can't see the context size itself; the user checks it with `/context` and shares the number). Suggest it right away, even mid-topic, as soon as the current change is committed and pushed. If the conversation is clearly long and the user hasn't checked in a while, ask them to run `/context`.

Suggest it at a natural break (after a merge, or before starting the new topic), not in the middle of an unfinished change. First make sure the work is safe: committed, pushed, and the PR merged or its state stated.

Before writing the handoff prompt, ask the user what they want to work on next (if they haven't said), so the prompt is complete. It must be ready to paste and send as is: no placeholders like `[what you want to work on]`.

The handoff prompt goes in a code block so it's easy to copy. Keep it short, because `STATE.md` carries the details:

- one line on the project, telling the new session to read `CLAUDE.md`, `README.md` and `STATE.md` first;
- the next topic, with any decisions the user made about it that aren't in `STATE.md` yet;
- the branch to use, with a descriptive name for that topic (e.g. "Use branch `claude/nature-domain-spells` for this work."). Cloud sessions otherwise get an auto-named branch and may only push there; naming it in the prompt is the user's permission to use the descriptive one.

## Keeping STATE.md current

`STATE.md` is the project's memory between sessions. In every PR, update it as part of the change:

- "Character now": level, ability scores, domains, if they changed;
- "Recent work": add the PR with a short description and keep only the last few there;
- "History": add one line for the PR (number, merge date, what changed). Never remove or merge History lines, so it always shows everything that was done. Add the merge date on the next branch if it wasn't known yet;
- "Decisions to remember": choices the user made that aren't rules in `CLAUDE.md` (rules go in `CLAUDE.md`, not here);
- "Open / undecided" and "Branches kept for later".

Don't repeat `CLAUDE.md` or `README.md` there. Update the "Last updated" line. If a PR is closed without merging, mark it "closed, not merged" in History on the next branch.

## Checks before every commit

- Run `node --check js/app.js` and `node --check js/spells.js`.
- Whenever `css/styles.css`, `js/spells.js` or `js/app.js` changes, bump the `?v=` cache-busting string on all three in `index.html` (format `YYYYMMDD-N`, e.g. `20260926-2`).

## UI conventions

- Icons are always inline SVG, never text glyphs or emoji (no `×`, `★`, `☆`, `−`, `+`, `→`, `↗` used as icons). Text glyphs center differently on each device's font.
- Use the `icon(name, size)` helper and `ICON_PATHS` at the top of `js/app.js` (16×16 viewBox, `currentColor`), and add new icons there. Use `inlineIcon(name)` inside running text.
- Icon-only buttons need an `aria-label`. The SVG itself is `aria-hidden`. Center icons with `display:grid; place-items:center` (or inline-flex), not `line-height`.

## Character domains

Caelian's **current domains: Earth + Balance** (Earth replaced Magic). A cleric has two domains. They can only be swapped for domains on these allowed lists (the user's Italian names in brackets):

- **Deity-concept domains**: Law (legge), Good (bene), Protection (protezione), Inquisition (inquisizione). These are for Caelian's own deity concept. The campaign uses divine shards and lets characters ascend to godhood.
- **Worshipped deity's domains**: Nature (natura), Magic (magia), Balance (equilibrio), Earth (terra). These come from the deity Caelian worships as a cleric. The user says Nature and Earth are the Faerûn (Forgotten Realms) versions.

Ask the user which version or book to use if a domain appears in more than one, e.g. Earth is also in the PHB.

Decided versions (ask the user before changing these):

- **Nature**: use Realms Help's **Nature (Shaman)** domain. It's the Rokugan shaman domain from *Oriental Adventures*, not a standard Faerûn cleric domain. Realms Help's Faerûn cleric list has no Nature domain. The user chose it anyway and will ask for a swap if that changes.
  - Granted power: rebuke or command normal animals or plant creatures as an evil cleric rebukes or commands undead. 3 + Cha modifier uses per day.
  - Spells: 1 Trance, 2 Commune with Lesser Spirit, 3 Possess Animal, 4 Elemental Ward, 5 Commune with Greater Spirit, 6 Transport via Plants, 7 Control Weather, 8 Animal Shapes, 9 Shapechange. Levels 1–5 are *Oriental Adventures* (some also in *Complete Arcane* / *Player's Guide to Faerûn*), and were entered from book text the user pasted (Commune with Greater Spirit lists only components and target; its other entries follow Commune with Lesser Spirit). Levels 6–9 are PHB.
- **Earth**: the Faerûn Earth domain is identical to the PHB one, so use the PHB/SRD.
  - Granted power: turn or destroy air creatures as a good cleric turns undead, and rebuke or command earth creatures as an evil cleric rebukes undead. 3 + Cha modifier uses per day.
  - Spells: 1 Magic Stone, 2 Soften Earth and Stone, 3 Stone Shape, 4 Spike Stones, 5 Wall of Stone, 6 Stoneskin, 7 Earthquake, 8 Iron Body, 9 Elemental Swarm (earth only).
- Magic was swapped for Earth. The Earth and Nature granted powers scale with Charisma. Use `charismaModifier()` in `js/app.js` (Charisma is an editable setting, default 14), never a hardcoded number.

### Where domain rules come from

- Core domains (Law, Good, Protection, Magic, Earth): Player's Handbook / D&D 3.5 SRD (d20srd.org). Spell cards link to `https://www.d20srd.org/srd/spells/<name>.htm`.
- Balance: *Spell Compendium* (granted power cited as p. 271). Spells with a `ref` starting "Spell Compendium" link to the book page in `spellReference()`.
- Inquisition: *Complete Divine* / *Spell Compendium* (power and list checked on Realms Help; all nine spells are SRD spells). Nature (Shaman): *Oriental Adventures*, via Realms Help; its 1st–5th level spells were written from book pages the user pasted, and their cards link to the Realms Help spell pages. Earth: PHB (the Faerûn version is the same).
- The user's reference for the Faerûn domains is Realms Help. Nature: https://www.realmshelps.net/deities/domain/Nature_(Shaman). Earth is on the same site under `/deities/domain/`. These cloud sessions can't reach the site unless the environment's network policy allows `www.realmshelps.net`. If it's blocked, ask the user to paste the granted power and spell list.
- Check the actual book for each domain's granted power and its 1st–9th level spell list before coding it. Don't guess. Write spell descriptions in this sheet's own words, as the existing ones are.

### How domains work in the code

The user picks domains in settings; nothing about the current pair is hardcoded. Everything follows `state.domains`:

- `DOMAINS` in `js/app.js` lists every allowed domain (name and which allowed list it's on). `activeSpells()` = Cleric list + each chosen domain's `DATA.<domain>`.
- Tabs, header badges and the "Granted powers from your … domains" notes are built by `renderDomainChrome()`.
- Granted powers are `BUILTIN_POWERS["<domain>-power"]`. Keep that key format: the power card takes its domain color from it. Powers that scale with Charisma use a `usesPerDay` getter with `charismaModifier()`.
- Spell stats: `STAT_OVERRIDES["<domain>|<level>|<Spell>"]`, falling back to any entry for the same spell name. Stats for the non-Magic/Balance domains were copied from the d20srd.org stat blocks.
- `css/styles.css`: each allowed domain has a color token (`--dom-<domain>`) and a `[data-dom="<domain>"]` rule.
- Saved keys use `"<domain>|level|Spell"`. Prepared spells from a domain that isn't chosen are dropped on load and when a domain is removed (the user is asked first). Favorites are kept so they come back if the domain is picked again.
- A third domain is allowed as an option. It isn't RAW for a plain cleric (it needs e.g. the Contemplative prestige class or DM approval) and the settings note says so. It still shares the single domain slot per spell level.

To add a domain that isn't on the allowed lists: add `DATA.<id>`, a `DOMAINS` entry, a `BUILTIN_POWERS` entry, a color token, and update `README.md`. Check its source first, as above.

## Rules accuracy

Game mechanics must follow D&D 3.5 rules as written (RAW). Don't add hardcoded per-character or per-level adjustments. If something looks off-table, tell the user what it does and where before removing it.

- `BASE_CLERIC_SLOTS`: 20 rows (cleric level 1–20) of base spells/day for spell levels 0–9, from PHB Table 3-6 (The Cleric). It excludes domain slots and Wisdom bonus spells.
- `bonusSpells(level)`: PHB Table 1-1. `1 + floor((wisMod - level) / 4)` when `wisMod >= level`, else 0. Cantrips (level 0) never get bonus spells.
- `slotInfo(level)`: normal slots are base + `bonusSpells` only. There's 1 domain slot per spell level 1–9 and none at level 0. A spell level needs Wisdom ≥ 10 + spell level.
- A previous non-RAW +1 first-level slot (`CAELIAN_FIRST_LEVEL_ADJUSTMENT`) was a typo and has been removed. Don't reintroduce it.
- Sanity check: Cleric 5 / WIS 23 gives 0th: 5, 1st: 3+2, 2nd: 2+2, 3rd: 1+1, plus 1 domain slot at each of 1st–3rd.
