Updates time in asciicast file. [:running:] [:package:] [:moon:] [:ledger:]

> Alternatives: [retime], [retimeSync], [retimeData].

<br>

```javascript
asciinema.retime(f, [o]);
// f:             filename
// o:             options
// .input:        input text
// .inputRate:    input rate (0.1s)
// .inputDelay:   input delay (1s)
// .outputRate:   output rate (0.1s)
// .outputDelay:  output delay (0.1s)
// .delay:        initial delay (0s)
// --> promise
```

```javascript
const asciinema = require("extra-asciinema");

async function main() {
await asciinema.retime("saved.cast", {inputDelay: 2});
// "saved.cast" is updated
}
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[retime]: https://github.com/nodef/extra-asciinema/wiki/retime
[retimeSync]: https://github.com/nodef/extra-asciinema/wiki/retimeSync
[retimeData]: https://github.com/nodef/extra-asciinema/wiki/retimeData
[:running:]: https://npm.runkit.com/@extra-asciinema/retime
[:package:]: https://www.npmjs.com/package/@extra-asciinema/retime
[:moon:]: https://www.npmjs.com/package/@extra-asciinema/retime.min
[:ledger:]: https://unpkg.com/@extra-asciinema/retime/
