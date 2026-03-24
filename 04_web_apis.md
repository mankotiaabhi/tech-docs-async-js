# Web APIs

Web APIs are provided by the browser or runtime and operate outside the JS call stack. They include DOM events, fetch, timers, and workers.

## Example
```js
window.addEventListener('load', () => console.log('loaded'));
```

## Concepts Covered
- Host environment APIs
- relationship with event loop


---
## Content Notes

### What Are Web APIs?

Web APIs are interfaces provided by the browser (or runtime environment like Node.js) that extend JavaScript's capabilities. They are not part of the JavaScript language itself but are made available by the host environment.

### Common Web APIs Categories

**1. DOM Manipulation APIs**

These allow interaction with HTML and CSS:

```js
// Querying elements
const element = document.getElementById('myId');
const elements = document.querySelectorAll('.myClass');

// Modifying content
element.textContent = 'New text';
element.innerHTML = '<span>New HTML</span>';

// Styling
element.style.backgroundColor = 'blue';
element.classList.add('active');
```

**2. Fetch API**

For making HTTP requests:

```js
// Basic fetch
fetch('https://jsonplaceholder.typicode.com/posts')
  .then(response => response.json())
  .then(data => console.log(data));

// Fetch with options
fetch('https://api.example.com/user', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer token123'
  },
  body: JSON.stringify({ name: 'Alice', age: 25 })
});
```

**3. Storage APIs**

```js
// LocalStorage - persists data
localStorage.setItem('username', 'John');
const username = localStorage.getItem('username');
localStorage.removeItem('username');

// SessionStorage - clears on tab close
sessionStorage.setItem('tempData', 'value');
```

**4. Geolocation API**

```js
navigator.geolocation.getCurrentPosition(
  (position) => {
    console.log('Latitude:', position.coords.latitude);
    console.log('Longitude:', position.coords.longitude);
  },
  (error) => console.error('Error getting location:', error)
);
```

**5. History API**

```js
// Navigate without page reload
history.pushState({ page: 1 }, 'Page 1', '/page1');
history.back(); // Go back
history.forward(); // Go forward
```

### Relationship with Event Loop

Web APIs work outside the JavaScript call stack:

```js
console.log('Start'); // 1. Executed immediately

setTimeout(() => {
  console.log('Timeout callback'); // 4. Executed after 1 second
}, 1000);

fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => console.log('Fetch complete')); // 3. Executed when fetch completes

console.log('End'); // 2. Executed immediately

// Execution order: Start -> End -> Fetch complete -> Timeout callback
```

---
## Revision Notes
- Web APIs are provided by the browser, not part of JavaScript core.
- They handle operations outside the JavaScript call stack.
- Common APIs: DOM, Fetch, Storage, Geolocation, History.
- Web APIs return control to the event loop when operations complete.
- Most Web APIs use callbacks or promises to handle results.
- They enable JavaScript to interact with the browser and external resources.
