Records terminal session.
[:package:](https://www.npmjs.com/package/@extra-asciinema/rec-sync)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-asciinema)
[:running:](https://npm.runkit.com/@extra-asciinema/rec-sync)
[:vhs:](undefined)
[:moon:](https://www.npmjs.com/package/@extra-asciinema/rec-sync.min)
[:scroll:](https://unpkg.com/@extra-asciinema/rec-sync/)
[:newspaper:](https://nodef.github.io/extra-asciinema/)
[:blue_book:](https://github.com/nodef/extra-asciinema/wiki/)

> Alternatives: [rec], [recSync].

<br>

```javascript
asciinema.recSync(f, [o]);
// f:               output filename
// o:               options
// .input:          input javascript file
// .append:         append to file (false)
// .raw:            save in raw format (false)
// .overwrite:      overwrite existing file (true)
// .command:        command to record (cat ${input} | node -i)
// .env:            environment variables
// .title:          file title
// .idleTimeLimit:  maximum idle tile
// → asciicast file
```

```javascript
const asciinema = require("extra-asciinema");

asciinema.recSync("saved.cast", {input: "example.js"});
// runs example.js interactively in node.js, saves "saved.cast"
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[rec]: https://github.com/nodef/extra-asciinema/wiki/rec
[recSync]: https://github.com/nodef/extra-asciinema/wiki/recSync
