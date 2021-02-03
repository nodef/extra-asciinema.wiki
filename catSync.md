Prints full output of recorded asciicast to a terminal. [:running:] [:package:] [:moon:] [:ledger:]

> Alternatives: [cat], [catSync].

<br>

```javascript
asciinema.catSync(f);
// f: filename
// --> full output (including all escape sequences)
```

```javascript
const asciinema = require("extra-asciinema");

asciinema.catSync("saved.cast");
// output in "saved.cast" file
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[cat]: https://github.com/nodef/extra-asciinema/wiki/cat
[catSync]: https://github.com/nodef/extra-asciinema/wiki/catSync
[:running:]: https://npm.runkit.com/@extra-asciinema/cat-sync
[:package:]: https://www.npmjs.com/package/@extra-asciinema/cat-sync
[:moon:]: https://www.npmjs.com/package/@extra-asciinema/cat-sync.min
[:ledger:]: https://unpkg.com/@extra-asciinema/cat-sync/
