# Charts (matplotlib, seaborn, plotly)

## Capture

Run the code that builds the figure and save it as a PNG at the size it will be shown:

```python
fig.savefig("/tmp/unslop/before.png", dpi=150, bbox_inches="tight")   # matplotlib/seaborn
fig.write_image("/tmp/unslop/before.png", scale=2)                    # plotly, needs kaleido
```
If kaleido isn't installed, ask before installing it, or ask the user for a screenshot. In notebooks, add the save call in a temporary cell. If the chart is shown on a dark background, capture that version too.

## Signs

**Color**
- Default color cycle on a chart where one series matters → gray for context, the accent for the point
- `jet`, `rainbow`, or `hsv` colormaps → `viridis` or `cividis`; diverging only around a meaningful midpoint
- More than 6 categorical colors → group into "other", use small multiples, or label directly
- Red and green as the only way to tell series apart → a colorblind-safe set, plus labels
- Gradient fills, glow, or shadows on lines or bars → flat marks

**Marks and type**
- 3D bars, 3D pies, or exploded pie slices → 2D bars or a dot plot
- A pie chart with more than 3 slices → sorted bars
- Dual y-axes → two aligned charts, or an indexed scale
- Thick markers on every point of a dense line → a line alone, with markers only on the points worth noting
- Bold everywhere, mixed fonts, or tiny tick labels → one family, the title slightly larger, labels 10–11pt

**Copy**
- A title that names the chart type ("Bar chart of sales") → the finding ("Q3 sales fell 8% vs Q2")
- Axis labels with no units, or raw column names (`avg_lat_ms`) → plain words with units
- A legend far from the lines when there are 4 or fewer series → direct labels at the line ends
- Scientific notation or long decimals on ticks → formatted ticks (`1.2k`, `12%`, `$3.4M`)

**Layout and details**
- Top and right spines, a gray background, heavy grid on both axes → no top or right spine, a light value-axis grid only
- Unsorted bars → sorted by value (unless the order means something, like time)
- Bars not starting at zero → start at zero, or use a dot plot
- A truncated axis that exaggerates a change → a full range, or mark the break
- Cramped or clipped labels → `bbox_inches="tight"`, rotate or wrap, or switch to horizontal bars
- A figure size that doesn't match where it appears → size it for the destination

**Template look**
- The seaborn or plotly default theme untouched → the shared style module from the defaults rule
- Every chart in a report styled differently → one style module imported everywhere

**Motion (plotly)**
- Animation frames or transitions that don't explain anything → remove

## Passes

1. **Spacing:** figure size, margins, padding between subplots, label room.
2. **Color:** neutral context plus one accent; a categorical set only when needed; a colormap that fits the data.
3. **Marks:** chart type, marker use, line weights (data lines 1.5–2pt, grid 0.5pt).
4. **Copy:** title as the finding, subtitle with units and period, axis labels, annotations on the key point.
5. **Type:** one family and two or three sizes; muted tick labels.
6. **Layout:** sort order, axis ranges, zero baselines, small multiples vs one crowded chart, legend vs direct labels.
7. **Details:** tick formatters, grid, spines, the annotation on the one point that matters.
8. **Visuals:** remove background images, logos and decorative fills.
9. **Motion:** remove plotly animation unless it explains change over time.

Where a shared style module exists, make fixes there (rcParams, a seaborn theme, a plotly template) rather than per chart. If there's none, create `chart_style.py` and flag it in the report.

## Checks

Grayscale or colorblind simulation (the accent still reads), the size it's actually shown at, a dark background if it's used there, and whether the title's claim matches the data.
