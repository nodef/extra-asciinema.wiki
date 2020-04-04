Print full output of recorded asciicast to a terminal.
> Alternatives: [cat], [catSync].

```javascript
asciinema.catSync(f);
// f: filename
// --> full output (including all escape sequences)
```

```javascript
const asciinema = require('extra-asciinema');

asciinema.catSync('saved.cast');
// output in "saved.cast" file
```

### references

- [asciinema: Usage](https://asciinema.org/docs/usage)

[cat]: https://github.com/nodef/extra-asciinema/wiki/cat
[catSync]: https://github.com/nodef/extra-asciinema/wiki/catSync
