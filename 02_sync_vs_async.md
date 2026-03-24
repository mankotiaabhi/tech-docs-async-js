## Synchronous vs Asynchronous

Synchronous code executes statements one after another, blocking until each completes. Asynchronous code schedules work for later so the main thread stays free.

### Example
```js
console.log('sync1');
setTimeout(() => console.log('async1'), 10);
console.log('sync2');
```
Output: sync1, sync2, async1

### Event loop (brief)
- Coordinates execution: runs the current task, then microtasks (Promises), then next macrotask (setTimeout, I/O).  
- Microtasks run immediately after the current task finishes.

### Callbacks
- Function passed to run later.
- Pros: simple API. Cons: nesting ("callback hell"), error handling complexity.
```js
fs.readFile('file.txt', (err, data) => {
  if (err) return console.error(err);
  console.log(data.toString());
});
```

### Promises
- Represent a future value: pending → fulfilled/rejected.
- Chainable, central error handling with .catch().
```js
readFilePromise('file.txt')
  .then(data => process(data))
  .catch(err => console.error(err));
```

### async / await
- Syntactic sugar over Promises for linear flow. Use try/catch for errors.
```js
async function run() {
  try {
    const data = await readFilePromise('file.txt');
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

### Parallel vs Sequential
- Sequential (one after another):
```js
const a = await fetchA();
const b = await fetchB(a);
```
- Parallel (start together):
```js
const [a, b] = await Promise.all([fetchA(), fetchB()]);
```

### Timeouts & Cancellation
- Use AbortController for cancellable fetches.  
- Timeout pattern:
```js
function timeout(ms) {
  return new Promise((_, reject) => setTimeout(() => reject(new Error('timeout')), ms));
}
await Promise.race([fetch(url), timeout(5000)]);
```

### Error handling patterns
- Callbacks: check error first.  
- Promises: .catch() or try/catch with async/await.  
- Avoid unhandled promise rejections.

### Practical tips
- Prefer Promises / async-await for readability.  
- Don’t block the main thread in browsers; use Web Workers for heavy CPU tasks.  
- For many concurrent tasks use throttling or a worker pool instead of Promise.all.  
- Always handle errors and timeouts.

### Common pitfalls
- setTimeout provides minimum delay; execution depends on event loop load.  
- Mixing callback and promise APIs without wrapping can cause bugs.  
- Heavy synchronous loops freeze the event loop.

### Quick Reference

| Concept | Example | Notes |
|---|---:|---|
| Callback | fs.readFile(path, cb) | Simple, can nest |
| Promise | fetch(url).then(...) | Chainable |
| async/await | await fetch(url) | Readable async |
| Event loop | microtasks before macrotasks | Promises → microtasks |

