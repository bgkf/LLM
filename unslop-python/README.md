# unslop-python

Keeps Python output from looking generic or AI-generated: web app UIs, terminal output and charts. It comes in two parts: a rule that sets defaults while you build, and a skill that reviews the output once the code runs.

## Files and where they live

| File | Location | Loads |
|---|---|---|
| `python-ui.md` (rule) | `~/.claude/rules/python-ui.md` | Automatically, when Claude reads or edits `.py` files, `.streamlit/config.toml`, or template HTML/CSS |
| `SKILL.md` | `~/.claude/skills/unslop-python/SKILL.md` | When invoked (`/unslop-python`) or when relevant |
| `references/web.md` | `~/.claude/skills/unslop-python/references/` | For Streamlit, Gradio, NiceGUI, HTML templates |
| `references/terminal.md` | same folder | For CLIs, Rich, Textual, logging |
| `references/charts.md` | same folder | For matplotlib, seaborn, plotly |
| `README.md` | `~/.claude/skills/unslop-python/README.md` | Never; for you only |

Don't put this README in `~/.claude/rules/`: Claude Code loads every `.md` file there as a rule.

## Rule: `python-ui.md`

Default target values for each kind of output:
- **Everywhere:** no emoji, one accent color, plain copy, one number format.
- **Web:** theme config, neutral colors, spacing, Streamlit specifics.
- **Terminal:** a Rich `Theme`, `NO_COLOR` support, data to stdout and messages to stderr, tables, errors.
- **Charts:** color, chart type, titles, formatting, one shared style module.

It loads for all Python files, including ones with no visible output. If your UI code lives in predictable places, narrow its `paths`.

## Skill: `unslop-python`

The review step, for code that already runs:

1. Pick the kind of output and read its reference.
2. Capture the output, as the reference describes.
3. Audit it.
4. Choose a mode.
5. Write a direction.
6. **Stop for your approval.**
7. Fix in nine passes.
8. Re-capture and check.
9. Report.

It fixes things in a theme or style file rather than at each call site, and may create one, which the report flags. Capture may need Playwright (web) or kaleido (plotly); the skill asks before installing either.

## Credit

Adapted from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky, CC BY 4.0. Changes: rewritten for Python web UIs, terminal output and charts; terminal and chart rules added.
