# development

Nothing to install and nothing to build. Open `index.html`, or serve the
folder:

```sh
python3 -m http.server
```

```sh
npm test        # headless, Node >= 22.12
```

## files

| | |
| --- | --- |
| `rng.js` | mulberry32, named sub-streams, per-object streams |
| `grid.js` | the four lattices, adjacency, Poisson-disc + Delaunay |
| `tree.js` | the node graph, depth, Strahler order, trunk, pruning |
| `lsystem.js` | rules, expansion, the lattice turtle, growth, shoots |
| `foliage.js` | placement rules, crown shape, tone and palette |
| `render.js` | scene to SVG, canvas interaction |
| `animate.js` | the season clock and every transition |
| `treegen.js` | document, toolbar, and what holds it together |

## tech

ES modules, no dependencies, no build. Node >= 22.12 for the tests, which run
through `node --test`: 95 passing.

The engine is DOM-free and the renderer draws through an injected element
factory, so the same drawing code runs in the browser and in the tests. The
suite writes `test/treegen-proof.html`, a rendering of all four seasons.

## license

MIT.
