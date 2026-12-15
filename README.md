# Présentations (REPI - Fonderie, OREI, ...)

reveal.js decks served by GitHub Pages.

- `index.html`: list of decks.
- One folder per deck, each with its own `index.html`, `figures/`, `media/`, `data/`, `scripts/`:
  - `fonderie-tp1/`: REPI - Fonderie, TP 1
  - `orei-tp1/`: OREI, TP 1

## Adding a deck

1. Create `<course>-tpN/` with an `index.html` and empty `figures/` and `media/`.
2. Add a line for it in the root `index.html`.

## Local preview

```bash
python3 -m http.server 8127
```

Then open http://localhost:8127/.

## Figures

Scripts write into their own deck's `figures/`, e.g. `python3 fonderie-tp1/scripts/plot_scatter.py`.
