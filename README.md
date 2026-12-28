# Pictograms

A personal pictogram collection in duotone and flat geometric styles.

Gallery: https://kozma.github.io/pictograms/

## Structure

- `icons/<motif-id>/<variant-id>.svg` – editable vector master.
- `icons/<motif-id>/<variant-id>.png` – rendered icon, typically 200×200.
- `catalog.json` – canonical collection metadata; the gallery reads it directly.
- `index.html` – static, searchable gallery with filters and downloads.

### Add a pictogram

1. Use a unique lowercase, ASCII hyphenated motif ID, or reuse the ID of an existing motif.
2. Store both PNG and SVG under `icons/<motif-id>/`. Standard variant IDs: `duotone`, `flat-geo`, `flat-geo-multi`. Add a descriptive suffix if keeping multiple distinct versions.
3. Add or update the matching entry and variant in `catalog.json`. Include name, category, tags, creation date, style, color mode, pixel size, and both relative paths.
4. Keep user-facing names, categories, and search keywords in Hungarian; keep technical identifiers, source-code names, paths, and documentation in English.
5. Commit together. The gallery will reflect the change automatically when GitHub Pages deploys the default branch.

To browse locally, run `python -m http.server 8000` from the repository root and visit http://localhost:8000.
