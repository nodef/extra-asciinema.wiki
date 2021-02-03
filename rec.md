Records terminal session.
[:package:](https://www.npmjs.com/package/@extra-asciinema/rec)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-asciinema)
[:running:](https://npm.runkit.com/@extra-asciinema/rec)
[:vhs:](undefined)
[:moon:](https://www.npmjs.com/package/@extra-asciinema/rec.min)
[:scroll:](https://unpkg.com/@extra-asciinema/rec/)
[:newspaper:](https://nodef.github.io/extra-asciinema/)
[:blue_book:](https://github.com/nodef/extra-asciinema/wiki/)

> Alternatives: [rec], [recSync].

<br>

```javascript
asciinema.rec([f], [o], [fn]);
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
// fn:              callback function (err, asciicast file)
// → asciicast file (promise)
```

```javascript
const asciinema = require("extra-asciinema");

async function main() {
await asciinema.rec("saved.cast", {input: "example.js"});
// runs example.js interactively in node.js, saves "saved.cast"
}
main();
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[rec]: https://github.com/nodef/extra-asciinema/wiki/rec
[recSync]: https://github.com/nodef/extra-asciinema/wiki/recSync
