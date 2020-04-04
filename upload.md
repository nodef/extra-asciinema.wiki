Upload recorded asciicast to asciinema.org site.
> Alternatives: [upload], [uploadSync].

```javascript
asciinema.upload(f, [fn]);
// f:  filename
// fn: callback (err, asciicast URL)
// --> asciicast URL
```

```javascript
const asciinema = require('extra-asciinema');

async function main() {
await asciinema.upload('saved.cast');
// asciicast URL
}
main();
```

### references

- [asciinema: Usage](https://asciinema.org/docs/usage)

[upload]: https://github.com/nodef/extra-asciinema/wiki/upload
[uploadSync]: https://github.com/nodef/extra-asciinema/wiki/uploadSync
