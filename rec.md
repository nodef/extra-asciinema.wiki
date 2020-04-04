Record terminal session.
> Alternatives: [rec], [recSync].

```javascript
asciinema.rec([f], o, [o.input], [o.append], [o.raw], [o.overwrite], [o.command], [o.env], [o.title], [o.idleTimeLimit], [fn]);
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
// --> asciicast file
```

```javascript
const asciinema = require('extra-asciinema');

async function main() {
await asciinema.rec('saved.cast', {input: 'example.js'});
// runs example.js interactively in node.js, saves "saved.cast"
}
main();
```

### references

- [asciinema: Usage](https://asciinema.org/docs/usage)

[rec]: https://github.com/nodef/extra-asciinema/wiki/rec
[recSync]: https://github.com/nodef/extra-asciinema/wiki/recSync
