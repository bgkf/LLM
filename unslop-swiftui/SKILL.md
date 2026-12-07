---
name: unslop-swiftui
description: Review and fix a SwiftUI screen that looks generic or AI-generated. Audit a screenshot against known signs, agree on a direction, then fix it in nine ordered passes. Use after a screen builds, or when asked to unslop, polish, or review the look of a SwiftUI view.
---

# Unslop a SwiftUI screen

Run this on a screen that already builds. Keep the app's chrome quiet and put the richness into one or two moments from the product's own content: a figure, a chart, a rendered object.

**Target values** come from the SwiftUI UI defaults rule (`~/.claude/rules/swiftui-ui.md`, or the project's `.claude/rules/`). It loads automatically when you open Swift files. If it isn't in context, read it. A project's own design system takes priority over it, and Apple's HIG takes priority over both.

**Reviewer agent:** if the `unslop-swift-reviewer` agent is installed, hand steps 1–4 to it in `audit` mode and step 7 to it in `verify` mode. Then present its audit and direction at the gate (step 5) and apply the passes yourself. The agent never edits, and checking the result with fresh context keeps the work from grading itself. Without the agent, do every step here.

## 1. Look at the screen

Find the view files that render the screen and get screenshots. You can't judge spacing or hierarchy from code alone.

**iOS (Simulator):**
```sh
mkdir -p /tmp/unslop
xcrun simctl list devices booted            # boot one if none: xcrun simctl boot "<device>"
xcodebuild -scheme <Scheme> -destination 'platform=iOS Simulator,name=<device>' -derivedDataPath /tmp/unslop/build build
xcrun simctl install booted /tmp/unslop/build/Build/Products/Debug-iphonesimulator/<App>.app
xcrun simctl launch booted <bundle-id>
xcrun simctl io booted screenshot /tmp/unslop/before-light.png
xcrun simctl ui booted appearance dark   && xcrun simctl io booted screenshot /tmp/unslop/before-dark.png
xcrun simctl ui booted content_size accessibility-extra-large && xcrun simctl io booted screenshot /tmp/unslop/before-ax.png
```
Note the simulator's appearance and content size before you start, and restore them when you finish.

If the screen isn't the first one the app shows, ask the user how to reach it: a launch argument, a deep link, or "navigate there and tell me when ready." Don't guess at taps.

**macOS:** ask the user for a window screenshot (⌘⇧4, then Space, then click the window) and its path. Ask for one in dark mode too.

Open each screenshot with Read. If no screenshot is possible, say so and audit from code only, noting in the report that layout and spacing weren't checked visually.

## 2. Audit

Go through `references/signs.md` and list every sign you find, one line each, with its location: what it is on screen, plus `File.swift:line`.

## 3. Decide how much to change

- **Heavy:** many signs, or a template look. Run the full process.
- **Light (polish mode):** fix only what the audit found. Keep the existing palette, type, layout and visuals, and don't invent a new direction. Put bigger ideas in the report as suggestions.
- **None:** the screen is good. Say so plainly and suggest at most two or three small refinements.

## 4. Direction

Write five short lines, derived from the product rather than from trends:
- **Product:** one plain sentence on what it does and for whom.
- **Character:** two or three concrete adjectives. Banned: clean, modern, sleek, minimal, premium.
- **World:** the place or material the product belongs to. This sets the neutral tint, the accent and any visual.
- **Moments:** one or two places for rich color or material, chosen from what the screen shows.
- **Signature:** one small, consistent detail only this product would have.

Keep an existing real brand (logo, color, typeface) and build around it. Gradients, sparkles and glow don't count as brand unless the user says so.

## 5. Gate: stop here

Show the audit, the mode and the direction, then wait for the user's answer before editing. Use AskUserQuestion if it's available; otherwise ask in plain text and stop. Skip the gate only if the user already said to proceed. Any claim on screen that you can't verify (counts, ratings, "trusted by") needs the user's confirmation, or it gets removed.

## 6. Fix in nine passes, in this order

The order matters: copy comes before type and layout because headline length drives size, and visuals and motion come last.

1. **Spacing:** put values on the 4pt grid, make equal things equal, show grouping through proximity, align icons, labels and numbers in columns, and replace one-off values.
2. **Color:** use semantic colors or one tinted ramp, three text roles and one accent. Remove gradients, glows, blobs and neon borders. Use hairlines at about 8%. Check both light and dark.
3. **Icons:** use SF Symbols only, with one scale and rendering mode, colored by text role. Use fixed icon columns and remove decoration.
4. **Copy:** headlines say what the screen is, using facts already present. No exclamation marks, greetings or hype. Changes state their comparison. Mock data looks real.
5. **Type:** use text styles for Dynamic Type, weights from regular to semibold, and sentence case. No custom uppercase with tracking. Use `.monospacedDigit()` and one number format.
6. **Layout:** keep the sections and their order, and fix alignment and proportions. One primary action. Use system navigation. No dead bands or narrow columns on iPad and Mac. Make sure it reflows at the largest Dynamic Type.
7. **Details:** nest radii (inner = outer − padding, minimum 4) with continuous corners. Make counts quiet text, not pills. Charts get a muted grid with the accent on one series. Stat tiles show label, figure and comparison. Vary card sizes. Selection is a surface step plus a hairline. Use `ContentUnavailableView` for empty states.
8. **Visuals:** remove filler. Apps rarely need images, so use real content and well-drawn charts. Generate images only for onboarding, empty states or marketing, and only on request. Without an image tool, leave a correctly sized placeholder and put the prompt in the report.
9. **Motion:** remove looping, pulsing and bouncy motion. Use one curve family and a few durations. Press feedback is a scale-down or a surface change. Respect Reduce Motion.

## 7. Check

Rebuild, take the same screenshots as `after-*.png`, and compare them with the before set. Confirm:
- every pass follows the direction, and nothing from the audit is left
- spacing is on the scale, and icons, labels and numbers align in columns
- one accent, three text roles, no gradients, glows, emoji or mixed symbol styles
- type weights, casing and number formats are right
- radii nest, and selection and empty states are clear
- it works in dark mode, at the largest Dynamic Type, and with Reduce Motion on
- icon-only buttons have accessibility labels
- **Template check:** swap in another app's name. If the screen still fits, push the direction harder in the copy, the moment and the signature.

## 8. Report

- The direction (five lines) and the mode.
- A few lines per pass on what changed.
- Anything changed beyond the audit, flagged as such.
- Unverified claims removed or awaiting confirmation.
- Before and after screenshot paths.
- Any image prompt written.
- What to test: light and dark mode, the largest Dynamic Type, Reduce Motion, VoiceOver on changed controls, and the screens that share the edited components.

---
Adapted from unslop by Damir Sokolovsky (github.com/heydamir/unslop), CC BY 4.0. Changes: rewritten for SwiftUI and the iOS Simulator; web, landing-page, RTL and story-video material removed.
