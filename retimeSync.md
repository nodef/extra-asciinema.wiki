Updates time in asciicast file.
[:package:](https://www.npmjs.com/package/@extra-asciinema/retime-sync)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-asciinema)
[:running:](https://npm.runkit.com/@extra-asciinema/retime-sync)
[:vhs:](undefined)
[:moon:](https://www.npmjs.com/package/@extra-asciinema/retime-sync.min)
[:scroll:](https://unpkg.com/@extra-asciinema/retime-sync/)
[:newspaper:](https://nodef.github.io/extra-asciinema/)
[:blue_book:](https://github.com/nodef/extra-asciinema/wiki/)

> Alternatives: [retime], [retimeSync], [retimeData].

<br>

```javascript
asciinema.retimeSync(f, [o]);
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
const asciinema = require("extra-asciinema");

asciinema.retimeSync("saved.cast", {inputDelay: 2});
// "saved.cast" is updated
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[retime]: https://github.com/nodef/extra-asciinema/wiki/retime
[retimeSync]: https://github.com/nodef/extra-asciinema/wiki/retimeSync
[retimeData]: https://github.com/nodef/extra-asciinema/wiki/retimeData
