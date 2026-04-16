## Component Design Patterns

Fifteen UI component patterns extracted from the best production apps. Each pattern documents specific dimensions, behaviors, states, timing, and visual treatment — not principles, but **recipes** an AI or engineer can apply directly.

---

### 1. Command Palette

**Best exemplars:** Raycast, Linear, Superhuman, VS Code, Figma

**The pattern:**
A full-width modal overlay triggered by a single keyboard shortcut (`⌘K` or `⌘P`). The palette appears centered horizontally, positioned in the upper third of the viewport (roughly 20–25% from top). Width is 640–720px (Raycast uses 750px on desktop). The input field is oversized — 44–48px tall with 16–18px font, no visible border, just a search icon (magnifying glass, 20px, muted color) left-aligned. Results appear immediately below in a flat list with no separator lines between items — only background-color shift on hover/active (`rgba(255,255,255,0.06)` on dark themes, `rgba(0,0,0,0.04)` on light). Each result row is 40–44px tall, showing: icon (20px, left), label (14–15px medium weight), and right-aligned shortcut hint in a `kbd`-style pill (11px monospace, `border-radius: 4px`, subtle border). The list is keyboard-navigable: `↑↓` moves a visible highlight, `Enter` executes, `Escape` closes. The backdrop is a dark scrim (`rgba(0,0,0,0.5)`) with `backdrop-filter: blur(8–12px)` — Linear and Raycast both use this. Animation: the palette fades in over 120–150ms with a subtle scale from `0.98` to `1.0`. Results filter with every keystroke — latency must be under 16ms (one frame). Superhuman groups results by category (People, Labels, Actions) with small section headers (11px uppercase, muted color). Raycast nests subcommands: selecting an app reveals its actions without a page transition, using a breadcrumb trail in the input field.

**Key decisions:**
The best command palettes are **context-aware** — Linear surfaces different commands when you're in a project view vs. inbox. Superhuman pre-ranks results by frequency of use, not alphabetical. Raycast maintains a persistent history and learns from selections, pushing frequently-used commands to the top. VS Code separates file search (`⌘P`) from command search (`⌘⇧P`) with a `>` prefix character — this dual-mode approach in a single component is elegant. Figma scopes the palette to contextually relevant actions (e.g., showing alignment commands only when objects are selected). The critical UX detail: **the palette must be faster than the menu bar**. If there's any perceptible delay between keystroke and results, users revert to clicking.

**Anti-pattern:**
Building a command palette that's really just a glorified search box — no keyboard navigation, no shortcut hints, no result grouping, no frecency ranking. The worst implementations show a loading spinner while fetching results, or require pressing Enter to search instead of filtering live. Another failure: not scoping results to context, so the user sees 200+ undifferentiated commands in a flat list.

---

### 2. Sidebar Navigation

**Best exemplars:** Linear, Notion, Figma, Obsidian, Slack

**The pattern:**
A persistent left-side panel, 240–280px wide (Linear: 240px, Notion: 248px, Figma: 241px). Background is slightly offset from the main content — in dark mode, sidebar is 1–2 stops darker (Linear sidebar: `#101014`, content: `#17171C`). In light mode, sidebar is tinted or slightly gray (`#F7F7F5` in Notion). The sidebar divides into zones from top to bottom: (1) **Workspace switcher** — a clickable row at the top, 44–52px tall, showing workspace icon (24–28px rounded square) + name (14px semibold) + chevron. (2) **Primary navigation** — 5–8 items max, each 32–36px tall, with 20px icons and 13–14px labels. Active state uses a background fill (`border-radius: 6px`, not full-width — inset 8px from edges) plus bolder text weight (medium→semibold) or accent color. (3) **Collapsible sections** — "Favorites," "Projects," "Channels" — with 11px uppercase headers in muted gray and disclosure triangles. (4) **Tree structure** — nested items indent 16–20px per level, with optional connector lines (Obsidian) or just indentation (Notion). Items support drag-to-reorder. Hover reveals a `+` button and `•••` menu icon at right. The sidebar is resizable by dragging its right edge (cursor changes to `col-resize`), with a snap point at the default width and a minimum of ~180px. Linear and Notion both allow full collapse to icons-only mode (56–64px wide) or complete hiding with `⌘\` or `⌘B`.

**Key decisions:**
Linear keeps the sidebar visually quiet — no colored icons, all monochrome, only the active item gets accent treatment. This lets the content area dominate attention. Notion allows infinite nesting in sidebar trees, which is powerful but risks becoming unwieldy — they mitigate this with smooth collapse animations (200ms ease-out). Obsidian shows the full file tree and trusts power users to manage depth. Slack uses a bold/unbold distinction plus a badge (unread count) for state, which is information-dense. Figma separates layers panel from pages panel as two distinct sidebar functions, switchable via tabs at the top. The critical decision: **should the sidebar scroll independently?** Yes — always. The sidebar gets its own scroll context with an auto-hiding thin scrollbar (4px wide, 50% opacity).

**Anti-pattern:**
Sidebars wider than 300px that eat into content area. Icon-only sidebars with no tooltips. Using full-saturation colored icons for every item (looks like a Christmas tree). Sidebar navigation that cannot be collapsed or hidden on smaller screens. Mixing navigation items and action buttons in the same list without visual separation.

---

### 3. Onboarding / First-Run

**Best exemplars:** Duolingo, Headspace, Notion, Robinhood, Slack

**The pattern:**
The onboarding flow is a linear sequence of 3–7 screens, each asking one question or demonstrating one concept. Progress is shown via a segmented bar at the top (not dots — Duolingo uses a thin segmented bar, each segment filling with green as you advance). Each screen is single-purpose: one illustration/animation (200–280px tall, centered), one headline (24–28px bold, max 8 words), one supporting line (15–16px regular, max 20 words), and one primary action button (full-width or near-full-width, 48–56px tall, 16px bold text, `border-radius: 12–16px`). Duolingo's genius: the first screen asks you to choose your language with big tappable cards — you're *doing the product* within 3 seconds, not reading about it. Headspace plays a 60-second animation with a calming voiceover before asking anything. Robinhood asks "What's your experience level?" with three simple options — this personalizes the experience immediately. Notion shows a nearly-empty workspace with one pre-filled page and a pulsing blue dot drawing you to click. Slack joins you to a `#general` channel with a friendly bot message already visible — zero-state is pre-populated.

**Key decisions:**
Duolingo and Headspace both **delay account creation** — you experience value before being asked to sign up. This is the single most impactful onboarding decision. Robinhood collects necessary legal information (SSN, address) but breaks it into single-field screens with large input fields and progress indication, making a tedious process feel light. Notion's approach is minimal — almost no onboarding flow, just a well-designed empty state (see Pattern 12). The best implementations let you skip the tutorial without penalty and provide a way to replay it later. Duolingo uses celebration micro-interactions (confetti, sounds, XP points) on the very first completed action, establishing the reward loop immediately.

**Anti-pattern:**
A five-screen carousel of feature descriptions with "Next" buttons that the user mashes through without reading. Requiring email + password + verification before the user sees any product value. Tooltip tours that point to 12 different UI elements in sequence, overwhelming users. Showing the full complexity of the product on first launch instead of progressive disclosure.

---

### 4. Data Dashboard / Dense Information

**Best exemplars:** Bloomberg Terminal, Flighty, Fantastical, DaVinci Resolve

**The pattern:**
Dense dashboards use a **grid system with fixed gutters** — typically 12–16px gutters, with content blocks (cards/panels) filling defined regions. Bloomberg uses a tiled window system where each "panel" (watchlist, chart, news) is a resizable pane in a 2×2 or 3×2 grid. Background is extremely dark (`#0A0A0A` to `#121212`) because users stare at it for hours — pure black is avoided to reduce OLED eye strain. Data text is small but high-contrast: 11–13px monospace for tabular numbers (Bloomberg uses a proprietary monospace font; alternatives: SF Mono, JetBrains Mono). Numeric alignment is always **right-aligned with tabular/monospace figures** so decimal points stack vertically. Color coding is semantic and restrained: green for up/positive, red for down/negative, white/gray for neutral — no other hues in the core data. Flighty uses a timeline visualization (the flight progress bar) that packs altitude, time zones, departure/arrival, delays, and gate info into a single horizontal strip — every pixel earns its place. Fantastical shows a merged calendar with color-coded event blocks, but the key density trick is the **scrollable day/week/month view toggle** that never loses context — the selected date persists across views. DaVinci Resolve stacks five "pages" (Media, Cut, Edit, Fusion, Color, Fairlight, Deliver) as tabs, each a full workspace — the lesson is to **partition complexity into modes**, not cram it into one screen.

**Key decisions:**
Bloomberg's information density works because of relentless consistency — every panel follows identical internal spacing (8px padding), identical header treatment (bold label + close/minimize buttons right-aligned), and identical text hierarchy. Flighty succeeds because it **layers information temporally** — what you need now (gate, delay status) is large and prominent; what you need later (baggage carousel) is present but subdued. The critical decision in dashboard design: choose between **fixed layout** (Bloomberg — user arranges panes once, positions persist) and **responsive layout** (Fantastical — the system decides arrangement). Fixed layouts serve experts who want control; responsive serves casual users who want clarity.

**Anti-pattern:**
Coloring every data point a different hue, creating a rainbow that conveys no hierarchy. Using proportional fonts for tabular data, causing misaligned columns. Putting too much interactivity on the dashboard itself — hover tooltips that occlude adjacent data, filters that trigger full-page reloads. Dashboard cards with excessive padding and rounded corners that waste 40% of screen real estate on whitespace.

---

### 5. Dark Mode

**Best exemplars:** Linear, Darkroom, Warp, Vercel, Bloomberg

**The pattern:**
Dark mode is not "invert all colors." The background is a dark gray, never pure black — Linear uses `#111111`–`#17171C`, Vercel uses `#0A0A0A`, Warp uses `#0E0E0E`. Primary text is not pure white — it's slightly muted: `#E8E8E8` to `#EDEDEF` (about 90–93% brightness). Secondary text drops to `#8A8A8A`–`#A0A0A0` (55–65% brightness). Borders and dividers are subtle: `rgba(255,255,255,0.08)` to `rgba(255,255,255,0.12)` — never solid gray lines. Elevation is expressed through **lighter backgrounds**, not shadows (shadows are invisible on dark surfaces). A card on a dark background is `#1A1A1A` on a `#111111` base; a modal floats at `#222222`. Accent colors must be desaturated 10–20% compared to their light-mode counterparts — a `#0066FF` blue in light mode becomes `#4D9AFF` in dark mode to avoid vibrating against dark backgrounds. Linear's purple accent is `#8B5CF6` — note the medium saturation, not neon. Darkroom (photo editor) dims its entire UI to near-black (`#0D0D0D`) so the photo being edited is the only source of color — toolbars use `#1A1A1A` icons on `#0D0D0D` backgrounds with no borders.

**Key decisions:**
Linear maintains a **single cohesive dark palette** — there's no "dark mode with light cards" mixing. Warp (terminal) uses slight blue-tinting in its grays (`#0E1117` instead of neutral `#0E0E0E`) to feel warmer and more distinctive. Vercel keeps dark mode extremely neutral (pure gray scale) because their product displays user content that could be any color. The hardest dark mode challenge is **images and illustrations** — Bloomberg solves this by having no illustrations; Linear uses illustrations with transparent backgrounds designed for dark. The critical decision: do you support a **system-preference toggle** (auto-switching) or manual toggle? Best practice is both — a three-way switch: Light / Dark / System. The transition between modes should be instant (no fade animation — it causes a flash of intermediate state).

**Anti-pattern:**
Using `filter: invert(1)` or automated color inversion — this destroys images, brand colors, and semantic color coding. Using pure black (`#000000`) backgrounds, which create harsh contrast with white text and cause "halation" (bright text bleeds on OLED screens). Keeping fully saturated accent colors that appear to glow and cause eye strain. Not adjusting shadow intensity — dark mode should have minimal or zero `box-shadow` because it looks broken on dark surfaces.

---

### 6. Typography System

**Best exemplars:** iA Writer, Bear, Stripe, Aesop (the retailer), GOV.UK

**The pattern:**
A typography system has 2–3 font families maximum, a modular type scale, and strict rules for when each level is used. iA Writer uses a single custom monospace font (iA Writer Mono) at 16px with 1.6 line-height and a single blue cursor — the entire interface is one typeface at one size, which is radically disciplined. Bear uses Avenir Next for body text and SF Pro for UI elements, keeping editorial content and interface chrome typographically separated. Stripe's marketing site uses a geometric sans-serif (their custom font "Stripe Roobert" or fallback to Inter) with a type scale of 14 / 16 / 20 / 24 / 32 / 48 / 64px — each step is roughly a 1.25–1.5 ratio. Body text is 16–18px / 1.6 line-height. Headlines are 32–48px / 1.15 line-height (tighter leading as size increases). Paragraph max-width is 65–75 characters (about 680px at 16px body size). GOV.UK uses GDS Transport (a custom Helvetica-like) at 19px body on desktop — notably large — because their audience includes users with low literacy and poor vision. They enforce a strict hierarchy: Page title (48px bold), Section heading (36px bold), Subsection (24px bold), Body (19px regular), Caption (16px regular, gray). Aesop uses Suisse Works (serif) for product copy and Suisse Intl (sans-serif) for navigation — the serif/sans pairing signals "editorial luxury" vs. "functional interface."

**Key decisions:**
iA Writer's single-font approach proves you don't need a type scale to have great typography — you need *commitment*. Stripe's system works because every size in the scale has a defined role (never two sizes competing for the same function). GOV.UK's decision to set body text at 19px was evidence-based — user testing showed comprehension improvement at larger sizes. The critical implementation detail: **use `font-variant-numeric: tabular-nums`** in any context showing numbers in columns or that update dynamically (prices, stats, timers), so digits don't cause layout shift. Set `text-rendering: optimizeLegibility` for headlines and `-webkit-font-smoothing: antialiased` on dark backgrounds (subpixel rendering looks fuzzy on dark).

**Anti-pattern:**
Using 6+ font sizes without a system — a 13px here, 15px there, 17px somewhere else with no governing scale. Pairing two sans-serif fonts that are too similar to differentiate (Helvetica + Arial). Setting body text below 15px on mobile. Line-height below 1.4 for body text. Paragraphs wider than 80 characters per line, causing tracking fatigue. Using `font-weight: bold` (700) when medium (500) or semibold (600) would create sufficient contrast.

---

### 7. Micro-interactions & Animation

**Best exemplars:** Things 3, Duolingo, Airbnb, (Not Boring) Habits, Revolut

**The pattern:**
Micro-interactions follow a **trigger → animation → feedback** loop. Things 3's checkbox completion is the canonical example: tap the circle, it fills with a radial wipe animation (200ms), the task text strikes through with a left-to-right sweep (150ms, 50ms delay), then the row collapses after a 400ms pause — giving the user time to undo. Duolingo plays a bouncing XP badge (+10 XP) that flies upward and fades out over 600ms, combined with a haptic tap (UIImpactFeedbackGenerator medium) and a "ding" sound — three sensory channels reinforce the action. Airbnb's heart/save animation scales the icon from 1.0→1.3→1.0 over 300ms with an ease-out-back curve (slight overshoot), and fills red with a 150ms fade. (Not Boring) Habits uses physics-based spring animations for nearly everything — cards bounce into place with `damping: 15, stiffness: 150` (in SwiftUI spring terms), giving everything a playful weight. Revolut's card flip animation for revealing card details is a 3D rotation (Y-axis, 500ms) with a midpoint content swap. For state transitions: fade crossfades take 150–200ms, slide transitions take 250–350ms with ease-out. For loading states: skeleton screens pulse with an opacity animation between 0.1 and 0.3 over 1.5s, using ease-in-out.

**Key decisions:**
Things 3 delays destructive visual feedback (row collapse) to allow undo — this is a **trust animation**: it tells the user "your action registered, and you can still reverse it." Duolingo layers multiple feedback signals (visual + haptic + audio) because language learning benefits from emotional reinforcement. The best implementations use **interruptible animations** — if the user taps again mid-animation, it reverses or redirects smoothly, never getting stuck. (Not Boring) Habits proves that spring animations feel more natural than bezier curves for interactive elements because springs don't have a fixed duration — they settle based on physics, which matches user expectation. The critical rule: **direct-manipulation animations (drag, swipe, pinch) must be 0ms delay** — they track the finger. **State change animations (appear, disappear, transition) use 150–350ms.** Anything over 400ms feels sluggish.

**Anti-pattern:**
Animating everything — if every element bounces, slides, and fades, the interface feels like a toy and slows the user down. Using linear easing (no acceleration curve), which looks mechanical. Animations longer than 500ms for frequent actions. Playing sounds without a way to disable them. Animating layout properties (`width`, `height`, `top`, `left`) instead of `transform` and `opacity`, causing frame drops and jank.

---

### 8. Search Interface

**Best exemplars:** McMaster-Carr, Raycast, Spotify, Pinterest, Figma

**The pattern:**
The search input is a single text field, 40–48px tall, with a magnifying glass icon (16–20px) and placeholder text describing what's searchable ("Search issues, projects, and commands…"). McMaster-Carr is the gold standard for faceted search: results appear instantly (server-rendered, no client-side delays), and the left sidebar shows refinement facets as a deeply nested category tree with checkboxes — every refinement is instantaneous and additive. The URL updates with every filter change, so searches are shareable and bookmarkable. Spotify's search opens to a **discovery state**: before any query, the screen shows genre/mood browsing cards — search is both a utility and a browsing experience. Pinterest shows results in a masonry grid (see Pattern 9) with results loading on scroll, and a row of **pill-shaped filter chips** below the search bar ("Board", "Color", "Style") that narrow results without a separate faceted sidebar. Figma's search highlights matching text within results using a `<mark>`-style yellow/orange background fragment. Raycast shows results as you type (every keystroke) with the top result pre-selected — pressing Enter executes immediately. Autocomplete suggestions appear in a dropdown with matching characters bolded. All five apps: **search results appear in <100ms**. There is no search button — results are live, filtering on every keystroke (debounced 100–150ms for network queries, 0ms for local).

**Key decisions:**
McMaster-Carr's killer feature: the **parametric table** — after searching, results display in a structured table where every column is sortable and filterable, not a list of cards. This only works when product data is highly structured. Spotify treats empty-query search as a **discovery surface**, not a dead end — this keeps users engaged even when they don't know what they want. Pinterest's pill-chip filters are visible on mobile without opening a separate panel — this keeps refinement in the flow of scrolling. The critical decision: **should results replace the current page or appear in an overlay?** Raycast uses an overlay (command palette style). Spotify replaces the page. McMaster-Carr replaces the page. The answer depends on whether search is the primary or secondary activity.

**Anti-pattern:**
Requiring the user to press Enter or click a "Search" button to see results. Showing "No results found" without suggesting corrections or alternatives. Search that doesn't handle typos (no fuzzy matching). Filter panels that require scrolling through 50+ uncategorized checkboxes. Resetting all filters when the search query is modified.

---

### 9. Card & Grid Layouts

**Best exemplars:** Pinterest, Airbnb, Spotify, Figma Community, Framer

**The pattern:**
Two dominant grid types: **masonry** (variable-height cards in columns, à la Pinterest) and **uniform** (fixed-height cards in rows, à la Airbnb). Pinterest masonry: columns are fixed-count (2 on mobile, 4–6 on desktop), each column 236px wide on desktop, with 16px gutters. Cards have no fixed height — they size to their content (image aspect ratio preserved), creating the characteristic staggered layout. Each card: image (full-width, `border-radius: 16px`), then 8px spacing, then title (14px semibold, 2-line clamp with `text-overflow: ellipsis`), then attribution (12px, gray). Airbnb uses a uniform grid: cards are 300–330px wide, image is 4:3 aspect ratio with `border-radius: 12px`, content below shows price (16px bold), title (14px regular), rating (14px, star icon + number). Spotify uses horizontal scrollable rows ("shelves") of cards — each card is 180×180px (album art) or 160×200px (playlist) with `border-radius: 8px`. Framer and Figma Community use a 3-column uniform grid at 1200px viewport with 24px gutters. Cards have a **hover elevation effect**: Airbnb scales the image `transform: scale(1.04)` over 300ms; Figma shows a shadow (`box-shadow: 0 4px 24px rgba(0,0,0,0.12)`). All cards are links — the entire surface is clickable, not just the text.

**Key decisions:**
Pinterest chose masonry because their content (images of varying aspect ratios) would look broken cropped to uniform heights. Airbnb chose uniform because consistent card heights enable easy scanning and comparison — you can compare prices across a row. Spotify's horizontal shelves prevent vertical page bloat and encourage lateral browsing. The critical CSS decision: masonry requires either CSS `column-count` (simple but reorders items), JavaScript layout (Masonry.js / react-masonry), or CSS Grid with `grid-template-rows: masonry` (still experimental). The best implementations lazy-load images with `loading="lazy"` and use `aspect-ratio` CSS to reserve space, preventing layout shift. Cards should have a `:focus-visible` outline for keyboard navigation (2px solid accent, 2px offset).

**Anti-pattern:**
Cards with inconsistent internal structure — some have images, some don't, some have 3 lines of text, some have 7 — creating a jagged mess. Hover effects that shift card positions and cause layout reflow. Using masonry layout for content that's naturally uniform (e.g., pricing cards, user profiles). Not handling the "last row" — a 3-column grid with 4 items where the last item sits alone, left-aligned, looks unfinished.

---

### 10. Form Design

**Best exemplars:** Wise (TransferWise), Stripe, GOV.UK, Typeform-style (one-question-at-a-time)

**The pattern:**
The dominant modern form pattern is **one question per screen** (Wise, Typeform) or **single-column, progressive** (Stripe, GOV.UK). Wise's money transfer form is a single-column sequence: each step shows one input (amount, currency, recipient) on a full screen with a large input field (56–64px tall, 24–32px font size), a clear label above (16px semibold), and a "Continue" button below (full-width, 48–56px tall). No multi-column layouts. GOV.UK's form guidelines are canonical: labels are **above** inputs (not beside — tested and proven more accessible), each input group has hint text below the label in gray (16px), error messages appear above the input in red (`#D4351C`) with a 4px red left border on the field group, and errors are also collected in a summary box at the top of the page. Stripe's checkout uses **smart defaults and auto-formatting**: the card number field auto-detects Visa/MC/Amex and shows the card brand icon, groups digits with spaces (4242 4242 4242 4242), and auto-advances cursor to the next field (expiry → CVC). Input fields are 44–48px tall with 14–16px text, `border: 1px solid #E0E0E0`, `border-radius: 6–8px`, and a focus state of `border-color: #635BFF` (Stripe purple) with `box-shadow: 0 0 0 3px rgba(99,91,255,0.2)`. Required fields are **not** marked with asterisks — instead, optional fields are marked "(optional)".

**Key decisions:**
Wise proves that one-question-per-screen reduces abandonment — even though there are more screens, each feels trivial. This works for complex flows (financial, legal) where every field needs explanation. Stripe proves that **inline validation** (validating as the user types or on blur) is superior to validate-on-submit for fields with clear rules (email, card number). GOV.UK proved through usability testing that **top-aligned labels** are faster than left-aligned or placeholder-only labels, and that **questions phrased as sentences** ("What is your email address?") outperform single-word labels ("Email"). The critical decision: **when to validate**. Best practice: validate on blur for format rules, validate on submit for required-field rules, and never validate while the user is still typing.

**Anti-pattern:**
Using placeholder text as the only label — once the user starts typing, they forget what the field is for. Multi-column form layouts on mobile that force horizontal scrolling. Disabling the submit button until all fields are valid (the user can't tell *why* it's disabled). Error messages that say "Invalid input" without explaining what's wrong. Dropdowns for fewer than 5 options (use radio buttons instead).

---

### 11. Pricing / Plan Comparison

**Best exemplars:** Stripe, Vercel, Framer, Linear, Notion

**The pattern:**
Pricing pages use a **2–4 column layout** (one per plan), each column being a card 280–340px wide. The recommended plan is visually promoted: Vercel uses a brighter border (`border: 2px solid #0070F3`), a "Most Popular" badge (pill shape, accent color background, 12px uppercase text), and sometimes a slight vertical offset (raised 8px). Plan name is at the top (18–20px semibold), then price in the largest text on the card (40–56px bold + currency symbol at 20px + "/mo" at 14px regular). Below price: a one-line description (14px, muted color), then a CTA button (full card width, 44px tall), then a feature list. Features are listed with checkmark icons (16px, green `#22C55E` or accent color) and 14px text — the recommended plan's checklist is longer, creating a taller card that draws the eye. Stripe's pricing page is exemplary: it segments by use case at the top (tabs: "Startups", "Enterprises", "Platforms"), then shows only the 2–3 relevant plans — avoiding the 5-plan wall of confusion. Linear offers just two tiers (Free and Pro) — radical simplicity. Notion shows a comparison table below the cards: a full-width table where rows are features and columns are plans, with checkmarks and "—" dashes. The table rows alternate between white and `#FAFAFA` for scannability.

**Key decisions:**
Stripe shows price **without requiring toggling between monthly/annual** — both are visible, with the annual discount shown as a green badge ("Save 20%"). Vercel defaults the toggle to annual billing (which benefits them) but shows monthly prominently. Framer eliminates the "per seat" confusion by pricing per site, not per user. Linear's decision to have only two tiers eliminates analysis paralysis — the choice is binary: free or paid. The critical UX decision: **default to the plan you want to sell**, visually emphasize it, and make the CTA copy specific ("Start building" not "Choose plan"). Notion adds a "Contact sales" card for Enterprise that has no listed price — this is intentional anchoring.

**Anti-pattern:**
Five or more plan tiers displayed simultaneously with minor differences (what's the difference between "Pro" and "Business"?). Feature comparison tables with 40+ rows — nobody reads them. Toggle switches between monthly/annual that reset user scroll position. "Custom pricing" as the only enterprise option with no ballpark. Hiding the free tier or burying it in small text to push paid plans.

---

### 12. Empty States

**Best exemplars:** Notion, Slack, Headspace, Craft, Bear

**The pattern:**
An empty state appears when a section has no content: empty project, empty inbox, no search results, first-time feature view. The best empty states have three layers: (1) **Illustration or icon** — a custom illustration (200–280px wide/tall), slightly muted in color (not full saturation), either hand-drawn style (Notion, Slack) or clean vector (Craft, Bear). Notion uses their signature black-and-white line illustrations of objects (a plant, a document). Headspace uses calming gradient blobs. Bear shows a cute bear mascot with contextual expressions. (2) **Headline** — 18–22px semibold, max 6 words, written as encouragement not error ("No projects yet" not "Error: Empty"). (3) **Action** — a single primary button ("Create your first project", "Import from…") or a brief instruction ("Press ⌘N to create a new note"). The empty state occupies the center of the content area (vertically and horizontally centered with `flexbox`), with the illustration above the text. The entire composition is a single centered column, max 400px wide. Slack pre-populates channels with a bot message explaining the channel's purpose — technically, the channel is never "empty." Craft shows three suggested templates as cards — the empty state doubles as a starting point.

**Key decisions:**
Notion's empty states are **barely there** — a single line of gray text ("Press Enter to continue…" or an inline `/` command hint) — because Notion assumes users know what to do. This works for a power-user audience. Slack takes the opposite approach: empty states are chatty and warm, with full-sentence explanations and emoji. Headspace uses the empty state as a **motivation moment** — the illustration and copy reinforce the brand's calming emotional tone. Craft turns empty states into **decision points** by showing templates. The critical decision: is your empty state a dead end (just informational) or a **springboard** (includes a CTA that initiates the first action)?

**Anti-pattern:**
A blank white screen with no guidance. Empty states that say "No data" or "Nothing here" without telling the user *what to do about it*. Using generic stock illustrations that don't match the product's visual language. Empty states that show error-style messaging (red, warning icons) for non-error situations.

---

### 13. Loading & Progress States

**Best exemplars:** Linear, Superhuman, Stripe, Apple.com

**The pattern:**
Three tiers of loading treatment based on expected duration: (1) **Instantaneous (<100ms):** No loading indicator. The UI updates immediately. Both Linear and Superhuman use **optimistic updates** — when you mark an issue as done or archive an email, the UI reflects the change instantly and syncs in the background. If the sync fails, the action is quietly reverted with a subtle toast ("Couldn't save — reverted"). (2) **Brief (100ms–2s):** Skeleton screens. The layout renders immediately with gray placeholder shapes (`background: #E0E0E0` on light, `#2A2A2A` on dark, `border-radius: 4px`) that match the dimensions of the expected content. A shimmer animation sweeps left-to-right: a `linear-gradient(90deg, transparent, rgba(255,255,255,0.08), transparent)` that translates across the skeleton over 1.5s, repeating. Stripe's dashboard uses this extensively. Linear shows a single thin progress bar at the very top of the viewport (2px tall, accent-colored, animating width from 0%→90% with ease-out, then jumping to 100% on complete) — similar to NProgress/nprogress. (3) **Long (>2s):** A determinate progress indicator. Apple.com's product pages use an explicit scroll-driven progress bar for long page loads. For file uploads or exports, show percentage with a bar: `height: 4–8px`, `border-radius: full`, `background: accent-color`, with a text label above ("Uploading… 64%"). Superhuman shows a branded loading screen (the S logo with a subtle pulse animation) only on initial app launch — subsequent navigations are instant due to aggressive caching.

**Key decisions:**
Linear and Superhuman's commitment to optimistic updates is a **product philosophy** — they build their entire sync engine around the assumption that writes will succeed. This requires robust conflict resolution and offline queuing. Stripe's skeleton screens match exact content dimensions (not generic gray boxes) because they have predictable page layouts. The critical rule: **never show a spinner for something that takes <300ms**. The appearance and disappearance of a spinner in under 300ms is more jarring than a slight delay. Apple.com uses scroll-linked animations that are, in effect, progress indicators — the page itself reveals content as you scroll, so loading and discovery merge.

**Anti-pattern:**
A full-screen spinner overlay that blocks all interaction. Showing a loading state for actions that should be optimistic (toggling a checkbox, starring an item). Indeterminate progress bars for operations where progress is knowable (file uploads, multi-step processes). Skeleton screens that don't match the actual content layout — causing a jarring "pop" when real content loads. Loading states that don't have a timeout or error fallback, leaving users staring at a spinner forever.

---

### 14. Settings / Preferences

**Best exemplars:** Things 3, Raycast, Bear, 1Password, Obsidian

**The pattern:**
Settings use a **two-panel layout**: a left sidebar (200–240px) listing setting categories, and a right content panel showing the selected category's options. Raycast's settings window is the exemplar: left sidebar has category icons (20px) + labels (14px), the active category is highlighted with a background fill. The right panel is a vertically scrolling list of option groups. Each group has a section header (13–14px semibold, uppercase or not, with a dividing line below) and individual settings rows. Each row is 44–52px tall and follows one of these layouts: **Toggle:** Label (14px) left-aligned + description (12px, muted) below it, NSSwitch/toggle right-aligned. **Selection:** Label left + segmented control or dropdown right. **Input:** Label above + text field below (full-width of the right panel). **Shortcut:** Label left + key recorder right (a field that captures the next keypress). Bear and Things 3 (on macOS) use the native `NSToolbar` tab-style settings (General, Editor, Themes, etc.) at the top of a centered fixed-width window (500–600px wide), which is the Apple HIG standard. 1Password uses a two-panel layout with categories like Security, Watchtower, Vaults, and Accounts. Obsidian has the richest settings (plugin ecosystem) — it uses a left sidebar with a search field at the top that filters setting categories AND individual setting names, which is essential when there are hundreds of options.

**Key decisions:**
Obsidian's **searchable settings** are critical for complex apps — without search, users can't find options buried 3 levels deep. Raycast organizes settings by feature (Extensions, Clipboard History, Window Management), not by type (Appearance, Behavior, Advanced) — this is more intuitive because users think "I want to configure clipboard" not "I want a behavioral setting." Bear provides a live preview of typography and theme settings — when you select a font or theme, the note behind the settings window updates in real-time. 1Password separates security settings with a warning banner ("Changes here affect your account security") to add appropriate friction. The critical decision: **save settings immediately on change** (Raycast, Bear — every toggle takes effect instantly) or **require an explicit save action** (some web apps show a "Save" button). Native apps should always save immediately. Web apps may batch saves but should auto-save on focus loss.

**Anti-pattern:**
A single scrolling page of every setting with no categorization. Settings that require an app restart to take effect without telling the user. Toggle switches with no description of what they control. Nested settings more than 2 levels deep without breadcrumb navigation. "Advanced" sections that hide commonly-needed options. Settings that can't be searched in apps with more than 30 options.

---

### 15. Notification & Alert Design

**Best exemplars:** Flighty, Slack, CARROT Weather, Duolingo, Revolut

**The pattern:**
Three notification contexts: **push notifications**, **in-app banners/toasts**, and **inline alerts**. Push notifications: Flighty is the gold standard — notifications are hyper-specific and timely: "Gate changed to B14" (not "Your flight has an update"), "Now boarding Group 3" (not "Boarding has started"), "Baggage on Carousel 4" (not "You've arrived"). Each notification has exactly the information you need to act, with no "tap to learn more" indirection. CARROT Weather sends a rain alert 15 minutes before rain starts at your exact location with a snarky personality line — timing + location precision + personality. In-app toasts: appear at the top or bottom of the viewport, 48–56px tall, `border-radius: 8–12px`, with a left-aligned icon (20px — checkmark for success in green, exclamation for warning in amber, X for error in red), message text (14px medium), and an optional action button ("Undo") right-aligned. Toasts auto-dismiss after 4–6 seconds with a fade-out over 200ms. They stack if multiple appear (newest on top, each offset 8px). Slack's in-app notification is a purple banner at the top of a channel: "X new messages since Y" — clicking it scrolls to the unread boundary. Revolut's transaction notifications include the merchant name, amount, and a merchant category icon — dense and scannable. Inline alerts (within page content): use a colored left border (4px) with a tinted background — info: blue (`#EBF5FF`), success: green (`#ECFDF5`), warning: amber (`#FFFBEB`), error: red (`#FEF2F2`) — with a matching icon, bold title, and body text.

**Key decisions:**
Flighty's team writes every notification string by hand — they don't auto-generate from data. The copy is optimized for glanceability at lock-screen font size. Duolingo uses notifications as a **retention mechanism** — the owl mascot's push notifications escalate in urgency and guilt ("These reminders don't seem to be working…"), which is controversial but has data-proven retention impact. Slack differentiates notification urgency: `@here` creates a more prominent alert than a regular message. CARROT Weather uses humor and personality in notifications, which increases open rates but only works when the brand supports it. The critical decision: **when to interrupt the user**. The hierarchy is: badge (lowest interruption) → banner → sound → vibration (highest). Most notifications should be badges only. Sound and vibration are reserved for truly urgent events (Flighty: gate changes. Revolut: transactions over a user-set threshold).

**Anti-pattern:**
Push notifications that say "You have a new update! Tap to see." without any useful content. Sending more than 2–3 push notifications per day for non-messaging apps. In-app toasts that cover important UI elements (navigation, action buttons). Error alerts that use technical language ("Error 429: Rate limit exceeded" instead of "Too many requests — try again in a minute"). Non-dismissible banners that persist after the user has acknowledged them. Using red for informational alerts that aren't errors.
