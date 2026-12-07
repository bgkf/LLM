# Signs of slop in SwiftUI

Check the screenshot and the view code against every section. Each line is a sign → its fix. In the audit, list each sign you find with its location: what it is on screen, plus `File.swift:line`.

## Surfaces and color
- Purple-to-blue or violet-to-pink gradients on backgrounds or cards → one neutral surface, with the accent only where it means something
- Gradient text (`.foregroundStyle(LinearGradient…)` on `Text`) → `.primary`
- Colored glow shadows (`.shadow(color: .purple…)`, `.blur` halos) → remove; show depth with surface steps and hairlines
- Blurred blobs or radial washes behind content → remove
- Neon or saturated borders → a hairline at 6–10% of the primary text color
- `.ultraThinMaterial` or custom glass on content cards, with a white inner highlight → a plain card surface with a hairline
- Many ad-hoc grays (`Color.gray.opacity(0.4)`, `.opacity(0.7)` on text) → `.primary`, `.secondary`, `.tertiary`
- Accent on everything (icons, borders, headers, buttons) → one accent, used once or twice per screen
- Hard-coded `.white` or `.black` surfaces or text → semantic colors; check dark mode

## Type
- `.bold()`, `.heavy` or `.black` headings → `.regular` to `.semibold`, with hierarchy from size and style
- Fixed sizes (`.font(.system(size: 34))`) → text styles, so Dynamic Type works
- `.textCase(.uppercase)` with `.tracking(2)` on custom labels → sentence case, tracking 0
- Too many sizes and weights on one screen → 3–4 text styles, 2 weights
- Numbers in mixed formats, or jiggling as they change → one `FormatStyle` and `.monospacedDigit()`
- Negative tracking on small text → 0
- `.italic()` for emphasis → a foreground style or weight instead

## Icons
- Emoji in `Text` used as icons, bullets, or status → SF Symbols, or nothing
- Emoji inside pills or counts → a plain number
- Symbols in mixed sizes, weights, colors, or rendering modes → one scale, one mode, the text role's color
- Icons misaligned down a list → `Label`, or a fixed-width icon frame
- `sparkles` or `wand.and.stars` for anything AI → remove, or a plain symbol only where it explains something

## Spacing
- Arbitrary values (`.padding(13)`, `spacing: 7`) → steps on the 4pt grid
- Rows with uneven heights or spacing → one row height, one spacing value
- Groups as close to their neighbors as to their own items → tighter inside a group, looser between groups
- Uneven padding across sibling cards → one padding value
- A big gap above a section and a cramped one below → an even rhythm
- `Spacer()` creating dead bands, or content capped narrow on iPad or Mac → fill the space with real proportions

## Copy
- Greeting headlines ("Welcome back, Alex! 👋") → the screen or period as the title
- Exclamation marks → plain statements
- Changes with no reference ("+12%") → add the comparison period
- Wordy placeholders and prompts → short labels ("Search")
- Hype vocabulary → say what the thing does
- Trailing periods on labels and buttons → none
- Obviously fake data ("John Doe", "Item 1", 1,234,567) → plausible values in previews and mocks
- Unsourced claims (user counts, ratings, "trusted by") → confirm with the user, or remove

## Components
- `Capsule()` or full pills on everything → radius scaled to size, with nested-radius math
- Glowing pills for counts, plans, or status → quiet `.secondary` monospaced text, or a keycap
- Badges like PRO, New, or Beta with emoji → remove, or one quiet text badge
- Charts in rainbow or many shades of the accent → neutral steps, with the accent on one series
- A sparkline on every stat tile → the label, figure and comparison
- Identical cards in a grid → one main element, compact secondary ones, varied sizes
- `.buttonStyle` everywhere replaced with custom gradient buttons → system `.borderedProminent` or `.bordered`, tinted
- A custom control that duplicates a system one (toggle, picker, segmented control) → the system control

## Visuals
- Decorative 3D blobs, orbs, or mascots → remove; show real content
- Stock AI imagery (robots, brains, circuits) → remove, or show what the AI produces
- Text baked into images → real `Text`
- An illustration on every screen → one visual where it helps, usually an empty state or onboarding

## Motion
- Pulsing or `.repeatForever` on things that aren't live → static
- Looping `symbolEffect(.pulse / .variableColor)` → only for genuinely live state
- `.spring(bounce: …)` or `.bouncy` on simple UI → `.smooth`, `.snappy`, or `.easeOut`
- Cards scaling up on hover → a surface change on hover, a slight scale-down on press
- Elements flying in from different directions → one short fade-and-rise with a small stagger
- No check of Reduce Motion → use opacity changes instead of movement when it's on

## Platform
- Custom navigation bars or tab bars replacing the system ones → the system bars, configured
- Tap targets under 44×44 on iOS → enlarge with `.contentShape` or a frame
- Broken in dark mode, or at the largest Dynamic Type → fix with semantic colors, text styles, and layouts that wrap
- Missing accessibility labels on icon-only buttons → `.accessibilityLabel`

## Template look
- Default gray, SF Pro, and a blue button on a product with a clear world → tint toward that world and take the accent from it
- A headline or empty-state copy that would fit another app → use this product's own nouns
- An empty-state image that is a generic picture → a symbol or object from the product's world
- Every app of yours sharing one layout, type, and palette → let each product's direction decide

---
Adapted from unslop by Damir Sokolovsky (github.com/heydamir/unslop), CC BY 4.0. Changes: translated to SwiftUI, platform signs added, landing-page and RTL sections removed.
