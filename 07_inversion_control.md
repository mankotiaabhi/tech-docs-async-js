# Inversion of Control

Inversion of control means a library controls flow and user code provides callbacks.

## Example
```js
function runTask(callback) {
  setTimeout(() => callback('done'), 100);
}
runTask(result => console.log(result));
```

## Concepts Covered
- Callback registration
- Event-driven design


---
## Content Notes

### What is Inversion of Control?

Inversion of Control (IoC) is a design principle where the control flow of a program is inverted. Instead of your code calling a library, the library calls your code. This is fundamental to how callbacks and event-driven programming work in JavaScript.

### Understanding the Pattern

**Traditional Control Flow**

In traditional programming, your code controls the flow:

```js
function doWork() {
  console.log('Step 1');
  console.log('Step 2');
  console.log('Step 3');
}
doWork(); // Your code controls when things happen
```

**Inversion of Control**

With IoC, you provide callbacks that the library/framework calls:

```js
function runTask(callback) {
  // The library controls when to call your code
  setTimeout(() => callback('done'), 100);
}

// You provide the callback, but the library decides when to execute it
runTask(result => console.log(result));
```

### Common Examples of IoC

**1. Event Listeners**

```js
const button = document.querySelector('#myButton');

// You provide the handler, but the browser decides when to call it
button.addEventListener('click', () => {
  console.log('Button clicked!');
});
```

**2. Array Methods**

```js
const numbers = [1, 2, 3];

// You provide the callback, but forEach controls the iteration
numbers.forEach(num => console.log(num * 2));

// You provide the predicate, but filter controls which elements to keep
const evens = numbers.filter(num => num % 2 === 0);
```

**3. Callback-Based APIs**

```js
// Node.js file reading with IoC
const fs = require('fs');

// You provide the callback, fs controls when it's called
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  console.log('File content:', data);
});
```

### Benefits of IoC

1. **Decoupling**: Your code doesn't depend on implementation details
2. **Flexibility**: Easy to swap implementations
3. **Testability**: Easy to mock dependencies
4. **Reusability**: Same callback can be used with different triggers

### IoC in Frameworks

```js
// Express.js route handler - framework calls your code
const express = require('express');
const app = express();

// You define the route handler, Express decides when to call it
app.get('/users', (req, res) => {
  res.json({ users: [] });
});

app.listen(3000);
```

### Risks of IoC

```js
// Callback hell - too many nested callbacks due to IoC
loadUser(1, (user) => {
  loadPosts(user.id, (posts) => {
    loadComments(posts[0].id, (comments) => {
      // Deep nesting makes code hard to read and maintain
      console.log(comments);
    });
  });
});
```

---
## Revision Notes
- IoC means the library/framework controls when your code executes.
- Common examples: event listeners, array methods, callbacks.
- Benefits: decoupling, flexibility, testability, reusability.
- Risk: Callback hell can occur with nested callbacks.
- Promises and async/await help manage IoC more elegantly.
- Understanding IoC is crucial for working with JavaScript frameworks.
