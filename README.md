# skills

A personal collection of Claude Code skills.

## Web game development (2D)

Skills for building 2D web games. Two layers:

- **Concept + genre skills** decide *what* you're building.
- **Generic skills** are the utility library every genre draws from.

They auto-trigger on relevant keywords; no manual invocation needed.

### Flow

```
game-concept ──▶ game-<genre> ──▶ game-scaffold ──▶ game-loop ──▶ game-systems
                                                       ▲             │
                                                       └─ game-perf ─┘
                                                       (only after profiling)
```

`game-concept` extracts pitch + worldview + verbs and writes `docs/concept.md` ending with a **Chosen Genre**. The matching `game-<genre>` skill loads, declares the recommended stack and loop pattern, then hands off to `game-scaffold`. The generic skills handle implementation; the genre skill links to them rather than duplicating code.

### Concept + genre skills

| Skill | When it fires | What it does |
|---|---|---|
| [`game-concept`](./game-concept/SKILL.md) | New game idea, no `docs/concept.md` yet | Pitch → worldview → verbs → audience → genre selection. Writes `docs/concept.md`. |
| [`game-roguelike`](./game-roguelike/SKILL.md) | `docs/concept.md` chooses *roguelike* | Pillars (permadeath, procgen, turn-based depth), required systems checklist, recommended stack (Vite+TS+PixiJS+rot.js), loop pattern (speed scheduler), pitfalls, spec template. |
| [`game-deckbuilder`](./game-deckbuilder/SKILL.md) | `docs/concept.md` chooses *deckbuilder* | Pillars (deck-as-character, draw/play/discard, synergy, run variance), required systems (cards, zones, intents, energy, relics, map), recommended stack (Vite+TS+PixiJS or Phaser), loop pattern (turn-based instant), pitfalls, spec template. |

More genre skills (platformer, tactics, metroidvania, bullet-hell, puzzle, simulation) can be added following [`docs/genre-skill-template.md`](./docs/genre-skill-template.md).

### Generic skills

| Skill | When it fires | What it does |
|---|---|---|
| [`game-scaffold`](./game-scaffold/SKILL.md) | After `docs/concept.md` exists; choosing a stack or bootstrapping | Stack decision matrix (Phaser / PixiJS / rot.js / KAPLAY / raw Canvas), Vite+TS layout, seeded RNG, `.claude/settings.json` hooks for typecheck+test. The loaded genre skill overrides the matrix with its recommended stack. |
| [`game-loop`](./game-loop/SKILL.md) | Writing/debugging the main loop | Five loop patterns (variable, fixed-step accumulator, turn-based instant, speed scheduler, hybrid). The genre skill names which one to use. |
| [`game-systems`](./game-systems/SKILL.md) | Adding gameplay mechanics | Lightweight ECS, scene stack, input→action mapping, FOV, pathfinding, dungeon generation, save/load, event bus, determinism checklist. A menu — pick what the genre needs. |
| [`game-perf`](./game-perf/SKILL.md) | Measured performance problem | DevTools profiling workflow, object pooling, batched rendering, Web Workers, leak hunting. Refuses to guess without a profile. |

### How auto-trigger works

- `game-concept` fires on vague pitches, "new game idea", "worldview", "GDD", or an empty repo without `docs/concept.md`.
- Genre skills fire when `docs/concept.md` names their genre or when the user uses the genre noun ("roguelike", "deckbuilder", …) or a recognised exemplar ("Slay the Spire-like", "NetHack-like").
- Generic skills fire on technical keywords only (ECS, fixed timestep, FOV, profiling). They never fire on genre names.
- Each `SKILL.md` lists explicit `DO NOT TRIGGER` cross-references to keep the layers clean.

### Adding a new genre skill

Copy [`docs/genre-skill-template.md`](./docs/genre-skill-template.md) into `game-<genre>/SKILL.md` and fill in the nine required sections. The skill should link to generic skills for shared patterns rather than embedding code, keep its trigger keywords narrow (genre noun + 3–5 archetype titles), and stay under ~250 lines.

Each skill ends with a **Hand-off** section pointing at the next skill, so Claude can chain them without the user having to remember which is which.
