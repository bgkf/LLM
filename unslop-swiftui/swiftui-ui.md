---
paths:
  - "**/*.swift"
---

# SwiftUI UI defaults

Apply these when writing or changing SwiftUI views. Apple's platform conventions (HIG, system controls, Dynamic Type, accessibility) take priority over this file, and a project's own design system takes priority over these defaults.

## Rules
- No emoji as icons, decoration, or status. Use SF Symbols.
- One accent color (asset catalog `AccentColor`, applied with `.tint`). Use it for the primary action, the selection, or the one key number, and keep it to a few percent of the screen.
- No hue gradients, gradient text, colored glows or shadows, blurred blobs, or neon borders. A gradient is allowed only as a subtle tone shift within one neutral color.
- No custom glass or material on content cards. Materials belong to the system's bars, toolbars and sheets.
- Use sentence case everywhere. No exclamation marks, greeting headlines, hype words ("AI-powered", "seamless", "supercharge"), or trailing periods on labels and buttons.
- Every change states what it's compared to ("+12% vs last month"). Preview and mock data should look real, never "Lorem" or "Item 1".
- One primary action per screen, and at most one secondary action.
- No looping or pulsing motion on content that isn't live. No bouncy springs on simple UI.

## Spacing (pt)
- Use the 4pt grid: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64. A 2pt step is fine inside small controls.
- Related items 4–8, groups 12–24, sections 32–48.
- Screen edges: the system default on iPhone (`.padding()`), 20–24 for content on iPad and macOS.
- Equal things are equal: rows share one height and spacing, and sibling cards share one padding.
- Space inside a group is tighter than space between groups.
- Touch targets are at least 44×44 on iOS. On macOS, rows are 28–32 (compact) or 36 (default).
- Don't squeeze iPad or macOS content into a narrow column. For a sidebar, use `NavigationSplitView` with `navigationSplitViewColumnWidth(min: 200, ideal: 240, max: 300)`.

## Color
- Default to semantic system colors, such as `Color(.systemBackground)`, `.secondarySystemBackground` and `.tertiarySystemBackground` on iOS, or `Color(nsColor: .windowBackgroundColor)` and `.controlBackgroundColor` on macOS. They handle dark mode and Increase Contrast.
- Use three text roles: `.foregroundStyle(.primary)`, `.secondary`, and `.tertiary` (meta and captions only). Don't add extra grays.
- Use a custom palette only when the product has a "world" worth tinting toward. Define it in the asset catalog with light, dark and high-contrast variants: 4 surfaces (deepest, page, card, raised), a hairline, and 3 text roles. The hairline is the primary text color at 8% opacity.
- With no brand color, take the accent from the product's world: amber or coral for warm, cobalt or teal for cool, moss or sage for natural. Avoid purple-blue unless the brand is purple. Text on the accent needs a contrast ratio of at least 4.5:1.
- Use `.green` and `.red` only to mean positive and negative, never as decoration.
- Never hard-code `.white` or `.black` for surfaces or text, because it breaks dark mode.

## Type
- Use the system font through text styles (`.largeTitle` … `.caption2`) so Dynamic Type works. Don't set fixed point sizes. For custom fonts, use `Font.custom(_:size:relativeTo:)`. Use `.fontDesign(.rounded)` or `.serif` only if the product's character calls for it.
- In your own text, use weights `.regular`, `.medium` and `.semibold`. No `.bold`, `.heavy` or `.black`. Leave navigation titles as the system draws them.
- Build hierarchy from size and foreground style, not weight.
- Add at most one partner face: `.monospaced()` for figures, or one display font for large titles.
- No custom uppercase labels with wide letter spacing. Leave system list section headers styled the way the system styles them.
- Use `.monospacedDigit()` on numbers that line up in columns or change, and keep one number format per screen (`.formatted()` / `FormatStyle`).
- No italics for emphasis. Keep letter spacing at 0 below about 16pt, and tighten it slightly only for large display text.

## Shape and depth
- Use `RoundedRectangle(cornerRadius:, style: .continuous)`.
- Corner radii: keycap or tag 4–6, row, field or button 8–10, card 12–16, panel or sheet 14–20.
- Nested shapes: inner radius = outer radius − padding, minimum 4. For example, a card with a 16pt radius and 8pt padding gets 8pt inner radii.
- Light mode shadows: `.shadow(color: .black.opacity(0.05), radius: 1, y: 1)` for small elements, `.shadow(color: .black.opacity(0.06), radius: 12, y: 8)` for floating ones. In dark mode, use surface steps and a hairline instead of shadows.
- For hairlines, use `Divider()` or `.strokeBorder(.primary.opacity(0.08), lineWidth: 1)`.

## Icons
- Use SF Symbols with one rendering mode per context (`.monochrome` or `.hierarchical`) and one scale. Icons take the color of their text role.
- In lists, use `Label`. In custom rows, give the icon a fixed-width frame so labels share one start line.
- Remove icons that add nothing. Avoid `sparkles` and `wand.and.stars` as shorthand for AI.

## Charts (Swift Charts)
- Draw series in neutral colors and put the accent on the one series or point that matters. Use multiple hues only when series must be told apart.
- Keep gridlines and axis labels muted. No rainbow colors, glows, or uppercase axis labels.
- Use lines for trends, bars for comparisons, a ranked list for shares, and `ProgressView` or `Gauge` for a single goal.
- Stat tiles hold a label, the figure and its comparison. No decorative sparklines.

## Motion
- Use one curve family: `.smooth` or `.snappy` with no bounce, or `.easeOut`.
- Durations: press and toggle 0.12–0.18s, menus and popovers 0.16–0.22s, entrances and layout changes 0.3–0.5s. Stagger items by 0.04–0.06s, for at most 6 items.
- Press feedback is a 0.97–0.98 scale or a surface change. Cards don't scale on hover.
- No `.repeatForever` or looping `symbolEffect` on content that isn't live.
- Check `@Environment(\.accessibilityReduceMotion)` and use opacity changes instead of movement when it's on.

## States
- Empty states: `ContentUnavailableView` with a plain title and one action.
- Selected or active items: a small surface step plus a hairline, not a glow.
- Keyboard focus must be visible on macOS and iPad.

---
