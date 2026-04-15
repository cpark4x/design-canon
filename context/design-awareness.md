# Design Excellence Reference Library (v0.2)

You have access to a curated, validated library of 75 top-designed apps across web, desktop,
and mobile. Use it when the user is making design decisions, starting new projects,
or asking for design inspiration.

## When to Use

When the user asks about design direction, app inspiration, visual style, UX patterns,
"what should this look like?", or "what's the best example of X?" — load the `design-canon`
skill for the full library with scores, cross-references, component studies, and study notes.

```
load_skill(skill_name="design-canon")
```

## Quick Reference (Always Available)

### The 9 Scoring Dimensions

| Dimension | Measures |
|-----------|---------|
| **Visual Craft** | Typography, color, composition, aesthetic originality |
| **Motion & Delight** | Animation as structural meaning, not decoration |
| **Information Architecture** | Navigation, hierarchy, findability at scale |
| **Performance Feel** | Perceived speed as a design quality (sub-50ms target) |
| **Interaction Innovation** | Novel gestures, keyboard systems, command interfaces |
| **Emotional Resonance** | Personality, warmth, emotional attachment |
| **Information Density** | Complex data displayed without overwhelm |
| **Content Primacy** | UI disappears; content IS the interface |
| **Paradigm Originality** | Created patterns the rest of the category copies |

### The 8 Design Archetypes

| Archetype | The Vibe | Key Exemplars |
|-----------|----------|---------------|
| **Minimalist Precision** | Clean, intentional, every pixel earned | Things 3, Craft, iA Writer, Aesop |
| **Bold & Playful** | Confident color, personality, breaks norms | Duolingo, CARROT Weather, Balatro |
| **Immersive Spectacle** | Cinematic, 3D, scroll-driven "wow" | Lusion, Apple.com, Neva |
| **Information Powerhouse** | Dense data displayed beautifully | Bloomberg, McMaster-Carr, Flighty |
| **Warm & Human** | Illustration, softness, emotional warmth | Headspace, Notion, Gentler Streak |
| **Developer Craft** | Dark themes, keyboard-first, precision | Linear, Raycast, Superhuman, Warp |
| **Content Canvas** | Interface vanishes, content dominates | TikTok, iA Writer, Darkroom, Kino |
| **Paradigm Breaker** | Invented the pattern everyone copied | Figma, TikTok, Uber, Notion |

### How to Recommend

When the user describes what they're building, match their needs to:

1. **Archetype** — What vibe are they going for?
2. **Top dimensions** — What design qualities matter most?
3. **Category analogs** — What existing apps are in their space?
4. **Component patterns** — What specific UI element do they need? (load full skill)

Then load the full skill for specific app recommendations, scores, and study notes.

### Quick Matching Guide — By Category

| User building... | Recommend studying... |
|------------------|-----------------------|
| Developer tool | Linear, Raycast, Vercel, Warp, Superhuman |
| Fintech/dashboard | Bloomberg, Wise, Flighty, Revolut, Robinhood |
| Health/wellness | Headspace, Calm, Gentler Streak, Strava |
| Creative tool | Figma, Procreate, Darkroom, Blender |
| E-commerce | Aesop, McMaster-Carr, Apple.com |
| Content/editorial | NYT Interactive, Bloomberg, Brutus Magazine |
| Productivity | Things 3, Craft, Bear, Notion, Obsidian |
| Social/community | TikTok, Strava, Pinterest, Slack |
| Utility (boring category) | CARROT Weather, (Not Boring) Habits, Flighty, Duolingo |
| Writing tool | iA Writer, Bear, Craft |
| AI / Conversational UI | ChatGPT, Claude, Perplexity (emerging category) |
| Gaming | Balatro, Neva, (Not Boring) Habits |

### Quick Matching Guide — By Component

| User needs... | Study these... |
|---------------|---------------|
| Navigation / sidebar | Linear, Notion, Raycast, Figma |
| Command palette / keyboard-first | Raycast, Linear, Superhuman, VS Code |
| Data visualization / charts | Bloomberg, Flighty, Wise, Fantastical |
| Onboarding / first-run | Duolingo, Headspace, Notion, Robinhood |
| Dark mode | Linear, Darkroom, Warp, Vercel |
| Typography system | iA Writer, Bear, Stripe, Aesop |
| Animation / micro-interactions | Things 3, Duolingo, Airbnb, (Not Boring) Habits |
| Form design | Wise, Stripe, GOV.UK |
| Card / grid layouts | Pinterest, Airbnb, Spotify |
| Pricing pages | Stripe, Vercel, Framer |

Load the full skill for detailed component-by-component study notes.

### Key Insight: Why Most Apps Look the Same

Linear's design spawned an entire copycat movement (documented at linears.art).
"Dark mode + gradient + command palette" has become the new Bootstrap — competent
but forgettable.

The antidote is **specificity**:
- Serve a single design master (McMaster-Carr = findability, GOV.UK = accessibility)
- Personality differentiates (CARROT Weather, Duolingo, Balatro)
- Native performance IS a design quality (Superhuman 50ms, Craft sub-50ms)
- Have a point of view about what design means in your category

### Validation

This library was validated against Awwwards SOTY, Apple Design Awards (2022-2025),
CSS Design Awards WOTY, Webby Awards, Google Play Best Of, and design community
consensus. Scores were calibrated by a critique pass that downgraded 14 inflated
scores and upgraded 7 under-scored dimensions.