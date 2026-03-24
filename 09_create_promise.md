# Create Promise

Create promises to wrap callback-based async operations in a cleaner API.

## Example
```js
function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
delay(200).then(() => console.log('done'));
```

## Concepts Covered
- new Promise executor
- resolve/reject


---
## Content Notes

### Creating Custom Promises

Sometimes you need to wrap callback-based APIs or create your own asynchronous operations. The Promise constructor allows you to create promises from scratch.

### Promise Constructor Syntax

```js
const promise = new Promise((resolve, reject) => {
  // Your async operation here
  // Call resolve(value) when successful
  // Call reject(error) when failed
});
```

### Basic Promise Creation

**Creating a delay function:**

```js
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`Waited ${ms}ms`);
    }, ms);
  });
}

delay(1000).then(message => console.log(message));
// Output after 1 second: Waited 1000ms
```

**Creating a promise that resolves or rejects:**

```js
function fetchUserData(userId) {
  return new Promise((resolve, reject) => {
    // Simulate API call
    setTimeout(() => {
      if (userId > 0) {
        resolve({ id: userId, name: 'John Doe' });
      } else {
        reject(new Error('Invalid user ID'));
      }
    }, 500);
  });
}

fetchUserData(1)
  .then(user => console.log(user))
  .catch(error => console.error(error));
```

### Wrapping Callback APIs

**Wrapping Node.js readFile:**

```js
const fs = require('fs');

function readFilePromise(filePath, encoding) {
  return new Promise((resolve, reject) => {
    fs.readFile(filePath, encoding, (err, data) => {
      if (err) {
        reject(err);
      } else {
        resolve(data);
      }
    });
  });
}

readFilePromise('data.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error('Failed to read:', err));
```

### Promise with Multiple Operations

```js
function performTasks() {
  return new Promise((resolve, reject) => {
    let completedTasks = 0;
    const totalTasks = 3;
    
    function taskComplete() {
      completedTasks++;
      if (completedTasks === totalTasks) {
        resolve('All tasks completed');
      }
    }
    
    setTimeout(taskComplete, 100);
    setTimeout(taskComplete, 200);
    setTimeout(taskComplete, 300);
  });
}

performTasks().then(result => console.log(result));
```

---
## Revision Notes
- Use `new Promise((resolve, reject) => {...})` to create custom promises.
- Call `resolve(value)` for success and `reject(error)` for failure.
- Always handle errors when wrapping callback APIs.
- The executor function runs immediately when the Promise is created.
- Use custom promises to modernize legacy callback-based code.
- Promises can only be resolved or rejected once.
