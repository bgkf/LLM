# SwiftUI UI defaults + unslop-swiftui

Two parts: a rule that sets UI defaults while you write SwiftUI, and a skill that reviews and fixes a screen once it builds.

## Files and locations

| Part | File | Lives in |
|---|---|---|
| Defaults rule | `swiftui-ui.md` | `~/.claude/rules/` (all projects) or `<project>/.claude/rules/` (one project) |
| Review skill | `unslop-swiftui/SKILL.md`, `unslop-swiftui/references/signs.md` | `~/.claude/skills/unslop-swiftui/` |

## Defaults rule

- Loads automatically when Claude reads or edits a `.swift` file (`paths: "**/*.swift"`).
- Sets spacing, color, type, radius, icon, chart and motion defaults in SwiftUI terms.
- Precedence: Apple HIG > the project's design system > this rule.
- To confirm it loaded, open a Swift file in Claude Code and run `/memory`.

## Review skill

- Use it on a screen that builds: "unslop this view" or "review the look of `SettingsView`".
- Steps: screenshots (light, dark, largest Dynamic Type) → audit against `signs.md` → direction → **waits for your approval** → nine passes → re-screenshot and check → report.
- Takes its target values from the defaults rule.
- iOS screenshots come from the Simulator via `xcrun simctl`. On macOS it asks you for a window screenshot.
