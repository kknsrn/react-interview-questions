# Question 2: What is useEffect Hook?

## Question
Explain the useEffect Hook, its dependencies, and cleanup functions.

## Answer

The `useEffect` Hook lets you perform side effects in functional components. It serves as a combination of `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount`.

### Syntax:

```jsx
useEffect(() => {
  // Effect code here
  
  return () => {
    // Cleanup code here (optional)
  };
}, [dependencies]);
```

### Parameters:

1. **Effect function** - Runs after render
2. **Dependency array** (optional):
   - Omitted: Effect runs after every render
   - Empty `[]`: Effect runs once on mount
   - With values: Effect runs when dependencies change

### Basic Examples:

#### 1. Effect on Mount Only:

```jsx
import React, { useState, useEffect } from 'react';

function DataFetcher() {
  const [data, setData] = useState(null);

  useEffect(() => {
    console.log('Component mounted');
    // Fetch data
    fetchData();
  }, []); // Empty dependency array

  const fetchData = async () => {
    const response = await fetch('/api/data');
    const result = await response.json();
    setData(result);
  };

  return <div>{data ? JSON.stringify(data) : 'Loading...'}</div>;
}
```

#### 2. Effect on Dependency Change:

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    console.log('Fetching user with ID:', userId);
    
    const fetchUser = async () => {
      const response = await fetch(`/api/users/${userId}`);
      const userData = await response.json();
      setUser(userData);
    };

    fetchUser();
  }, [userId]); // Re-runs when userId changes

  return <div>{user ? user.name : 'Loading...'}</div>;
}
```

#### 3. Effect on Every Render:

```jsx
function PageTitle({ title }) {
  useEffect(() => {
    document.title = title;
    console.log('Title updated to:', title);
  }); // No dependency array - runs after every render

  return <h1>{title}</h1>;
}
```

### Cleanup Function:

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);

    // Cleanup function - runs before effect runs again or component unmounts
    return () => {
      console.log('Cleaning up interval');
      clearInterval(interval);
    };
  }, []);

  return <div>Seconds: {seconds}</div>;
}
```

### Event Listener Example with Cleanup:

```jsx
function WindowResize() {
  const [windowSize, setWindowSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });

  useEffect(() => {
    const handleResize = () => {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight
      });
    };

    // Add event listener
    window.addEventListener('resize', handleResize);

    // Cleanup - remove event listener
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []);

  return (
    <div>
      Width: {windowSize.width}, Height: {windowSize.height}
    </div>
  );
}
```

### Multiple Effects:

```jsx
function ComplexComponent() {
  const [data, setData] = useState(null);
  const [count, setCount] = useState(0);

  // Effect 1: Fetch data on mount
  useEffect(() => {
    console.log('Fetching data');
    // fetch logic
  }, []);

  // Effect 2: Update count every second
  useEffect(() => {
    const timer = setInterval(() => {
      setCount(c => c + 1);
    }, 1000);

    return () => clearInterval(timer);
  }, []);

  // Effect 3: Log when data changes
  useEffect(() => {
    console.log('Data updated:', data);
  }, [data]);

  return <div>Count: {count}, Data: {data}</div>;
}
```

### Dependency Array Rules:

```jsx
// ❌ WRONG - Missing dependency, may cause stale closure
useEffect(() => {
  console.log('User:', user); // user used but not in dependencies
}, []);

// ✅ CORRECT
useEffect(() => {
  console.log('User:', user);
}, [user]);

// ✅ CORRECT - Dependencies are exhaustive
useEffect(() => {
  const timer = setTimeout(() => {
    console.log(name, age);
  }, 1000);

  return () => clearTimeout(timer);
}, [name, age]);
```

### Conditional Effect Execution:

```jsx
function ConditionalEffect({ shouldFetch, id }) {
  const [data, setData] = useState(null);

  useEffect(() => {
    if (!shouldFetch) return;

    const fetchData = async () => {
      const response = await fetch(`/api/item/${id}`);
      const result = await response.json();
      setData(result);
    };

    fetchData();
  }, [shouldFetch, id]);

  return <div>{data ? data.name : 'Not fetched'}</div>;
}
```

### Common Patterns:

**1. API Fetching Pattern:**
```jsx
function Posts() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchPosts = async () => {
      try {
        setLoading(true);
        const response = await fetch('/api/posts');
        const data = await response.json();
        setPosts(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchPosts();
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  return <div>{posts.map(post => <div key={post.id}>{post.title}</div>)}</div>;
}
```

**2. Debounced Search Pattern:**
```jsx
function SearchUsers({ onSearch }) {
  const [searchTerm, setSearchTerm] = useState('');

  useEffect(() => {
    const timer = setTimeout(() => {
      if (searchTerm) {
        onSearch(searchTerm);
      }
    }, 500); // 500ms debounce

    return () => clearTimeout(timer);
  }, [searchTerm, onSearch]);

  return (
    <input
      value={searchTerm}
      onChange={(e) => setSearchTerm(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

### Key Takeaways:

- Effects run **after** render
- Use `[]` for mount-only effects
- Include dependencies for proper effect re-runs
- Always clean up resources (timers, listeners, subscriptions)
- Effects are called in order they're defined
