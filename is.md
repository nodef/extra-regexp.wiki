Produces accumulating values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [map], [filter], [reduce], [accumulate].

```javascript
iterable.accumulate(x, fn, [acc]);
// x:   an iterable
// fn:  reduce function (acc, v, i, x)
// acc: initial value
```

```javascript
const regexp = require('extra-regexp');

regexp.is(/[A-Z]/);
// true

regexp.is(0);
// false
```

### references

- [Data.List.scanl: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:scanl)
- [itertools.accumulate: Python](https://docs.python.org/3/library/itertools.html#itertools.accumulate)
- https://www.npmjs.com/package/is-regexp
- https://www.npmjs.com/package/is-regex
