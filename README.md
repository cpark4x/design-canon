# design-canon

Linear's aesthetic got copied so many times someone built [linears.art](https://linears.art) just to catalog the clones. Dark mode + command palette + gradient mesh = another generic SaaS landing page. Most teams build their reference set from "what's hot" — and end up looking like everyone else.

design-canon is a curated reference library for AI-assisted design decisions: **75 top-designed apps**, scored across **9 dimensions**, tagged with **8 archetypes**, validated against six award programs (Awwwards SOTY, Apple Design Awards, CSS Design Awards, Webby, Google Play Best Of, Apple App Store Awards). Compose it into an Amplifier session and design questions get grounded in a real library instead of vibes.

## What you get

A thin context file loads automatically — the AI knows the framework (9 dimensions, 8 archetypes, quick-match tables by category and component) without consuming much context. When you need depth, the full skill loads on demand:

```
You: "What apps should I study for a fintech dashboard?"

AI: → Bloomberg Terminal (Information Density 5, IA 5, Visual Craft 4)
    → Wise (Visual Craft 5, Form Design 5, archetype: Minimalist Precision)
    → Flighty (Information Density 5, Motion 5)
    → Component study: command palette from Raycast/Linear
    → Watch out for: Dashboard Syndrome (anti-pattern #3)
```

The library includes:

- **15 component design patterns** — actionable specs (dimensions, timing, hex colors) for command palettes, sidebars, dark mode, dashboards, forms, empty states, and more
- **10 design anti-patterns** — common traps with named exemplars that avoid them ("The Linear Clone", "Electron Tax", "Dashboard Syndrome")
- **Structured YAML data** at `data/canon.yaml` — enables computed queries like "all apps with Visual Craft ≥ 4 AND Performance Feel ≥ 4"
- **Quarterly validation recipe** — researches recent award winners and degraded apps, produces structured update recommendations

## Quick start

Compose into any Amplifier project's bundle config:

```yaml
bundles:
  - source: git+https://github.com/cpark4x/design-canon
```

Then in any session:

```
"I want my app to feel warm and approachable — what's the reference?"
"Show me the best examples of information density."
"What's the right command palette pattern for a dev tool?"
```

That's it — the thin context loads automatically; the full skill loads when you ask for depth.

To run the quarterly staleness check (~15–30 min, requires web search):

```
amplifier run "execute @design-canon:recipes/validate-canon.yaml"
```

## How it works

1. **Compose the bundle** → `context/design-awareness.md` auto-loads. The AI knows the 9 dimensions, 8 archetypes, and quick-match tables — minimal context cost.
2. **Ask a design question** → AI matches your need to archetype + dimensions + category, then loads the full `design-canon` skill for specific apps with scores and study notes.
3. **Compose alongside `design-intelligence`** (optional) → its specialist agents (component-designer, art-director, layout-architect, etc.) draw from the canon for grounded recommendations. See `context/design-intelligence-integration.md`.

The library was scored by a critique pass that downgraded 14 inflated scores and upgraded 7 under-scored dimensions. Validation methodology is documented in `context/design-awareness.md`.

## Honest limits

- Web and desktop coverage is stronger than mobile — Apple Design Awards mitigate but don't eliminate the gap.
- Scores are calibrated, not measured — they're pointers to study, not benchmarks.
- The library reflects 2024–2026 design moments. Quarterly validation is required to stay current (recipe included).
- AI / conversational UI is an emerging category with fewer canonized exemplars than mature ones.

## License

Curated content licensed under [CC BY 4.0](LICENSE) — use it, build on it, attribute it.

## Built by

[Chris Park](https://www.linkedin.com/in/chrispark) — Microsoft Office of the CTO, AI Incubation. Built because "give me design inspiration" returned the same three apps every time.
