---
bundle:
  name: design-canon
  version: 0.3.0
  description: Design excellence reference library — 75 top-designed apps scored, tagged, and cross-referenced for design inspiration and component-level study

context:
  include:
    - context/design-awareness.md
    - context/design-intelligence-integration.md

tools:
  - module: tool-skills
    config:
      skills:
        - "@design-canon:skills/design-canon"
---

# Design Canon

A design excellence reference library for building better-designed applications.

This bundle provides a curated, scored, and cross-referenced library of 75 top-designed
apps across web, desktop, and mobile — researched from Awwwards, Apple Design Awards,
design publications, and practitioner consensus.

## What's Inside

- **75 apps** scored across **9 dimensions**, tagged with **8 archetypes**, validated against 6 award programs
- **15 component design patterns** — actionable specs (dimensions, timing, hex colors) extracted from the best implementations
- **10 design anti-patterns** — common traps with named exemplars that avoid them
- **"Best For..." guides** — by app category (13) and by UI component (15)
- **Structured YAML data** — enables computed queries ("all apps with Visual Craft ≥ 4 AND Performance Feel ≥ 4")
- **Staleness recipe** — quarterly validation against latest award winners
- **Cross-reference index** by dimension — find the best apps for any design quality

## Usage

Compose this bundle into your project. A thin context file loads automatically with
the dimensions and archetypes so the AI knows the framework. When you need specific
recommendations, the full library loads via the `design-canon` skill.

Ask things like:
- "What apps should I study for a fintech dashboard?"
- "I want my app to feel warm and approachable — what's the reference?"
- "Show me the best examples of information density"