# unslop-swiftui

Keeps SwiftUI screens from looking generic or AI-generated. It comes in two parts: a rule that sets defaults while you build, and a skill that reviews a screen once it builds.

## Files and where they live

| File | Location | Loads |
|---|---|---|
| `swiftui-ui.md` (rule) | `~/.claude/rules/swiftui-ui.md` | Automatically, when Claude reads or edits a `.swift` file |
| `SKILL.md` | `~/.claude/skills/unslop-swiftui/SKILL.md` | When invoked (`/unslop-swiftui`) or when relevant |
| `references/signs.md` | `~/.claude/skills/unslop-swiftui/references/signs.md` | Read by the skill during the audit |
| `README.md` | `~/.claude/skills/unslop-swiftui/README.md` | Never; for you only |

Don't put this README in `~/.claude/rules/`: Claude Code loads every `.md` file there as a rule.

## Rule: `swiftui-ui.md`

The target values for SwiftUI views: spacing, color, type, radii, icons, charts, motion, plus a short list of don'ts. Apple's HIG takes priority over it, and a project's own design system takes priority over both. A project-level copy in `<project>/.claude/rules/` adds to it; keep the two consistent.

## Skill: `unslop-swiftui`

The review step, for a screen that already builds:

1. Screenshot it in the iOS Simulator in light mode, dark mode and the largest text size. On macOS, you supply the screenshot.
2. Audit against `signs.md`.
3. Choose a mode: heavy, polish or none.
4. Write a five-line direction.
5. **Stop for your approval.**
6. Fix in nine passes.
7. Re-screenshot and check.
8. Report.

It takes its target values from the rule.

## Credit

Adapted from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, CC BY 4.0. Changes: translated to SwiftUI; web, landing-page, RTL and story-video material removed.
