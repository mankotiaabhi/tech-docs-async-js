## Promise Methods

Use built-in methods for quick promise creation and composition.

### Example
```js
Promise.resolve(123).then(console.log);
Promise.reject(new Error('err')).catch(console.error);
```

### Core Static Methods
- Promise.resolve(value) — returns a promise resolved with value (or adopts a thenable).  
- Promise.reject(reason) — returns a rejected promise.

### Composition Utilities
- Promise.all(iterable) — resolves with an array of values when all input promises fulfill; rejects immediately if any rejects.  
- Promise.allSettled(iterable) — resolves after all settle with array of { status, value/reason } objects.  
- Promise.race(iterable) — settles with the first settled promise (fulfill or reject).  
- Promise.any(iterable) — resolves with the first fulfilled value; rejects with AggregateError if all reject.

### Creation Helpers
- new Promise((resolve, reject) => { ... }) — create custom async logic.  
- Promise.resolve().then(...) — schedule microtask to run code after current tick.

### Error Handling Patterns
- Use Promise.reject to create a rejected promise for testing or control flow.  
- Chain .catch for centralized error handling; thrown errors in .then propagate to the next .catch.  
- Handle AggregateError when using Promise.any.

### Common Uses
- Wrap synchronous values for uniform API: Promise.resolve(42).  
- Create quick failed flows: return Promise.reject(new Error('bad')).  
- Coordinate parallel tasks: Promise.all([...]) or handle partial failures with Promise.allSettled.  
- Implement timeouts with Promise.race([task, timeoutPromise]).

### Quick Examples
```js
// Promise.all
Promise.all([fetch('/a'), fetch('/b')]).then(([ra, rb]) => {/*...*/});

// Promise.allSettled
Promise.allSettled([p1, p2]).then(results => results.forEach(r => {
  if (r.status === 'fulfilled') console.log(r.value);
  else console.error(r.reason);
}));

// Promise.race for timeout
const timeout = ms => new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), ms));
Promise.race([fetch(url), timeout(5000)]).catch(console.error);

// Promise.any
Promise.any([p1, p2])
  .then(firstSuccess => console.log(firstSuccess))
  .catch(err => console.error('All failed', err)); // err is AggregateError
```

### Best Practices (short)
- Use the right combinator for required semantics.  
- Avoid starting huge numbers of concurrent promises without throttling.  
- Always handle rejections.