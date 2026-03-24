# Error Handling

Handle errors in async flows with catch or try/catch in async functions.

## Example
```js
Promise.reject(new Error('fail'))
  .catch(e => console.error('caught', e));
```

## Concepts Covered
- catch propagation
- final cleanup


---
## Content Notes

### Error Handling in Asynchronous JavaScript

Error handling is crucial in async code because errors don't propagate the same way as synchronous code. JavaScript provides multiple ways to handle errors in promises.

### Using .catch() Method

**Basic Error Handling:**

```js
fetch('https://api.example.com/data')
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => {
    console.error('Fetch error:', error.message);
  });
```

**Catching Errors in Promise Chains:**

```js
getUser(1)
  .then(user => getPosts(user.id))
  .then(posts => getComments(posts[0].id))
  .then(comments => console.log(comments))
  .catch(error => {
    // Catches any error in the chain
    console.error('Error in chain:', error);
  });
```

### Using try/catch with async/await

**Basic try/catch:**

```js
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);
    if (!response.ok) {
      throw new Error('Failed to fetch user');
    }
    const user = await response.json();
    return user;
  } catch (error) {
    console.error('Error:', error.message);
    // Re-throw if needed
    throw error;
  }
}
```

**Multiple try/catch blocks:**

```js
async function complexOperation() {
  let user;
  try {
    user = await getUser(1);
  } catch (error) {
    console.error('Failed to get user:', error);
    return null;
  }
  
  try {
    const posts = await getPosts(user.id);
    return posts;
  } catch (error) {
    console.error('Failed to get posts:', error);
    return [];
  }
}
```

### Error Propagation

```js
// Errors propagate down the chain until caught
Promise.resolve()
  .then(() => {
    throw new Error('First error');
  })
  .then(() => {
    // This won't execute
    console.log('Skipped');
  })
  .catch(error => {
    console.log('Caught:', error.message); // Caught: First error
    throw new Error('Second error');
  })
  .catch(error => {
    console.log('Caught again:', error.message); // Caught again: Second error
  });
```

### Final Cleanup with .finally()

```js
async function fetchWithCleanup() {
  try {
    const response = await fetch('/api/data');
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Fetch failed:', error);
  } finally {
    // Always executes, regardless of success or failure
    console.log('Cleanup: closing resources');
  }
}

// Using .finally() with promises
fetch('/api/data')
  .then(response => response.json())
  .catch(error => console.error(error))
  .finally(() => {
    console.log('Request completed');
  });
```

---
## Revision Notes
- Use .catch() to handle errors in promise chains.
- Use try/catch with async/await for synchronous-style error handling.
- Errors propagate down the chain until caught.
- .finally() runs regardless of success or failure.
- Always handle errors to prevent unhandled promise rejections.
- Re-throw errors if you want them to propagate further.
