> **Status:** Not started · **Tracking:** milestone S10, issues [#160–#164](https://github.com/Skill-issue-coding/OrdioArena/milestone/26) · **Updated:** 2026-12-21
>
> Stage spec. Architecture rationale: [0003-rewrite-architecture.md](0003-rewrite-architecture.md) §4.

---

# S10 · Ordstegen

**Goal:** third mode. Parallel, quick, playable solo.

**Exit:** all three modes playable. Ordstegen works with one player and with twelve. No engine
change needed; if one was, it is recorded against S6, not quietly patched.

## Why this mode replaced Kontext Strid and Synonym Duell

Both old S10 modes only ever existed as settings. Decided 2026-12-21 to drop them:

- **Kontext Strid** was the only mode needing continuous input and server-driven ticks (`OnTick`),
  and the only one with a 2-player minimum. Dropping it removes the S6 open question and the
  lobby-limit conflict.
- **Synonym Duell** was another "type a word, the model scores it" mode next to Anti-Match, with
  an unresolved rule surface (ties, multiple non-submissions, last two players).

The existing modes cover divergent play (Anti-Match) and social deduction (Impostor). What was
missing: something parallel, short, and fun alone. Ordstegen is a word ladder: change letters
step by step from a start word to a goal word, everyone on the same puzzle at once.

```text
räkna → sakna → spana → stava        (Lätt: up to 2 letters per step)
katt  → kant  → känt  → känd → kund → hund   (Svår: 1 letter per step)
```

Word ladders are an old public-domain puzzle form, not a recreation of any specific game.

## Rules

| Setting       | Values                                                                                | Default |
| ------------- | ------------------------------------------------------------------------------------- | ------- |
| Svårighet     | Lätt (≤ 2 letters changed, same length) / Svår (1 letter changed, or 1 added/removed) | Lätt    |
| Rundor        | 1–5                                                                                   | 3       |
| Tid per runda | 30–120 s                                                                              | 60 s    |

A step is valid when the word:

1. is in the ladder word list,
2. differs from the previous word and is not already in this player's ladder,
3. satisfies the difficulty rule, compared as `[]rune` so å/ä/ö count as one letter.

Undo removes the last step. Round ends at the deadline, or early when every active player has
reached the goal.

**Scoring:** finishing gives base points, plus a bonus for matching the optimal length and a time
bonus. Unfinished ladders score by letters still differing from the goal. Exact constants are
tuned during implementation and recorded here.

**Visibility:** others see your step count and whether you finished, never your words, until the
reveal. Reveal shows every ladder side by side with the optimal path.

## The word list is the hard part

Checking a step is trivial. Having a list where every accepted word is a real Swedish word is not.
Prototype findings (2026-12-21, `vocab.json` × `korp-base-mix.csv`):

- **Wikipedia vocabulary alone is too dirty.** 6,641 five-letter lowercase words, but shortest
  paths ran through "srat", "frat", "guet", "lend".
- **Vocab ∩ Korp frequency ≥ 50** gives about 5,500 clean words of 3–7 letters (one corpus file
  only; summing all Korp files raises it).
- **One letter per step is too sparse**: räkna → stava and sten → guld are unreachable; kall → varm
  takes 12 steps. **Up to two letters** gives 2–4 step paths. Hence Lätt as default.
- Some pairs (mjölk → smör) are unreachable under every rule, so puzzles are generated, never
  hand-picked without a solvability check.
- Paths can pass through words nobody wants on screen ("satan"), so the list carries a blocklist.

### New wordfile: `ladder_words.json`

Ladder validity needs frequency, which the six existing wordfiles do not carry. Preprocessing
writes a seventh file:

```json
[{ "w": "räkna", "f": 1234 }, …]
```

This is a **deliberate extension of the wordfiles contract**, recorded in 0003 §Scope. Existing
files are untouched; only Ordstegen reads the new one.

## Server shape

```text
boot:     ladder_words.json → word set + wildcard buckets (r*kna, r**na) → neighbour graph
          read-only, shared across lobbies like the dictionary
round:    draw start + goal from common words (f above the puzzle threshold)
          BFS shortest path; keep if 3–5 steps; store optimal path for the reveal
play:     each step = one input → validate → append to that player's ladder
reveal:   broadcast every ladder + optimal path
```

- **Many inputs per player per phase.** Designed into the S6 phase chain, not added here.
- **Per-seat step rate limit.** Over-limit steps are rejected, never disconnected.
- **`MinPlayers: 1`, `MaxPlayers: 12`** in the registry entry.
- **`Snapshot`:** puzzle, deadlines, own ladder, everyone's public progress.

## Solo

A one-seat lobby that starts immediately. "Spela själv" on the home view creates a lobby, selects
Ordstegen and starts. No new routing, token or lobby path. Personal best per settings combination
in `localStorage`.

## Decisions taken in this stage

| Decision                                           | Rationale                                             |
| -------------------------------------------------- | ----------------------------------------------------- |
| Ordstegen replaces Kontext Strid and Synonym Duell | Parallel, quick, solo; needs no engine change         |
| Lätt (≤ 2 letters) as default                      | One letter per step leaves too many pairs unreachable |
| Word list = vocab ∩ Korp, plus blocklist           | Wikipedia vocab alone accepts non-words               |
| Seventh wordfile, contract extended deliberately   | Frequency is not in the existing files                |
| Puzzles generated with a BFS check                 | Hand-picked pairs can be unsolvable                   |
| Others see progress, not words                     | Keeps the race visible without spoiling paths         |
| Solo = one-seat lobby                              | Zero new infrastructure                               |

## Issues

| Issue                                                               | Title                                                     |
| ------------------------------------------------------------------- | --------------------------------------------------------- |
| [#160](https://github.com/Skill-issue-coding/OrdioArena/issues/160) | Ladder word list from Korp in preprocessing               |
| [#161](https://github.com/Skill-issue-coding/OrdioArena/issues/161) | Ordstegen: word graph, puzzle generation, step validation |
| [#162](https://github.com/Skill-issue-coding/OrdioArena/issues/162) | Ordstegen: round loop, scoring and Snapshot               |
| [#163](https://github.com/Skill-issue-coding/OrdioArena/issues/163) | Ordstegen client views                                    |
| [#164](https://github.com/Skill-issue-coding/OrdioArena/issues/164) | Solo play: Spela själv                                    |

## Open questions

- **Scoring constants.** Base, optimal bonus, time bonus weights. Tune on real play.
- **Same puzzle for everyone in solo too?** A shared daily puzzle would give solo players something
  to compare. Out of scope for the first cut.
- **Semantic hint.** "This word moves you closer in meaning" would use the vectors. Later, if wanted.
