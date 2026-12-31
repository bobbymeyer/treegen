# controls

## the canvas

| Do this | Get this |
| --- | --- |
| Click empty space | Place a point. **The first point sets the horizon** — above it is canopy, below is root |
| Click an empty canvas | Plant a seed. With **grow** on the season turns to spring a moment later and the seed grows into it — a shoot up, roots down; with grow off it is just the first point, and you draw |
| Hover a point | Reveal it; points stay invisible otherwise |
| Drag a point | Move it and everything downstream with it; the branch above stretches |
| Right-click a point | Cut it, and everything past it |

Only the points snap to the lattice. A branch is a straight segment between
two of them at whatever angle and length that takes, so nothing staircases.

The stage tints from the horizon outward — sky above, earth below, both
fading to nothing as they go. The horizon is set by the first point, so an
empty canvas has no ground to show.

## toolbar

| Control | Range | Does |
| --- | --- | --- |
| **structure** | | |
| lattice | square, hex, triangle, voronoi | The grid points snap to. Voronoi adjacency is the Delaunay dual of its sites |
| trunk | 1–6, default 2 | Strahler order at which the stem stops counting as trunk. Higher ends the trunk lower |
| clear | | Empty the canvas |
| **look** | | |
| roll seed | | New seed. Changes the canopy without touching the tree you drew |
| palette | orchard, slate, ember, ink, cmyk | Swatch list for leaf, fall, blossom, fruit and wood. **cmyk** is the four process inks and nothing between them: black trees, cyan spring, yellow fall, magenta fruit |
| layers | 0–5, default 2 | Rings of lattice cells around each branch that can hold foliage |
| **season** | | |
| next season | | Advance one season |
| grow | **on** | Extend the tree by one L-system step each spring. Also what makes a planted seed germinate |
| sprout | 0–100, default 25 | Chance per spring that mature wood breaks a bud part-way along a limb. The lowest third of the crown is left clear, so the bole stays bare |
| auto | **on** | Advance on a timer |
| interval | 1–60s, default 1 | Seconds per season |
| **file** | | |
| save json | | The document. This is what round-trips |
| load | | Read a saved document |
| export svg | | Snapshot of the current season. One-way — it cannot be loaded back |

### l-system

| Field | Default | Is |
| --- | --- | --- |
| axiom | `F` | Starting string |
| rules | `F -> F[+F][-F]F` | Production rules, one per line |
| iterations | 5, max 8 | Expansion passes |
| angle | 35°, 5–120 | Turn per `+` or `-` |
| segment | 2, 1–8 | Branch length, in grid steps |
| variation | 35, 0–100 | How far branches may depart from the exact rule |
| roots | 3, 0–6 | Depth of the root system below the horizon; 0 for none |
