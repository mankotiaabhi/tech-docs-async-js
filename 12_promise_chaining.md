## Promise Chaining

Chain promises to process values sequentially.

### Example
```js
fetch('/a')
  .then(r => r.json())
  .then(a => fetch(`/b?x=${a.id}`))
  .then(r => r.json())
  .then(b => console.log(b))
  .catch(e => console.error(e));
```

### Concepts Covered
- **then returns a new Promise** — each .then receives the previous result and may return a value or another promise.  
- **Linear flow** — chains represent ordered steps; errors propagate down the chain to the nearest .catch.

### Notes / Patterns
- Return values become resolved values for the next .then.  
- Throwing inside .then rejects the chain and jumps to .catch.  
- To run independent async tasks in parallel, use Promise.all instead of chaining.  
- Use .finally(() => ...) for cleanup that should run regardless of success or failure.