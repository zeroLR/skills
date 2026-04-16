# Genre skill template

Internal reference for authoring a new `game-<genre>` skill. Copy this outline into `game-<genre>/SKILL.md` and fill it in.

A genre skill exists to capture the **knowledge, flow, and specs** specific to one game type. It does **not** re-implement code that already lives in the generic skills (`game-scaffold`, `game-loop`, `game-systems`, `game-perf`) — it links to them.

## Required frontmatter

```yaml
---
name: game-<genre>
description: |
  Use this skill when the chosen game type is <genre>. Covers the design pillars,
  required systems, recommended tech stack, loop pattern, common pitfalls, and
  spec template specific to <genre>.

  TRIGGER when: docs/concept.md names "<genre>" as the chosen genre, or the user
  says "<genre>", "<archetype-1>", "<archetype-2>", or "<archetype-3>".

  DO NOT TRIGGER when: docs/concept.md does not yet exist — use game-concept first;
  the question is purely technical with no genre context — use the relevant generic
  skill (game-scaffold / game-loop / game-systems / game-perf).
---
```

## Required sections (in order)

1. **One-paragraph definition** — what makes a game *this* genre and not an adjacent one. State the boundary explicitly (e.g., "deckbuilder ≠ TCG: single-player, run-based, no opponent-built deck").

2. **Genre pillars** — 3–6 bullet design pillars that, if removed, make the game stop being this genre.

3. **Required systems checklist** — the systems any game in this genre needs. Each item links into the relevant generic skill, e.g.:
   > - Seeded RNG → see **game-scaffold** § "Phase 3 — Seeded RNG first"
   > - FOV → see **game-systems** § "FOV (field of view)"

   Do not embed code; link only. If a required system is genre-specific and has no generic implementation, define it inline here.

4. **Recommended stack** — concrete library picks (Vite + TS + …). Cite why this stack beats the alternatives for *this* genre. Genre defaults override `game-scaffold`'s neutral matrix.

5. **Loop shape** — name the pattern from `game-loop` (Pattern A/B/C/D/E) and explain why it fits. If the genre needs a hybrid, describe the variant.

6. **Genre-specific pitfalls** — failure modes unique to this genre (or amplified by it). Concrete and diagnostic, not platitudes.

7. **Spec template** — the sections a mini-GDD for this genre should contain (e.g., for a roguelike: depth count, monster table per depth, item rarities, win condition). This becomes the addendum the user writes into `docs/concept.md` after picking the genre.

8. **Reference exemplars** — 3–5 published games with one line each on what they nailed. Used by the user (and Claude) to ground decisions in working precedent.

9. **Hand-off** — name the next skills in order. Typically: `game-scaffold` → `game-loop` → `game-systems` → `game-perf` (only when measured). Note any genre-specific sequencing.

## Authoring rules

- **No code duplication.** If you find yourself pasting an FOV implementation, stop — link to `game-systems` instead. The generic skills are the single source of truth for shared patterns.
- **Triggers must not collide** with other genre skills. Genre nouns and 3–5 archetype titles only. No technical nouns ("ECS", "FOV"), those belong to the generic skills.
- **Stay opinionated.** A genre skill that says "it depends" is useless. Pick a stack, pick a loop pattern, name it.
- **Length cap.** Aim for under 250 lines. The skill must be scannable; if a topic needs more, write a separate doc and link.
