## Promises Intro

A Promise is an object representing eventual completion or failure of an async operation.

### Example
```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve('success'), 100);
});
p.then(val => console.log(val)).catch(err => console.error(err));
```

### States
- **pending** — initial state, not settled.  
- **fulfilled** — operation completed successfully.  
- **rejected** — operation failed.

### Core Methods
- .then(onFulfilled, onRejected) — handles fulfilled value or rejection.  
- .catch(onRejected) — shorthand for .then(null, onRejected).  
- .finally(onFinally) — runs regardless of outcome.

### Creating & Consuming
- Wrap async work:
```js
function fetchData() {
  return new Promise((resolve, reject) => {
    asyncOp((err, res) => err ? reject(err) : resolve(res));
  });
}
```
- Chain:
```js
fetchData()
  .then(data => transform(data))
  .then(result => console.log(result))
  .catch(err => console.error(err));
```

### Composition Utilities
- Promise.all(iterable) — waits for all; rejects fast on any rejection.  
- Promise.allSettled(iterable) — waits for all; returns each outcome.  
- Promise.race(iterable) — settles with first settled promise.  
- Promise.any(iterable) — fulfills with first fulfilled; rejects if all reject.

### Error Handling Patterns
- Return or throw inside .then to pass errors to next .catch.  
- Use .catch at end of chain for centralized handling.  
- Avoid unhandled promise rejections.

### Converting callbacks
- Promisify callback APIs (manual or util.promisify in Node).

### Best Practices (short)
- Prefer Promises/async-await for clarity.  
- Use Promise.all for independent parallel work; use throttling for many concurrent tasks.  
- Always handle rejections (catch or top-level handler).