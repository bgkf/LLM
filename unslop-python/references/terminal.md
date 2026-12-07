# Terminal output (CLIs, Rich, Textual, logging)

## Capture

Run the command the way a user would, in four variants:

```sh
mkdir -p /tmp/unslop
COLUMNS=100 FORCE_COLOR=1 <cmd> > /tmp/unslop/before-color.ansi 2>&1
COLUMNS=60  FORCE_COLOR=1 <cmd> > /tmp/unslop/before-narrow.ansi 2>&1
NO_COLOR=1 <cmd> 2>/tmp/unslop/before-stderr.txt | cat > /tmp/unslop/before-piped.txt
<cmd> --help > /tmp/unslop/before-help.txt 2>&1
```
Read the `.ansi` files as text; the escape codes show which styles are used. Also trigger one error (a bad argument or a missing file) and capture that too.

**Rich, for a picture:** if the code builds its own `Console`, make a temporary copy with `Console(record=True)` and call `console.save_svg("/tmp/unslop/before.svg")` at the end.

**Textual apps:** use a test pilot:
```python
import asyncio
from myapp import MyApp
async def main():
    app = MyApp()
    async with app.run_test(size=(100, 30)) as pilot:
        await pilot.pause()
        app.save_screenshot("before.svg", path="/tmp/unslop")
asyncio.run(main())
```
SVGs can be read as text, or converted with `rsvg-convert` if it's installed.

## Signs

**Color**
- Many colors on one screen (cyan headers, magenta keys, yellow values) → default text plus `dim`, one accent, and semantic ok/warn/err
- Inline color markup scattered through the code (`[bold magenta]`) → named styles in one `Theme`
- Gradient or rainbow text, rainbow progress bars → remove
- Colors forced on when piped (`force_terminal=True`, hard-coded ANSI codes) → let Rich detect; respect `NO_COLOR`

**Glyphs and emoji**
- Emoji status and bullets (✅ ❌ 🚀 ✨ 📁 🎉) → plain words or one consistent glyph set (✓ ✗ •)
- Spinners and box characters mixed from different styles → one style

**Copy**
- "🎉 Done!" or "Success!!!" → what happened, with counts and time ("Processed 312 files in 4.1s")
- Chatty greetings or ASCII-art banners on every run → remove; show the version only with `--version`
- Errors that are only a traceback → what failed, why, and what to do next; traceback only with `--verbose`
- Help text with periods, title case, or hype → short, sentence case

**Layout**
- Progress, logs and data all on stdout → data to stdout, everything else to stderr
- Lines wider than the terminal, or wrapping into a mess at 80 columns → wrap or truncate to the width
- Blank lines and indentation used inconsistently → one blank line between sections, one indent step

**Details**
- Heavy or double table borders (`box.DOUBLE`, `box.HEAVY`) → `box.SIMPLE` or `box.MINIMAL`
- Numbers left-aligned or in mixed formats → right-aligned, one format per column, units in the header
- `Panel` around everything → panels only for the one thing that needs framing, or none
- Log lines in mixed formats (some with time, some without) → one logging format

**Motion**
- Spinners for work under about 1s, several progress bars at once → none, or one transient bar
- Progress bars left on screen after finishing → `transient=True` with a single summary line

## Passes

1. **Spacing:** blank lines between sections, consistent indents, aligned columns.
2. **Color:** one `Theme` with named roles; default text, `dim`, one accent, semantic status colors.
3. **Glyphs:** remove emoji; choose one glyph set or plain words.
4. **Copy:** messages, errors, help text, summary lines.
5. **Type:** `bold` only for the one thing to notice, `dim` for meta, no `italic` or underline for emphasis.
6. **Layout:** stdout vs stderr, output order (result first), width handling, `--json` where a program might consume it.
7. **Details:** tables, number formats, log format, error format.
8. **Visuals:** remove banners, logos and decorative panels.
9. **Motion:** progress only for long work, transient, one at a time.

## Checks

80 and 60 columns, `NO_COLOR=1`, piped output, the error path, `--help`, and a light terminal theme (no white-on-white or `dim` that disappears).
