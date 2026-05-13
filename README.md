# Ashley Yang Portfolio

This is a lightweight static website. Static means there is no app framework or database: the browser reads the HTML and CSS files directly.

## Files

- `index.html`: homepage content and sections.
- `ai-native/index.html`: separate AI Native projects page.
- `styles.css`: colors, fonts, layout, mobile responsive rules, hover states and paper texture.
- `assets/images/`: portrait and supporting photos.

## Preview

From this folder, run:

```bash
python3 -m http.server 4173
```

Then open:

```text
http://localhost:4173
```

## Editing Notes

- To change words, edit the text inside `index.html` or `ai-native/index.html`.
- To change colors, edit the design tokens at the top of `styles.css`.
- To replace photos, put a new image in `assets/images/` and update the matching `src="..."` path in the HTML.
- `CSS variables` are reusable color names, like `--rose`, so the palette stays consistent across the whole site.
- `Responsive` means the layout changes for phone and desktop screens.
