---
name: unslop-python
description: Review and fix Python output that looks generic or AI-generated, covering web app UIs (Streamlit, Gradio, NiceGUI, Flask/FastAPI templates), terminal output (Rich, Textual, CLIs, logs), and charts (matplotlib, seaborn, plotly). Audit what it renders, agree on a direction, then fix in nine ordered passes. Use after the code runs, or when asked to unslop, polish, or review how a Python app, CLI or chart looks.
---

# Unslop Python output

Run this on code that already runs. Keep the chrome quiet and let the content carry the interest: the number, the table, the one highlighted line in a chart.

**Target values** come from the Python UI defaults rule (`~/.claude/rules/python-ui.md`, or the project's `.claude/rules/`). It loads automatically when you open Python files. If it isn't in context, read it. A project's own theme or style module takes priority over it.

**Reviewer agent:** if the `unslop-python-reviewer` agent is installed, hand steps 0–4 to it in `audit` mode and step 7 to it in `verify` mode. Then present its audit and direction at the gate (step 5) and apply the passes yourself. The agent never edits project files, and checking the result with fresh context keeps the work from grading itself. Without the agent, do every step here.

## 0. Pick the surface and its reference

| Surface | Read |
|---|---|
| Streamlit, Gradio, NiceGUI, HTML templates | `references/web.md` |
| CLI, Rich, Textual, logging | `references/terminal.md` |
| matplotlib, seaborn, plotly | `references/charts.md` |

Read only the references you need. Each one has: how to capture the output, the signs of slop to audit for, and notes on how each pass applies to that surface.

## 1. Look at the output

Capture it the way the reference describes, and save everything under `/tmp/unslop/` as `before-*`. Open images with Read. You can't judge spacing, color or hierarchy from code alone. If capture isn't possible, say so, audit from code, and note in the report what wasn't checked visually.

## 2. Audit

List every sign from the reference's signs section that you find, one line each, with its location: what it is in the output, plus `file.py:line`.

## 3. Decide how much to change

- **Heavy:** many signs, or a template look. Run the full process.
- **Light (polish mode):** fix only what the audit found. Keep the existing theme, layout and structure. Put bigger ideas in the report as suggestions.
- **None:** it's good. Say so plainly and suggest at most two or three small refinements.

## 4. Direction

Write five short lines, derived from the tool rather than from trends:
- **Product:** one plain sentence on what it does and for whom.
- **Character:** two or three concrete adjectives. Banned: clean, modern, sleek, minimal, premium.
- **World:** the place or material it belongs to. This sets the neutral tint and the accent.
- **Moments:** one or two places where color or emphasis is earned (the key metric, the failing row, the line that changed).
- **Signature:** one small, consistent detail only this tool would have.

For a single chart or a small CLI, one line each for Product and Moments is enough. Skip the rest.

## 5. Gate: stop here

Show the audit, the mode and the direction, then wait for the user's answer before editing. Use AskUserQuestion if it's available; otherwise ask in plain text and stop. Skip the gate only if the user already said to proceed. Claims you can't verify need the user's confirmation, or they get removed.

## 6. Fix in nine passes, in this order

Copy comes before type and layout because text length drives size, and visuals and motion come last. Each reference says what every pass means for its surface.

1. Spacing
2. Color
3. Icons and glyphs
4. Copy
5. Type
6. Layout
7. Details
8. Visuals
9. Motion

When a theme or style module exists, or should exist, fix things there rather than at each call site. If none exists, create one (`.streamlit/config.toml`, a Rich `Theme`, a `chart_style.py`) and flag it in the report as an addition.

## 7. Check

Run the code again, capture the same set as `after-*`, and compare it with the before set. Confirm:
- every pass follows the direction, and nothing from the audit is left
- one accent; semantic colors only for meaning; no emoji, gradients or rainbow colors
- one number format with units; changes state their comparison
- the reference's surface-specific checks pass
- **Template check:** swap in another tool's name. If the output still fits, push the direction harder in the copy and the moment.

## 8. Report

- The direction and the mode.
- A few lines per pass on what changed.
- Anything changed beyond the audit (new theme files, new flags), flagged as such.
- Unverified claims removed or awaiting confirmation.
- Before and after capture paths.
- What to test, from the reference's checks (for example: dark theme, mobile width, 80 columns, `NO_COLOR`, piped output, colorblind view).

---
Adapted from unslop by Damir Sokolovsky (github.com/heydamir/unslop), CC BY 4.0. Changes: rewritten for Python web UIs, terminal output and charts.
