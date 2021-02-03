Upload recorded asciicast to asciinema. [:running:] [:package:] [:moon:] [:ledger:]

> Alternatives: [upload], [uploadSync].

<br>

```javascript
asciinema.upload(f, [fn]);
// f:  filename
// fn: callback (err, asciicast URL)
// --> asciicast URL (promise)
```

```javascript
const asciinema = require("extra-asciinema");

async function main() {
await asciinema.upload("saved.cast");
// asciicast URL
}
main();
```

<br>
<br>


## References

- [asciinema: Usage](https://asciinema.org/docs/usage)

[upload]: https://github.com/nodef/extra-asciinema/wiki/upload
[uploadSync]: https://github.com/nodef/extra-asciinema/wiki/uploadSync
[:running:]: https://npm.runkit.com/@extra-asciinema/upload
[:package:]: https://www.npmjs.com/package/@extra-asciinema/upload
[:moon:]: https://www.npmjs.com/package/@extra-asciinema/upload.min
[:ledger:]: https://unpkg.com/@extra-asciinema/upload/
