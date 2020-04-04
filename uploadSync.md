Upload recorded asciicast to asciinema.org site.
> Alternatives: [upload], [uploadSync].

```javascript
asciinema.uploadSync(f);
// f: filename
// --> asciicast URL
```

```javascript
const asciinema = require('extra-asciinema');

asciinema.uploadSync('saved.cast');
// asciicast URL
```

### references

- [asciinema: Usage](https://asciinema.org/docs/usage)

[upload]: https://github.com/nodef/extra-asciinema/wiki/upload
[uploadSync]: https://github.com/nodef/extra-asciinema/wiki/uploadSync
