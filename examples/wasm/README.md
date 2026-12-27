# Wickra Genome WASM examples

`genome.html` compares three symbols without a backend: press the button, and the table
fills with the neighbours of `AAA`.

## Build

```bash
wasm-pack build bindings/wasm --target web     # the page imports bindings/wasm/pkg
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Then open <http://localhost:8000/examples/wasm/genome.html>. A double click on the file is
not enough, since browsers refuse to load a module from there.

## Demos

| Demo | What it shows |
|------|---------------|
| `genome.html` | Distances after the z-score, and the name of the outlier in the line below. Give `CCC` the close of 3 and it is no outlier any more. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the npm package for a page
  that goes through Vite or webpack.
- [`docs/NORMALIZATION.md`](../../docs/NORMALIZATION.md) — why a distance depends on all
  the other symbols.
