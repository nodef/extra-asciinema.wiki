Upload recorded asciicast to asciinema.org site.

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
