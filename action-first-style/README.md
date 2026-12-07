# action-first-style

A default response style. Responses start with the next action, number multi-step work, restate where things stand, skip tangents, give time estimates in concrete units, and show what now works. No preamble, recap or closing pleasantries.

Say "normal mode" to turn it off.

## Files

| File | Where it lives | Applies in |
|---|---|---|
| Skill (`SKILL.md`) | Your Claude account's skills (claude.ai). For Claude Code, also copy it to `~/.claude/skills/action-first-style/SKILL.md` | Claude app; Claude Code if copied |
| Rule (`action-first-style.md`) | `~/.claude/rules/action-first-style.md` | Claude Code, in every project (no `paths:` frontmatter) |
| Instructions (optional) | Settings → Your Claude → Instructions | Claude app, every chat |

## Skill or rule?

- **Rule:** always loaded, so the style is always on.
- **Skill:** loaded when Claude decides it's relevant, or when you invoke it by name.

Use the rule, or the Instructions box, to make the style the default.

## Edit

- **Rule:** plain markdown. Edit it in any text editor.
- **Skill:** edit `SKILL.md`. A packaged `.skill` file is a zip archive, so unzip it first, edit, then zip the folder again.

## Rules (summary)

1. Start with the next action.
2. Number multi-step work, using the fewest steps that work.
3. End with one next action that takes under 2 minutes.
4. Leave side issues for after the main one, as one separate question.
5. Restate the current step each turn.
6. Give time estimates in concrete units.
7. Show what works now and how to try it.
8. Report errors as location, cause, fix.
9. Show at most 5 items per list group.
10. No preamble, recap or closers.

**Exceptions:** full explanations when asked; confirm destructive actions; after 3 failed fixes, question the assumption; ask when a request is unclear.
