## Design Anti-Patterns

The fastest way to improve design quality is to stop doing things that actively hurt it. These ten anti-patterns are endemic in modern product design — each one is a trap that feels reasonable in the moment and costs you users over time. Study what great apps do differently.

---

### 1. The Linear Clone

**The trap:** Linear's aesthetic is genuinely excellent, so it gets copied wholesale. Dark background, gradient mesh hero, ⌘K command palette, monospace accent font, "Built for speed" headline. The irony: copying a brand built on craft is the least crafty thing you can do. The website [linears.art](https://linears.art) catalogs hundreds of identical SaaS landing pages to prove the point.

**What it looks like:** Your marketing site is interchangeable with 30 competitors. You picked Inter or Satoshi. Your hero gradient is purple-to-blue. Your feature grid uses the same icon style. You have a "Loved by engineers at" logo bar. Nobody can remember which product is yours.

**Who does it right:** **Stripe** reinvented its visual identity three times — mesh gradients, then the cosmic globe, then crystalline 3D — always leading rather than following. **CARROT Weather** went the opposite direction entirely: a sarcastic personality and retro aesthetic that makes it unforgettable. **Wise** chose stark, almost aggressive green-and-white simplicity while every other fintech chased "premium dark mode." The lesson: identity comes from a design *thesis*, not a design *reference*.

**The fix:** Delete your competitor mood board. Start from your product's *actual* personality. If you can swap your logo onto a competitor's site and nobody notices, you have a branding problem, not a design system.

---

### 2. Electron Tax

**The trap:** "Ship once, run everywhere" sounds responsible. Electron and web wrappers promise cross-platform coverage with one codebase and a web-skilled team. But users judge quality subconsciously by *feel* — scroll momentum, input latency, animation frame rate, memory footprint. The 1Password v8 migration from native to Electron triggered one of the sharpest user revolts in productivity software history. Users couldn't always articulate *what* changed, only that the app felt worse.

**What it looks like:** 200MB+ install size for a text editor. Visible lag between keystroke and character render. Scroll that feels like dragging through mud. The app appears in Activity Monitor eating 800MB of RAM while idle. Fans spin when the window is in the background. Native OS features (Services menu, keyboard shortcuts, drag-and-drop) work inconsistently or not at all.

**Who does it right:** **Things 3** is native on every Apple platform and it *shows* — every interaction has zero-latency response and physics-based animation that feels like moving real objects. **Raycast** chose native Swift for a launcher that responds in single-digit milliseconds because at that interaction frequency, Electron's overhead would be unforgivable. **Halide** is native Metal-accelerated because camera software can't afford dropped frames. Even **Figma**, a browser-based tool, invested years in a custom C++/WebGL/WASM rendering engine precisely *because* the default web platform wasn't fast enough.

**The fix:** Match your technology to your interaction frequency. A tool opened 50 times a day (launcher, notes, camera) *must* feel native. If you choose Electron, budget 30% of engineering time for performance optimization or accept that your ceiling is "good enough" rather than "delightful."

---

### 3. Dashboard Syndrome

**The trap:** Stakeholders request "a dashboard" because dashboards feel productive. The design team obliges by cramming charts, KPIs, tables, status cards, and activity feeds onto one screen. The assumption is that users want an "overview" — but most users want to do one specific thing and leave. The resulting screen is so dense that nothing is actually visible.

**What it looks like:** Eight cards of equal visual weight. Metrics with no context ("Users: 14,302" — is that good?). Charts that haven't been looked at since they were built. A layout that requires scrolling to see everything but has no scroll hierarchy. Every user segment sees the same data regardless of what they actually need.

**Who does it right:** **Bloomberg Terminal** is genuinely dense — but *intentionally* so, with decades of information hierarchy refinement where every pixel is earned by trader demand. That density is a feature for professionals who need 30 data points simultaneously. **Flighty** shows a single flight's status with radical focus — departure, arrival, delay, gate — and buries historical data behind intentional navigation. **Linear** replaces the dashboard entirely with contextual views: *your* issues, *your* team's cycle, *this* project's progress. The information finds you.

**The fix:** Ask "what is the *one* decision this screen helps someone make?" If the answer is "well, it depends on the user," you need multiple focused views, not one kitchen-sink dashboard. Density is only a virtue when every element has been *individually justified*.

---

### 4. Onboarding Theater

**The trap:** The product is complex, so the team builds a 12-step guided tour with coach marks, tooltip sequences, and a "Getting Started" checklist. Completion rates are abysmal (typically under 20%), but the team blames users rather than the approach. The deeper problem: onboarding theater substitutes *explaining* the product for *simplifying* the product.

**What it looks like:** A modal appears on first launch with a cartoon mascot. Five tooltip bubbles point to UI elements with text like "This is your sidebar." A progress bar says "3 of 8 steps complete." Users click "Skip" or "Next" without reading. Three days later they still can't find the feature that was "explained" on step 6.

**Who does it right:** **Duolingo** drops you into a lesson within 30 seconds — you're *doing* the thing before anyone explains it. The app teaches by making the correct action obvious, not by narrating the interface. **Notion** uses progressive disclosure: start with a nearly empty page and one clear action (type something), then reveal templates, databases, and complexity only as the user's sophistication grows. **Superhuman** took the radical approach of live human onboarding, because their product *is* genuinely complex enough to warrant it — but they made that a feature ("concierge setup"), not an apology.

**The fix:** Replace every tooltip with a question: "Can I make this obvious enough that it doesn't need explanation?" Use empty states as onboarding — a blank page with a single compelling prompt teaches more than a 12-step tour. If your product needs a guided tour to be usable, your product needs redesigning.

---

### 5. The Flat White

**The trap:** "Clean design" becomes a religion. Padding increases. Elements float in whitespace. Everything is equidistant from everything else. The page feels "modern" and "minimal" in the Figma file, but in production, users can't parse the hierarchy because there *is* no hierarchy. Whitespace has become decorative rather than structural.

**What it looks like:** A settings page where 12 options are spaced identically with no grouping. A card layout where the gap between cards equals the gap between card title and card body, making it ambiguous what belongs to what. A landing page that requires four full scrolls of padding-heavy content to communicate what one dense page could. Forms where labels float so far from inputs that the eye loses the connection.

**Who does it right:** **Aesop's** website uses enormous whitespace — but it's *doing something*. The space forces you to focus on one product at a time, reinforcing the brand's philosophy of intentional simplicity. Every margin is a design decision, not a default. **iA Writer** is the most minimal writing app on the market, but its minimalism is *functional*: the typography, line height, and margins are calibrated to optimize reading comfort, not to look good in a screenshot. **GOV.UK** uses tight spacing and clear grouping because their users need to complete tasks, not admire layouts — and it's more beautiful for it.

**The fix:** Whitespace must *do work*. It groups related elements, separates unrelated ones, and creates a reading rhythm. If you can't articulate what a specific margin accomplishes, it's not "clean" — it's "empty." Test with the squint test: blur your eyes and see if the page's hierarchy is still legible.

---

### 6. Animation Tourism

**The trap:** A designer discovers Framer Motion or SwiftUI animations and adds spring physics to everything. Cards bounce on hover. Pages slide in from creative directions. Skeleton loaders pulse rhythmically. Confetti explodes on task completion. Each animation was individually "delightful" in review but collectively they make the app feel like a theme park — exhausting rather than pleasurable, and slow rather than responsive.

**What it looks like:** A 400ms page transition that fires on every navigation (adding 5+ seconds of dead time per session). Hover states that animate properties users aren't looking at. Loading skeletons that are more visually complex than the content they replace. A microinteraction library with 40 animations, none of which communicate state changes. Users turning on "Reduce Motion" not because of accessibility needs but because your app is annoying.

**Who does it right:** **Things 3** is the gold standard — every animation communicates hierarchy. Drag a task and the list *physically parts* to show where it will land. Complete a task and it collapses with a timing curve that gives your brain closure. No animation exists for decoration. **Linear** uses motion to show spatial relationships: issues slide to reveal context panels, maintaining the user's mental model of where things "live." **Flighty** animates the flight path arc not for whimsy but to communicate real-time positional data that would be illegible as a static element.

**The fix:** For every animation, answer: "What does this communicate that the user couldn't understand without it?" If the answer is "delight," cut it. Motion should reduce cognitive load — revealing hierarchy, showing causation, maintaining spatial context — or it should not exist. Budget your users' attention the way you budget your startup's money: reluctantly.

---

### 7. The Feature Graveyard

**The trap:** Every quarter ships new features. No quarter removes old ones. Settings screens grow a new toggle every sprint. The navigation adds another tab. The app that was "simple and focused" at v1 is a sprawling labyrinth by v4. Nobody on the team can explain what half the settings do, but removing anything risks a support ticket from the one power user who depends on it.

**What it looks like:** A Settings screen with 60+ toggles, most at their defaults. A hamburger menu with 15 items, 4 of which go to screens with overlapping functionality. Three different ways to accomplish the same task, each added by a different team in a different quarter. Spotify's recent UI criticism — where the home screen serves podcasts, audiobooks, live events, and music with equal prominence — is a textbook case: every addition was individually justified, but the aggregate is incoherent.

**Who does it right:** **Bear** has maintained discipline for a decade. It's a notes app that writes, syncs, and organizes with tags. Period. Features are proposed, prototyped, and *rejected* at a rate that would horrify most product teams. **iA Writer** has famously resisted feature requests for years — no font choices, no themes, no plug-in ecosystem — because every addition would dilute the core thesis that the tool should disappear. **Raycast** scales through its extension ecosystem, keeping the core launcher surgically simple while letting power users build complexity *outside* the main interface.

**The fix:** Adopt a "one in, one out" policy. Every new feature proposal must identify what it replaces or what existing surface area it subsumes. Run a quarterly "Settings Audit" — any toggle that 95%+ of users leave at default is a candidate for removal or promotion to an opinionated default. Simplicity is not a v1 luxury; it's an ongoing engineering discipline.

---

### 8. Accessibility Afterthought

**The trap:** Accessibility is treated as a compliance checkbox — a legal obligation addressed in a sprint before launch. A contractor runs an axe scan, the team fixes color contrast and adds alt tags, and everyone moves on. The result is an app that is technically compliant and practically hostile: screen readers encounter unlabeled interactive elements, keyboard navigation is an afterthought, and touch targets are too small for anyone with motor impairments.

**What it looks like:** A "fully accessible" app where Tab order is nonsensical. Custom components that look like buttons but aren't announced as buttons. Color contrast that passes WCAG AA on the brand's teal-on-white but fails for every other state (disabled, hover, active). Focus indicators removed because they were "ugly." Accessibility documentation that exists but hasn't been updated since the initial audit.

**Who does it right:** **GOV.UK** proved the definitive case: designing for accessibility doesn't compromise the experience — it *improves* it. Their design system is used by millions of people with varying abilities, devices, and connectivity. The result is the clearest, fastest, most usable government website in the world, *for everyone*. Clear labels, logical flow, and plain language help power users as much as they help screen reader users. **Stripe's** documentation achieves similar results: semantic HTML, logical heading structure, and high-contrast design that happens to be gorgeous.

**The fix:** Accessibility is a *design quality indicator*, not a compliance task. Integrate it at the design phase: every component gets keyboard interaction designed alongside pointer interaction. Every color choice is validated for contrast *before* it enters the design system. Test with screen readers monthly, not annually. The best accessibility work is invisible — it's just good design that works for everyone.

---

### 9. The Frankenstein Theme

**The trap:** Dark mode is a checkbox feature. The team adds `@media (prefers-color-scheme: dark)`, inverts backgrounds, and calls it done. The result is an uncanny valley: light-mode shadows that become glowing borders, colors that were calibrated for white backgrounds now floating on dark surfaces looking washed out, and images with white backgrounds that burn holes in the dark UI. Dark mode was treated as a CSS transformation rather than a designed experience.

**What it looks like:** White-bordered images floating in dark UI. Shadows that glow instead of recede. Brand colors that look muddy or neon against dark backgrounds. Depth cues that are inverted — elements that should feel elevated now feel sunken. Text that was comfortably readable on white backgrounds becoming eye-straining on dark ones because the weight and opacity weren't adjusted.

**Who does it right:** **Darkroom** is dark-only, and that's the point — photo editing requires a neutral dark surround so your eyes calibrate to the image, not the chrome. The entire interface is designed around this single truth. **Linear** designed its dark mode as the *primary* experience, with light mode as the variant, ensuring shadows, borders, and color relationships were built for dark surfaces first. **Craft** maintains two fully art-directed themes where every color, shadow, and surface material is independently tuned — neither is a derivative of the other.

**The fix:** Design dark mode as a *parallel product*, not a filter. Create a separate color palette — not inverted values, but colors specifically chosen for dark surfaces. Re-evaluate every shadow, border, and elevation. Reduce text font weight slightly (light text on dark backgrounds appears heavier). Test with real content, real images, and real usage sessions longer than 5 minutes. If you can't resource a true dark mode, ship a great light mode instead of a broken dark one.

---

### 10. Mobile Desktop

**The trap:** The desktop app exists. Mobile needs to ship. The team takes the desktop layout and makes it "responsive" — sidebars collapse into hamburger menus, tables become horizontally scrollable cards, and multi-panel layouts stack vertically. The result technically works on a phone but ignores everything about how people actually hold and use mobile devices: one-handed, in motion, glancing for 5 seconds between other tasks.

**What it looks like:** Primary actions pinned to the top of the screen, unreachable by thumb. Navigation buried in a hamburger menu in the top-left corner — the hardest pixel to reach on a phone held in the right hand. Desktop-density text that requires pinching to read. Hover-dependent interactions (tooltips, dropdown previews) that have no mobile equivalent. A settings screen that scrolls for 15 screens because every desktop option was ported wholesale.

**Who does it right:** **Halide** redesigned camera controls for one-handed use — the critical exposure and focus controls are in the thumb zone, with a gesture system built around how people actually grip a phone while taking photos. It's not a "mobile version" of a camera app; it's a *phone-native* camera. **TikTok** built its entire interaction model around the thumb: swipe to navigate, tap to interact, hold to inspect. There is no desktop mental model being translated. **Pinterest** rethought its grid for mobile — the masonry layout works *better* on a narrow screen, and save/share actions are positioned for thumb reach. **Wise** redesigned money transfers for mobile-first, putting the amount input (the most common action) front and center with a numpad, rather than porting the desktop's form-heavy flow.

**The fix:** Design mobile-first or mobile-native — never mobile-adapted. Map the thumb zone (the arc your thumb draws while holding the phone) and place primary actions there. Audit every interaction for "glanceability" — can the user get value in 3 seconds? Kill horizontal scrolling, reduce text density by 40%, and accept that mobile isn't a small desktop. It's a different device used by a different person in a different context.
