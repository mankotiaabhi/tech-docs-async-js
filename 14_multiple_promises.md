## Multiple Promises

Manage parallel operations with Promise.all, Promise.race, Promise.allSettled, and Promise.any.

### Example
```js
Promise.all([Promise.resolve(1), Promise.resolve(2)])
  .then(values => console.log(values)) // [1, 2]
  .catch(err => console.error(err));
```

### Methods Overview
- Promise.all(iterable)  
  - Waits for all to fulfill; resolves with array of values in input order.  
  - Rejects immediately if any promise rejects (fast-fail).
- Promise.allSettled(iterable)  
  - Waits for all to settle; resolves with array of outcome objects: { status: 'fulfilled', value } or { status: 'rejected', reason }.
- Promise.race(iterable)  
  - Settles as soon as the first promise settles (fulfill or reject) with that outcome.
- Promise.any(iterable)  
  - Resolves with the first fulfilled value; rejects with AggregateError if all reject.

### Usage Patterns

- Parallel independent tasks (all)
```js
const urls = ['/a', '/b', '/c'];
const promises = urls.map(u => fetch(u).then(r => r.json()));
const results = await Promise.all(promises); // fails if any fetch rejects
```

- Parallel with partial failures (allSettled)
```js
const outcomes = await Promise.allSettled(promises);
outcomes.forEach(o => {
  if (o.status === 'fulfilled') handle(o.value);
  else handleError(o.reason);
});
```

- First response wins (race)
```js
const fast = await Promise.race([fetch('/a'), fetch('/b')]);
```

- First successful response (any)
```js
try {
  const firstGood = await Promise.any([fetch('/a'), fetch('/b')]);
} catch (err) {
  // AggregateError if all failed
}
```

### Error Handling Strategies
- Use Promise.all when you need every result; catch to handle any failure.  
- Use Promise.allSettled when you need results even if some fail.  
- Use Promise.race for timeouts or first-responder logic (combine with timeout promise).  
- Use Promise.any to get the first success and treat total failure explicitly.

### Throttling / Batching
- Avoid Promise.all for very large lists; it starts all tasks at once. Use concurrency limiters or create batches:
```js
async function batchMap(items, limit, fn) {
  const results = [];
  const pool = [];
  for (const item of items) {
    const p = fn(item).then(r => results.push(r));
    pool.push(p);
    if (pool.length >= limit) await Promise.race(pool);
    pool.splice(pool.indexOf(p), 1);
  }
  await Promise.all(pool);
  return results;
}
```

### Timeouts
- Combine with Promise.race for timeouts:
```js
function timeout(ms) {
  return new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), ms));
}
await Promise.race([fetch(url), timeout(5000)]);
```

### Best Practices (short)
- Choose the right combinator for the required semantics (all vs allSettled vs race vs any).  
- Limit concurrency for many independent tasks.  
- Handle rejections explicitly and prefer structured error handling (AggregateError or outcome inspection).