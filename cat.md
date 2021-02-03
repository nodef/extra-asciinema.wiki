Print full output of recorded asciicast to a terminal. [:running:] [:package:] [:moon:] [:ledger:]

> Alternatives: [cat], [catSync].

<br>

```javascript
asciinema.cat(f, [fn]);
// f:  filename
// fn: callback (err, full output)
// --> full output (including all escape sequences)
```

```javascript
const asciinema = require("extra-asciinema");

async function main() {
await asciinema.cat("saved.cast");
// output in "saved.cast" file
}
main();
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[cat]: https://github.com/nodef/extra-asciinema/wiki/cat
[catSync]: https://github.com/nodef/extra-asciinema/wiki/catSync
[:running:]: https://npm.runkit.com/@extra-asciinema/cat
[:package:]: https://www.npmjs.com/package/@extra-asciinema/cat
[:moon:]: https://www.npmjs.com/package/@extra-asciinema/cat.min
[:ledger:]: https://unpkg.com/@extra-asciinema/cat/
