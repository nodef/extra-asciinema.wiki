Uploads recorded asciicast to asciinema.org site.
[:package:](https://www.npmjs.com/package/@extra-asciinema/upload)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-asciinema)
[:running:](https://npm.runkit.com/@extra-asciinema/upload)
[:vhs:](undefined)
[:moon:](https://www.npmjs.com/package/@extra-asciinema/upload.min)
[:scroll:](https://unpkg.com/@extra-asciinema/upload/)
[:newspaper:](https://nodef.github.io/extra-asciinema/)
[:blue_book:](https://github.com/nodef/extra-asciinema/wiki/)

> Alternatives: [upload], [uploadSync].

<br>

```javascript
asciinema.upload(f, [fn]);
// f:  filename
// fn: callback (err, asciicast URL)
// → asciicast URL (promise)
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
