# Consuming Promises

Use then/catch/finally or async/await to consume promises.

## Example
```js
async function fetchData() {
  try {
    const response = await fetch('/api');
    const data = await response.json();
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
fetchData();
```

## Concepts Covered
- error handling
- async function implicit promise


---
## Content Notes

### Consuming Promises

Once you have a Promise, you need to consume it to get the result. JavaScript provides two main approaches: using .then()/.catch() or async/await syntax.

### Using .then() and .catch()

**Basic Promise Consumption:**

```js
const fetchData = () => {
  return fetch('https://api.example.com/data')
    .then(response => {
      if (!response.ok) {
        throw new Error('Network response was not ok');
      }
      return response.json();
    });
};

fetchData()
  .then(data => console.log('Data:', data))
  .catch(error => console.error('Error:', error));
```

**Chaining Multiple .then() calls:**

```js
getUser(1)
  .then(user => {
    console.log('User:', user);
    return getUserPosts(user.id);
  })
  .then(posts => {
    console.log('Posts:', posts);
    return getComments(posts[0].id);
  })
  .then(comments => {
    console.log('Comments:', comments);
  })
  .catch(error => console.error('Error in chain:', error));
```

### Using async/await

**Basic async/await:**

```js
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);
    const user = await response.json();
    console.log('User:', user);
    return user;
  } catch (error) {
    console.error('Failed to fetch user:', error);
    throw error;
  }
}

fetchUserData(1);
```

**Sequential async operations:**

```js
async function loadDashboard() {
  try {
    const user = await getUser();
    const posts = await getPosts(user.id);
    const comments = await getComments(posts[0].id);
    
    return { user, posts, comments };
  } catch (error) {
    console.error('Dashboard load failed:', error);
  }
}
```

**Parallel async operations with Promise.all:**

```js
async function loadDashboardParallel() {
  try {
    const [user, posts, notifications] = await Promise.all([
      getUser(),
      getPosts(),
      getNotifications()
    ]);
    
    return { user, posts, notifications };
  } catch (error) {
    console.error('Dashboard load failed:', error);
  }
}
```

### Async Functions Return Promises

```js
async function getNumber() {
  return 42; // Returns a Promise that resolves to 42
}

getNumber().then(num => console.log(num)); // 42

// Equivalent to:
function getNumberPromise() {
  return Promise.resolve(42);
}
```

### Error Handling Comparison

```js
// Using .catch()
fetchData()
  .then(data => processData(data))
  .then(result => saveResult(result))
  .catch(error => handleError(error));

// Using try/catch with async/await
async function processDataFlow() {
  try {
    const data = await fetchData();
    const result = await processData(data);
    await saveResult(result);
  } catch (error) {
    handleError(error);
  }
}
```

---
## Revision Notes
- Use .then() to handle resolved values and .catch() for errors.
- async/await makes async code look like synchronous code.
- async functions always return a Promise.
- Use try/catch with async/await for error handling.
- Promise chains allow sequential async operations.
- Promise.all() enables parallel async operations.
- Choose async/await for readability, .then() for simple one-off operations.
