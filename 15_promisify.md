## Promisify

Wrap Node-style callback APIs (err-first callbacks) into Promises to use modern async patterns.

### Example
```js
function promisify(fn) {
  return (...args) =>
    new Promise((resolve, reject) => {
      fn(...args, (err, result) => (err ? reject(err) : resolve(result)));
    });
}

// Usage:
// const readFilePromise = promisify(require('fs').readFile);
```

### Concepts Covered
- **Callback adapter:** convert (err, result) callbacks to Promise resolve/reject.  
- **Modern async usage:** enables .then/.catch chaining and async/await.

### Notes & Variations
- For functions that return multiple success values, resolve with an array or object:
```js
fn(...args, (err, a, b) => err ? reject(err) : resolve([a, b]));
```
- Node provides util.promisify for most cases:
```js
const { promisify } = require('util');
const readFilePromise = promisify(require('fs').readFile);
```
- Preserve this/context by using function wrappers if needed:
```js
function promisifyMethod(obj, methodName) {
  return (...args) =>
    new Promise((resolve, reject) => {
      obj[methodName](...args, (err, res) => (err ? reject(err) : resolve(res)));
    });
}
```

### Best Practices
- Prefer built-in Promise APIs (util.promisify) when available.  
- Ensure you handle rejections (.catch or try/catch with async/await).  
- Avoid promisifying functions that already return Promises.