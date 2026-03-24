# How JavaScript Executes Code

JavaScript is single-threaded and uses a **Call Stack** to execute code.

**Core components:**
- Call Stack
- Web APIs (browser)
- Callback Queue (macrotask)
- Microtask Queue (Promises)
- Event Loop

**Flow:**
1. Code enters Call Stack
2. Async tasks go to Web APIs
3. Completed tasks move to queues
4. Event Loop pushes tasks back to Call Stack when it's empty

---
## Content Notes
- JavaScript uses one call stack for execution.
- Event loop coordinates call stack, Web APIs, callback queue, microtask queue.
- Synchronous code executes first; asynchronous tasks are deferred.

---
## Revision Notes
- Added revision notes for quick review.
- Summarize key topic definitions and behavior in each lesson.
- Use these points to verify understanding before quiz/assessment.

---
## Content Notes

### Understanding the JavaScript Execution Model

JavaScript is single-threaded, meaning it can only execute one piece of code at a time. To handle this limitation while still supporting asynchronous operations, JS uses an event-driven architecture.

### Key Components Explained

**1. Call Stack**
The call stack is a data structure that keeps track of function execution. When a function is called, it's pushed onto the stack. When it completes, it's popped off.

```js
function first() {
  console.log('First');
  second();
}
function second() {
  console.log('Second');
  third();
}
function third() {
  console.log('Third');
}
first();
// Output: First, Second, Third
// Execution order: first() -> second() -> third()
```

**2. Web APIs**
These are browser-provided interfaces that operate outside the JS engine. When you call setTimeout or fetch, the browser handles the timer/network request while JS continues running other code.

```js
console.log('Start');
setTimeout(() => console.log('Timer done'), 1000);
console.log('End');
// Output: Start, End, Timer done (after 1 second)
```

**3. Callback Queue (Macrotask Queue)**
Contains callbacks from setTimeout, setInterval, DOM events, and I/O operations.

```js
setTimeout(() => console.log('Timeout 1'), 0);
setTimeout(() => console.log('Timeout 2'), 0);
// Both go to callback queue and execute in order
```

**4. Microtask Queue**
Contains promises and MutationObserver callbacks. This queue has higher priority than the callback queue.

```js
Promise.resolve().then(() => console.log('Promise 1'));
Promise.resolve().then(() => console.log('Promise 2'));
// Microtasks execute before macrotasks
```

**5. Event Loop**
Continuously checks if the call stack is empty, then pushes tasks from queues to the stack.

### Execution Flow Example

```js
console.log('1'); // Synchronous - goes to call stack
setTimeout(() => console.log('2'), 0); // Async - goes to Web API, then callback queue
Promise.resolve().then(() => console.log('3')); // Async - goes to microtask queue
console.log('4'); // Synchronous
// Output: 1, 4, 3, 2
```

---
## Revision Notes
- JavaScript is single-threaded with one call stack.
- Call Stack executes code in LIFO (Last In First Out) order.
- Web APIs handle async operations outside the JS engine.
- Microtasks (Promises) execute before macrotasks (setTimeout).
- Event Loop coordinates between all components.
- Synchronous code always executes before any async code.
