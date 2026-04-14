# skills

A personal collection of Claude Code skills.

## Web game development (2D / roguelike focus)

Four skills that cover the high-value phases of building a 2D web game — tuned for roguelikes but applicable to most tile/grid games. They auto-trigger on relevant keywords; no manual invocation needed.

| Skill | When it fires | What it does |
|---|---|---|
| [`game-scaffold`](./game-scaffold/SKILL.md) | Starting a new game, choosing a stack | Tech-stack decision matrix (Phaser / PixiJS / rot.js / raw Canvas), Vite+TS layout, seeded RNG bootstrap, `.claude/settings.json` hooks for typecheck+test |
| [`game-loop`](./game-loop/SKILL.md) | Writing/debugging the main loop | Fixed-timestep accumulator pattern, turn-based speed scheduler, animation queue, frame-pacing pitfalls |
| [`game-systems`](./game-systems/SKILL.md) | Adding gameplay mechanics | Lightweight ECS, scene stack, input→action mapping, FOV, pathfinding, dungeon generation, save/load, determinism checklist |
| [`game-perf`](./game-perf/SKILL.md) | Measured performance problem | DevTools profiling workflow, object pooling, batched rendering, Web Workers for procgen, leak hunting |

### Intended flow

```
concept ──▶ game-scaffold ──▶ game-loop ──▶ game-systems ──┐
                                   ▲                       │
                                   └─── game-perf ◀────────┘
                                   (only after profiling)
```

Each skill ends with a **Hand-off** section pointing at the next skill, so Claude can chain them without the user having to remember which is which.
