# Python UI defaults + unslop-python

Two parts: a rule that sets defaults while you write Python that produces visible output, and a skill that reviews and fixes that output once it runs. Covers web app UIs, terminal output and charts.

## Files and locations

| Part | File | Lives in |
|---|---|---|
| Defaults rule | `python-ui.md` | `~/.claude/rules/` (all projects) or `<project>/.claude/rules/` (one project) |
| Review skill | `unslop-python/SKILL.md`, `unslop-python/references/{web,terminal,charts}.md` | `~/.claude/skills/unslop-python/` |

## Defaults rule

- Loads automatically when Claude reads or edits `.py` files, `.streamlit/config.toml`, or HTML templates and CSS.
- Sets shared rules (no emoji, one accent, plain copy, one number format) plus sections for web UIs, terminal output and charts.
- A project's own theme or style module takes priority.
- It also loads for Python code with no visible output. Narrow `paths` if your UI code lives in predictable places.

## Review skill

- Use it on code that runs: "unslop this Streamlit app", "review this CLI's output", "clean up this chart".
- Reads only the reference it needs:
  - `web.md`: Streamlit, Gradio, NiceGUI, templates. Playwright screenshots in light, dark and mobile.
  - `terminal.md`: CLIs, Rich, Textual, logging. Captures at 100 and 60 columns, `NO_COLOR`, piped, errors and `--help`.
  - `charts.md`: matplotlib, seaborn, plotly. PNG at the size it's shown.
- Steps: capture → audit → direction → **waits for your approval** → nine passes → re-capture and check → report.
- May create a single theme or style file (`config.toml`, Rich `Theme`, `chart_style.py`) and flags it when it does.
- Optional tools: Playwright (web screenshots) and kaleido (plotly PNGs). It asks before installing either.
