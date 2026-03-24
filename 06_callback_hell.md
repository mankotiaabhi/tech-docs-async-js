## Callback Hell

Callback hell appears when asynchronous callbacks are deeply nested. It reduces readability and increases bugs.

### Example
```js
readFile('a.txt', (e, a) => {
  if (e) throw e;
  readFile('b.txt', (e, b) => {
    if (e) throw e;
    readFile('c.txt', (e, c) => {
      if (e) throw e;
      console.log(a, b, c);
    });
  });
});
```

### Concepts Covered
- Nested callbacks  
- Refactor with promises

---

### Problems with Callback Hell
- Deep nesting (hard to read)  
- Difficult error handling and flow control  
- Hard to reuse or test small units  
- Increased chance of forgotten callbacks or multiple callback invocations

### Refactoring Approaches

1) Promisify / use Promise-based APIs
```js
const { readFile } = require('fs').promises;

readFile('a.txt', 'utf8')
  .then(a => Promise.all([Promise.resolve(a), readFile('b.txt', 'utf8')]))
  .then(([a, b]) => Promise.all([Promise.resolve(a), Promise.resolve(b), readFile('c.txt', 'utf8')]))
  .then(([a, b, c]) => console.log(a, b, c))
  .catch(err => console.error(err));
```

2) async/await (cleanest for linear flow)
```js
const { readFile } = require('fs').promises;

async function readAll() {
  try {
    const a = await readFile('a.txt', 'utf8');
    const b = await readFile('b.txt', 'utf8');
    const c = await readFile('c.txt', 'utf8');
    console.log(a, b, c);
  } catch (err) {
    console.error(err);
  }
}
readAll();
```

3) Parallel reads when independent
```js
const { readFile } = require('fs').promises;

async function readAllParallel() {
  try {
    const [a, b, c] = await Promise.all([
      readFile('a.txt', 'utf8'),
      readFile('b.txt', 'utf8'),
      readFile('c.txt', 'utf8')
    ]);
    console.log(a, b, c);
  } catch (err) {
    console.error(err);
  }
}
readAllParallel();
```

4) Modularize callbacks (named functions) if using callbacks
```js
function handleC(err, c) {
  if (err) return console.error(err);
  console.log(this.a, this.b, c);
}

function readB(err, b) {
  if (err) return console.error(err);
  this.b = b;
  readFile('c.txt', 'utf8', handleC.bind(this));
}

function readA() {
  readFile('a.txt', 'utf8', function (err, a) {
    if (err) return console.error(err);
    this.a = a;
    readFile('b.txt', 'utf8', readB.bind(this));
  }.bind({}));
}
readA();
```

### Best Practices
- Prefer Promises / async-await for clarity.  
- Use Promise.all for independent parallel tasks.  
- Handle errors centrally with .catch or try/catch.  
- Limit concurrency with pools for many tasks.  
- Keep small functions single-responsibility to aid testing and reuse.

---