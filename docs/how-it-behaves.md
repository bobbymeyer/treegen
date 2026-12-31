# how it behaves

**Vegetation is rules only.** There is no way to place a leaf. Foliage comes
from depth, tip-versus-interior, Strahler order and a seeded roll — properties
of shape alone, so the same rules apply whether you drew the tree or grew it.
Leaves fill whole lattice cells.

**Colour runs in two stages.** Every object takes a grayscale tone from its
position in the graph, knowing nothing about colour; a second stage maps tone
onto a swatch. Changing palette never disturbs the design underneath, and fall
is stage two re-run against a different swatch list.

**The trunk is found, not drawn.** From the root, follow the highest Strahler
order at every fork. That path bears no foliage.

**Seasons run forward in order** — spring, summer, fall, winter, then the next
year. Each object keeps a stable identity across all four. Winter drops every
leaf on a sine path, the swing narrowing as it falls, fading out before the
ground line.

**Growth extends from the tips**, so earlier years survive. Past a Strahler
threshold a limb stops bearing foliage and sheds its fine twigs, which come
away in winter with the leaves. Mature wood also breaks buds part-way along a
limb, at the `sprout` chance, opening into the widest gap in the wood already
leaving that node.

**Everything stochastic is seeded.** Voronoi sites, the L-system, placement,
tone, palette substitution, growth and every leaf's fall each draw from their
own named stream, so rolling one never disturbs another and the same seed
always gives the same tree.
