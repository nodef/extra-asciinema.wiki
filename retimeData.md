Updates time in asciicast data.
> Alternatives: [retime], [retimeSync], [retimeData].

```javascript
asciinema.retimeData(d, o, [o.input], [o.inputRate], [o.inputDelay], [o.outputRate], [o.outputDelay], [o.delay]);
// d:             asciicast data
// o:             options
// .input:        input text
// .inputRate:    input rate (0.1s)
// .inputDelay:   input delay (1s)
// .outputRate:   output rate (0.1s)
// .outputDelay:  output delay (0.1s)
// .delay:        initial delay (0s)
// --> updated asciicast data
```

```javascript
const asciinema = require('extra-asciinema');
const fs = require('fs');

var d = fs.readFileSync('saved.cast', 'utf8');
d = asciinema.retimeData(d, {inputDelay: 2});
fs.writeFileSync('saved.cast', d);
// "saved.cast" is updated
```

### references

- [asciinema: Usage](https://asciinema.org/docs/usage)

[retime]: https://github.com/nodef/extra-asciinema/wiki/retime
[retimeSync]: https://github.com/nodef/extra-asciinema/wiki/retimeSync
[retimeData]: https://github.com/nodef/extra-asciinema/wiki/retimeData
