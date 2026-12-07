---
paths:
  - "**/*.py"
  - "**/.streamlit/config.toml"
  - "**/templates/**/*.html"
  - "**/static/**/*.css"
---

# Python UI defaults

Apply these when writing code that people see: web app UIs (Streamlit, Gradio, NiceGUI, Flask/FastAPI templates), terminal output (Rich, Textual, Typer, logging), and charts (matplotlib, seaborn, plotly). Ignore them for code that produces no visible output. A project's own theme or style module takes priority over these defaults.

## Everywhere
- No emoji as icons, status, bullets, or decoration (✅ 🚀 ✨ 🎉 🔥). Use plain text, a line icon set, or a few plain glyphs (✓ ✗ • →) used consistently.
- One accent color, used for the primary action, the current selection, or the one number that matters. Everything else is neutral.
- Use green, red and amber only to mean ok, error and warning.
- No gradients, glows, gradient text, or rainbow palettes.
- Copy: sentence case, no exclamation marks, no greetings, no hype words. Say what happened or what the thing does ("Wrote 1,204 rows to out.csv in 3.2s").
- Every change states what it's compared to ("+12% vs last week"). Sample data looks real, never "foo", "test123" or 1,234,567.
- One number format per surface: thousands separators, a fixed number of decimals, and units shown.

## Web app UIs
- **Theme:** set it once, not per widget. Streamlit: `.streamlit/config.toml` `[theme]` with `primaryColor` (the accent) and neutral background, secondary background and text colors. Gradio: a theme built from `gr.themes.Base(primary_hue=…, neutral_hue=…)`. Templates: CSS custom properties.
- **Neutrals** (CSS/hex, light / dark): page `#fafafa` / `#141415`, card `#ffffff` / `#19191b`, raised `#f4f4f5` / `#232325`, primary text `#171717` / `#ededed`, secondary `#525252` / `#a1a1a6`, muted `#737373` / `#85858b`. The hairline is the primary text color at 8% opacity. For warm-world products, tint the neutrals warmer.
- **Accent with no brand:** amber or coral for warm, cobalt or teal for cool, moss or sage for natural. Avoid purple-blue unless the brand is purple. Text on the accent needs a contrast ratio of at least 4.5:1.
- **Spacing** on a 4px grid: 4, 8, 12, 16, 24, 32, 48, 64. Related items 4–8, groups 12–24, sections 32–64.
- **Type:** one family (system UI, Inter, IBM Plex Sans, or a face that fits the product), weights 400–600, sentence case, tabular figures for numbers. No uppercase tracked labels.
- **Radius:** controls 8–10, cards 12–16, nested inner radius = outer radius − padding (minimum 4).
- **Streamlit:**
  - `st.set_page_config(layout="wide")` for dashboards.
  - Give `page_icon` a `:material/…:` icon, not an emoji.
  - `st.metric` gets a `delta` and says what it's compared to.
  - No `st.balloons()` or `st.snow()`.
  - Status messages (`st.success`, `st.error`) carry plain text, no emoji.
  - Group related inputs in `st.sidebar` or a `st.form`.
- **Layout:** one primary action per view. The main chart or table is clearly the biggest element. Use real proportions, not a narrow centered column for a dashboard.
- **Motion:** no looping or pulsing elements. Transitions are 120–220ms, ease-out, on opacity and transform only.

## Terminal output
- Use Rich styles through one `Theme` with named roles (`info`, `muted`, `accent`, `ok`, `warn`, `err`). Don't use inline color names scattered through the code.
- Text roles: default for content, `dim` for meta and timestamps, `bold` only for the one thing to notice.
- Respect `NO_COLOR` and non-TTY output: never set `force_terminal=True`. Output must stay readable when piped.
- Write data to stdout and progress, logs and errors to stderr. Offer `--json` where another program might read the output.
- Wrap or truncate to the terminal width. Check that it works at 80 columns.
- Tables use `box.SIMPLE` or `box.MINIMAL`, right-aligned numbers, and one decimal format per column. No heavy double borders.
- Progress: one bar or spinner, `transient=True`, only for work longer than about 1s. No banners, figlet or ASCII-art logos.
- Errors say what failed, why, and what to do next, on one or two lines. Show tracebacks only with `--verbose` or `--debug`.
- Logging: one format (`time level name: message`), and `INFO` is a sentence a person would want to read.
- Help text (Typer/argparse): sentence case, one short line per option, no trailing periods.

## Charts
- **Color:** neutral gray for context, the accent for the point. Use categorical color only when series must be told apart: at most 5–6, from a colorblind-safe set (Okabe-Ito or `tab10`). Sequential data uses one-hue `viridis` or `cividis`, never `jet` or `rainbow`. Use a diverging colormap only when the midpoint means something.
- **Chart type:** lines for trends, bars for comparisons (sorted, starting at zero), dot plots or ranked bars for shares. No 3D, no pie charts beyond 3 slices, no dual axes unless asked.
- **Chrome:** remove the top and right spines. Light gridlines on the value axis only. Ticks and labels in a muted gray. No background fills.
- **Text:** the title states the finding ("Latency doubled after the 3.2 release"). A subtitle or axis label gives units and period. Label lines directly rather than using a legend when there are 4 or fewer series. Use one font family: title 13–14pt, labels 10–11pt.
- **Numbers:** tick formatters with thousands separators, `%`, and units (`matplotlib.ticker.FuncFormatter`, plotly `tickformat`).
- **Output:** `savefig(dpi=150–200, bbox_inches="tight")`, with figure size set for where it will appear. For plotly, start from a base template (`plotly_white`) with the same rules applied, and no animation unless asked.
- **Shared style:** put rcParams or the plotly template in one module that every chart imports, not inline in each script.

---
