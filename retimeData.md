Updates time in asciicast data.
[:package:](https://www.npmjs.com/package/@extra-asciinema/retime-data)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-asciinema)
[:running:](https://npm.runkit.com/@extra-asciinema/retime-data)
[:vhs:](undefined)
[:moon:](https://www.npmjs.com/package/@extra-asciinema/retime-data.min)
[:scroll:](https://unpkg.com/@extra-asciinema/retime-data/)
[:newspaper:](https://nodef.github.io/extra-asciinema/)
[:blue_book:](https://github.com/nodef/extra-asciinema/wiki/)

> Alternatives: [retime], [retimeSync], [retimeData].

<br>

```javascript
asciinema.retimeData(d, [o]);
// d:             asciicast data
// o:             options
// .input:        input text
// .inputRate:    input rate (0.1s)
// .inputDelay:   input delay (1s)
// .outputRate:   output rate (0.1s)
// .outputDelay:  output delay (0.1s)
// .delay:        initial delay (0s)
// → updated asciicast data
```

```javascript
const asciinema = require("extra-asciinema");
const fs = require("fs");

var d = fs.readFileSync("saved.cast", "utf8");
d = asciinema.retimeData(d, {inputDelay: 2});
fs.writeFileSync("saved.cast", d);
// "saved.cast" is updated
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[retime]: https://github.com/nodef/extra-asciinema/wiki/retime
[retimeSync]: https://github.com/nodef/extra-asciinema/wiki/retimeSync
[retimeData]: https://github.com/nodef/extra-asciinema/wiki/retimeData
