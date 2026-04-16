# Integration: design-canon + design-intelligence

When this bundle is composed alongside `design-intelligence`, its agents
(component-designer, art-director, layout-architect, responsive-strategist, etc.)
gain access to the design-canon reference library.

## How It Works

The thin context file (`design-awareness.md`) loads automatically and gives
all agents awareness of the 9 dimensions, 8 archetypes, and quick-match tables.
When an agent needs deeper reference — specific apps, component patterns, scores,
or anti-patterns — it loads the full skill:

```
load_skill(skill_name="design-canon")
```

## When design-intelligence Agents Should Reference the Canon

| Agent | Canon Use |
|-------|-----------|
| **component-designer** | Load canon for component patterns (command palette, sidebar, forms, etc.) and exemplar apps for the component being designed |
| **art-director** | Reference archetypes and Visual Craft top-scorers to ground aesthetic direction in proven examples |
| **layout-architect** | Check IA dimension scores and Information Density exemplars for layout decisions |
| **responsive-strategist** | Study mobile-list apps for touch-optimized patterns |
| **animation-choreographer** | Reference Motion & Delight top-scorers and the micro-interactions pattern |
| **voice-strategist** | Study Emotional Resonance top-scorers for tone calibration |

## Structured Queries via YAML

For computed queries, agents can read `data/canon.yaml` directly:

```
# "Find all apps with Visual Craft >= 4 AND Emotional Resonance >= 4"
# Read data/canon.yaml, filter by scores
```

## Composition

To use both bundles together, compose them in your project's bundle config:

```yaml
bundles:
  - design-canon
  - design-intelligence
```