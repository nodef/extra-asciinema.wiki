Prints full output of recorded asciicast to a terminal.
[:package:](https://www.npmjs.com/package/@extra-asciinema/cat)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-asciinema)
[:running:](https://npm.runkit.com/@extra-asciinema/cat)
[:vhs:](undefined)
[:moon:](https://www.npmjs.com/package/@extra-asciinema/cat.min)
[:scroll:](https://unpkg.com/@extra-asciinema/cat/)
[:newspaper:](https://nodef.github.io/extra-asciinema/)
[:blue_book:](https://github.com/nodef/extra-asciinema/wiki/)

> Alternatives: [cat], [catSync].

<br>

```javascript
asciinema.cat(f, [fn]);
// f:  filename
// fn: callback (err, full output)
// → full output (including all escape sequences)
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
