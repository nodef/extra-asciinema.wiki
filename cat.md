Print full output of recorded asciicast to a terminal.
> Alternatives: [cat], [catSync].

```javascript
asciinema.cat(f, [fn]);
// f:  filename
// fn: callback (err, full output)
// --> full output (including all escape sequences)
```

```javascript
const asciinema = require('extra-asciinema');

async function main() {
await asciinema.cat('saved.cast');
// output in "saved.cast" file
}
main();
```

### references

- [asciinema: Usage](https://asciinema.org/docs/usage)

[cat]: https://github.com/nodef/extra-asciinema/wiki/cat
[catSync]: https://github.com/nodef/extra-asciinema/wiki/catSync
