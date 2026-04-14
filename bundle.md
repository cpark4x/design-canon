---
bundle:
  name: design-canon
  version: 0.1.0
  description: Design excellence reference library — 75 top-designed apps scored, tagged, and cross-referenced for design inspiration

context:
  include:
    - context/design-awareness.md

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

- **9 scoring dimensions** (Visual Craft, Motion, IA, Performance Feel, Interaction Innovation, Emotional Resonance, Information Density, Content Primacy, Paradigm Originality)
- **8 design archetypes** (Minimalist Precision, Bold & Playful, Immersive Spectacle, Information Powerhouse, Warm & Human, Developer Craft, Content Canvas, Paradigm Breaker)
- **75 apps** each scored, tagged, and annotated with what to study
- **Cross-reference index** by dimension — find the best apps for any design quality

## Usage

Compose this bundle into your project. A thin context file loads automatically with
the dimensions and archetypes so the AI knows the framework. When you need specific
recommendations, the full library loads via the `design-canon` skill.

Ask things like:
- "What apps should I study for a fintech dashboard?"
- "I want my app to feel warm and approachable — what's the reference?"
- "Show me the best examples of information density"