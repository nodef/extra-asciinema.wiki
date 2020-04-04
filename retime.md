Updates time in asciicast file.
> Alternatives: [retime], [retimeSync], [retimeData].

```javascript
asciinema.retime(f, o, [o.input], [o.inputRate], [o.inputDelay], [o.outputRate], [o.outputDelay], [o.delay]);
// f:             filename
// o:             options
// .input:        input text
// .inputRate:    input rate (0.1s)
// .inputDelay:   input delay (1s)
// .outputRate:   output rate (0.1s)
// .outputDelay:  output delay (0.1s)
// .delay:        initial delay (0s)
```

```javascript
const asciinema = require('extra-asciinema');

async function main() {
await asciinema.retime('saved.cast', {inputDelay: 2});
// "saved.cast" is updated
}
```

### references

- [asciinema: Usage](https://asciinema.org/docs/usage)

[retime]: https://github.com/nodef/extra-asciinema/wiki/retime
[retimeSync]: https://github.com/nodef/extra-asciinema/wiki/retimeSync
[retimeData]: https://github.com/nodef/extra-asciinema/wiki/retimeData
