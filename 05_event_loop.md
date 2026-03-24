# Event Loop

The event loop polls the task queues and moves callbacks onto the call stack when it is empty.

## Example
```js
console.log('one');
Promise.resolve().then(() => console.log('microtask'));
setTimeout(() => console.log('macrotask'), 0);
console.log('two');
```
Output: one, two, microtask, macrotask

## Concepts Covered
- Microtasks vs macrotasks
- Priority ordering


---
## Content Notes

### What is the Event Loop?

The event loop is the mechanism that allows JavaScript to perform non-blocking operations despite being single-threaded. It continuously checks for pending tasks and moves them to the call stack for execution.

### Task Queue Types

**1. Macrotask Queue (Callback Queue)**
Contains: setTimeout, setInterval, setImmediate (Node.js), I/O operations, UI rendering

**2. Microtask Queue**
Contains: Promises, queueMicrotask, MutationObserver

### Priority Order

```js
console.log('Script start');

setTimeout(() => console.log('setTimeout'), 0);
Promise.resolve().then(() => console.log('Promise 1'));
Promise.resolve().then(() => console.log('Promise 2'));

console.log('Script end');

// Output:
// Script start
// Script end
// Promise 1
// Promise 2
// setTimeout
```

### Event Loop Phases

1. **Execute synchronous code** - Run all code in call stack
2. **Process microtasks** - Run all promises until microtask queue is empty
3. **Process one macrotask** - Execute one callback from callback queue
4. **Repeat** - Go back to step 2

### Real World Example

```js
console.log('1');

setTimeout(() => {
  console.log('2');
  Promise.resolve().then(() => console.log('3'));
}, 0);

Promise.resolve().then(() => {
  console.log('4');
  setTimeout(() => console.log('5'), 0);
});

console.log('6');

// Output: 1, 6, 4, 2, 3, 5
```

### Starvation Prevention

```js
// Microtasks can starve macrotasks
function blockingMicrotask() {
  Promise.resolve().then(() => {
    console.log('Microtask running...');
    blockingMicrotask(); // Creates infinite loop of microtasks
  });
}
// This will prevent any setTimeout callbacks from running!
```

---
## Revision Notes
- Event Loop enables async operations in single-threaded JavaScript.
- Microtasks have higher priority than macrotasks.
- All microtasks are processed before the next macrotask.
- setTimeout(0) still runs after all promises resolve.
- Understanding event loop is crucial for debugging async code.
- Starvation: Too many microtasks can block macrotasks.
