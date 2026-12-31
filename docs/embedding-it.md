# embedding it

`treegen.js` is an ES module that boots itself against `#treegen` markup on
its own page. To run it inside something else, take the markup from
`index.html`, load `treegen.css`, and drive it:

```js
window.__treegenEmbedded = true;   // before the import: don't self-boot
const { initTreegen, destroyTreegen } =
  await import('https://bobbymeyer.github.io/treegen/treegen.js');

initTreegen();        // no-ops when the markup isn't on the page
destroyTreegen();     // before the host removes it
```

This is how bobbymeyer.com runs it — loaded from this deploy rather than
vendored.
