# Portfolio

Single-page portfolio for Abdalrhman Mostafa, DevOps engineer in Cairo.

## What it is

One self-contained HTML file. No build step, no framework, no bundler: the CSS and the small amount of JavaScript live inside `index.html`. The four typefaces (Archivo Black, Archivo, Archivo Narrow, JetBrains Mono) load from Google Fonts.

The page opens on the name, then a wall of stack names, then selected work, the path that got here, the full stack, the track record and contact links.

## Open it

Locally, open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

GitHub Pages serves it at https://abdalrhman-mostafa.github.io/portfolio/

## Files

| File | What it is |
| --- | --- |
| `index.html` | the whole page: markup, styles, script |
| `.nojekyll` | tells GitHub Pages to serve the files as they are, no Jekyll pass |

## Editing

Everything is in `index.html` in order: the palette and type tokens sit in `:root` at the top of the `<style>` block, then the sections run down the file in the same order they appear on the page. The stack wall bands and the path grid are plain HTML lists; the script at the bottom only fits the name to the column, cycles the highlighted gate and drifts the wall bands on scroll.

## Contact

- GitHub: https://github.com/abdalrhman-mostafa
- LinkedIn: https://www.linkedin.com/in/abdalrhman-mostafa2
