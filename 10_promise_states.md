# Promise States

Promises are pending at first and then become either fulfilled or rejected.

## Example
```js
const p = Promise.resolve(10);
p.then(v => console.log('value', v));
```

## Concepts Covered
- immutable state
- transition rules


---
## Content Notes

### Understanding Promise States

A Promise is always in one of three states: pending, fulfilled, or rejected. Once a Promise settles (fulfilled or rejected), its state cannot change.

### The Three States

**1. Pending**
The initial state when the Promise is created. The operation is still ongoing.

```js
const pendingPromise = new Promise((resolve, reject) => {
  // No immediate resolution
  // The promise stays pending until resolve() or reject() is called
});

console.log(pendingPromise); // Promise { <pending> }
```

**2. Fulfilled (Resolved)**
The operation completed successfully.

```js
const fulfilledPromise = Promise.resolve('Success!');
console.log(fulfilledPromise); // Promise { 'Success!' }

fulfilledPromise.then(value => console.log(value)); // Success!
```

**3. Rejected**
The operation failed.

```js
const rejectedPromise = Promise.reject(new Error('Failed!'));
console.log(rejectedPromise); // Promise { <rejected> Error: Failed! }

rejectedPromise.catch(err => console.error(err)); // Error: Failed!
```

### State Immutability

Once a Promise settles, its value and state cannot change:

```js
let resolveFunc;
const promise = new Promise((resolve) => {
  resolveFunc = resolve;
});

resolveFunc('First');
resolveFunc('Second'); // This has no effect

promise.then(value => console.log(value)); // Only 'First' is logged
```

### Checking Promise State

```js
function checkPromiseState(promise) {
  const t = {};
  return Promise.race([promise, t])
    .then(v => (v === t) ? 'pending' : 'fulfilled')
    .catch(() => 'rejected');
}

const p = Promise.resolve('done');
checkPromiseState(p).then(state => console.log(state)); // fulfilled
```

### Visual State Transition

```js
// Pending -> Fulfilled
new Promise((resolve) => {
  setTimeout(() => resolve('Done!'), 100);
});
// State changes: pending -> fulfilled

// Pending -> Rejected
new Promise((resolve, reject) => {
  setTimeout(() => reject(new Error('Fail!')), 100);
});
// State changes: pending -> rejected
```

---
## Revision Notes
- Promises have 3 states: pending, fulfilled, rejected.
- Pending is the initial state.
- Once settled (fulfilled/rejected), the state cannot change.
- A Promise can only transition once: pending -> fulfilled OR pending -> rejected.
- Use .then() to handle fulfilled state, .catch() for rejected state.
- State immutability ensures predictable async behavior.
