# Asynchronous Methods

Common async APIs include setTimeout/setInterval, fetch, event listeners, and I/O methods.

## Example
```js
setTimeout(() => console.log('timer'), 100);
fetch('/api/data').then(r => r.json()).then(data => console.log(data));
```

## Concepts Covered
- Timers
- Fetch API
- Promises pattern


---
## Content Notes

### What Are Asynchronous Methods?

Asynchronous methods allow JavaScript to perform operations without blocking the main thread. Instead of waiting for an operation to complete, JavaScript continues executing other code and handles the result when it's ready.

### Types of Async Methods

**1. Timers - setTimeout and setInterval**

`setTimeout` runs code once after a specified delay:

```js
// Execute after 2 seconds
setTimeout(() => {
  console.log('This runs after 2 seconds');
}, 2000);

console.log('This runs immediately');
// Output: This runs immediately, This runs after 2 seconds
```

`setInterval` runs code repeatedly at specified intervals:

```js
// Execute every 1 second
const intervalId = setInterval(() => {
  console.log('Running every second');
}, 1000);

// Stop after 5 seconds
setTimeout(() => {
  clearInterval(intervalId);
  console.log('Interval stopped');
}, 5000);
```

**2. Fetch API**

The Fetch API is used to make network requests:

```js
// Basic GET request
fetch('https://api.example.com/users')
  .then(response => {
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));

// POST request with data
fetch('https://api.example.com/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ name: 'John', age: 30 }),
})
  .then(response => response.json())
  .then(data => console.log('User created:', data));
```

**3. Event Listeners**

DOM events are asynchronous by nature:

```js
// Click event listener
const button = document.querySelector('#myButton');
button.addEventListener('click', () => {
  console.log('Button was clicked!');
});

// Input event with debouncing
const input = document.querySelector('#search');
let timeoutId;
input.addEventListener('input', (e) => {
  clearTimeout(timeoutId);
  timeoutId = setTimeout(() => {
    console.log('Search for:', e.target.value);
    // Perform search here
  }, 300);
});
```

**4. File I/O (Node.js)**

Reading and writing files asynchronously:

```js
const fs = require('fs').promises;

async function readFileExample() {
  try {
    const data = await fs.readFile('file.txt', 'utf8');
    console.log('File content:', data);
  } catch (error) {
    console.error('Error reading file:', error);
  }
}

// Write file
async function writeFileExample() {
  try {
    await fs.writeFile('output.txt', 'Hello World!');
    console.log('File written successfully');
  } catch (error) {
    console.error('Error writing file:', error);
  }
}
```

### Promises Pattern

Async methods return promises that can be chained:

```js
// Chaining async operations
fetchUser(userId)
  .then(user => fetchUserPosts(user.id))
  .then(posts => fetchComments(posts[0].id))
  .then(comments => console.log(comments))
  .catch(error => console.error('Error in chain:', error));
```

---
## Revision Notes
- setTimeout executes code once after a delay; setInterval repeats execution.
- Fetch API returns a promise and requires .json() to parse JSON data.
- Event listeners wait for user actions or system events.
- Async methods use promises or callbacks to handle results.
- Always handle errors in async operations with .catch() or try/catch.
- Promise chains allow sequential async operations.
