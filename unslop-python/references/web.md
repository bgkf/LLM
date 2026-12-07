# Web app UIs (Streamlit, Gradio, NiceGUI, Flask/FastAPI templates)

## Capture

Start the app headless on a spare port, then screenshot it with Playwright if it's installed. If it isn't, ask before installing it, or ask the user for screenshots.

```sh
mkdir -p /tmp/unslop
streamlit run app.py --server.headless true --server.port 8599 &   # or: python app.py (Gradio/NiceGUI/Flask)
```

```python
# python3 shot.py http://localhost:8599
import sys
from playwright.sync_api import sync_playwright
url = sys.argv[1]
with sync_playwright() as p:
    b = p.chromium.launch()
    for name, scheme, w, h in [("light", "light", 1440, 900), ("dark", "dark", 1440, 900), ("mobile", "light", 390, 844)]:
        pg = b.new_page(viewport={"width": w, "height": h}, color_scheme=scheme)
        pg.goto(url); pg.wait_for_timeout(3000)   # let Streamlit/Gradio finish rendering
        pg.screenshot(path=f"/tmp/unslop/before-{name}.png", full_page=True)
    b.close()
```
Gradio needs `?__theme=dark` added to the URL for dark mode. Stop the server when done.

## Signs

**Color and surfaces**
- Purple/blue gradient headers or backgrounds, gradient text → a neutral surface, `primaryColor` as the only accent
- Custom CSS injected for glows, shadows with color, or glass cards → remove it; use a hairline or surface step
- Accent on every button, header and chart → one accent per view
- `st.success`, `st.info` and `st.warning` boxes used as decoration → plain text; keep the boxes for real status

**Icons and emoji**
- Emoji in `st.title`, headers, tabs, sidebar items, `page_icon`, or button labels → plain text, or `:material/…:` icons
- Emoji status in tables (✅ ❌) → a text status column, with color only if it means something

**Copy**
- "🚀 Welcome to My Awesome App!" → the tool's name, or what the page shows
- Placeholder help text that restates the label → remove, or say something useful
- `st.metric` with a delta but no comparison → name the period in the label or `help`

**Layout and components**
- Default centered layout for a dashboard → `layout="wide"`, with the main chart or table largest
- A row of identical `st.metric` cards with no hierarchy → fewer metrics; the key one leads
- Every control visible at once → group inputs in the sidebar, an expander, or a `st.form`
- `st.markdown("---")` dividers everywhere → spacing and containers (`st.container(border=True)`)
- Three or more buttons of equal weight → one `type="primary"`, the rest secondary
- Raw `st.write(df)` with default formatting → `st.dataframe` with `column_config` number formats

**Motion and delight**
- `st.balloons()`, `st.snow()`, or confetti on completion → a quiet status line
- Spinners for instant operations → remove

**Template look**
- The default Streamlit/Gradio theme untouched on a product with a clear world → set the theme from the direction
- A title that would fit any app → use this tool's own nouns

## Passes

1. **Spacing:** use containers and columns with `gap`, a 4px grid in any custom CSS, and consistent section rhythm.
2. **Color:** set the theme file or theme object, with one accent and the neutrals from the defaults rule. Remove injected CSS colors.
3. **Icons:** strip emoji and use material icons where an icon actually helps.
4. **Copy:** titles, labels, help text, status messages, metric labels with comparison periods.
5. **Type:** set the theme font; use sentence case; format numbers via `column_config` or format strings.
6. **Layout:** wide layout for dashboards, the main element largest, inputs grouped, one primary action.
7. **Details:** table formats, chart styling (see `charts.md`), empty and loading states.
8. **Visuals:** remove decorative images and hero banners; real data is the visual.
9. **Motion:** remove celebrations and unnecessary spinners.

## Checks

Light and dark, 1440px and 390px width, the empty state, the error state, and slow loading.
