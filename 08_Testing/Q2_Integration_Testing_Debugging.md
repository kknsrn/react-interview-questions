# Question 2: Integration Testing and Debugging

## Question
How do you write integration tests and debug React applications?

## Answer

Integration testing verifies that multiple components work together correctly. Debugging helps identify and fix issues.

### Integration Testing

#### Testing Multiple Components Together:

```jsx
// App.js
import React, { useState } from 'react';
import { TodoList } from './TodoList';
import { AddTodoForm } from './AddTodoForm';

export function TodoApp() {
  const [todos, setTodos] = useState([]);

  const addTodo = (title) => {
    setTodos([...todos, { id: Date.now(), title, completed: false }]);
  };

  const toggleTodo = (id) => {
    setTodos(todos.map(t =>
      t.id === id ? { ...t, completed: !t.completed } : t
    ));
  };

  const deleteTodo = (id) => {
    setTodos(todos.filter(t => t.id !== id));
  };

  return (
    <div>
      <h1>My Todos</h1>
      <AddTodoForm onAdd={addTodo} />
      <TodoList
        todos={todos}
        onToggle={toggleTodo}
        onDelete={deleteTodo}
      />
      <p>Total: {todos.length}</p>
    </div>
  );
}

// TodoApp.test.js
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { TodoApp } from './App';

describe('TodoApp Integration', () => {
  test('user can add, toggle, and delete todos', async () => {
    render(<TodoApp />);

    // Initial state - should show 0 todos
    expect(screen.getByText('Total: 0')).toBeInTheDocument();

    // Add a todo
    const input = screen.getByPlaceholderText(/add a new todo/i);
    const addButton = screen.getByRole('button', { name: /add/i });

    await userEvent.type(input, 'Learn React');
    await userEvent.click(addButton);

    // Todo should appear
    expect(screen.getByText('Learn React')).toBeInTheDocument();
    expect(screen.getByText('Total: 1')).toBeInTheDocument();

    // Toggle todo
    const checkbox = screen.getByRole('checkbox');
    await userEvent.click(checkbox);
    expect(checkbox).toBeChecked();

    // Delete todo
    const deleteButton = screen.getByRole('button', { name: /delete/i });
    await userEvent.click(deleteButton);

    // Todo should be removed
    expect(screen.queryByText('Learn React')).not.toBeInTheDocument();
    expect(screen.getByText('Total: 0')).toBeInTheDocument();
  });

  test('persists multiple todos', async () => {
    render(<TodoApp />);

    const input = screen.getByPlaceholderText(/add a new todo/i);
    const addButton = screen.getByRole('button', { name: /add/i });

    // Add multiple todos
    const todos = ['Learn React', 'Build a project', 'Deploy app'];

    for (const todo of todos) {
      await userEvent.type(input, todo);
      await userEvent.click(addButton);
    }

    // All todos should be visible
    todos.forEach(todo => {
      expect(screen.getByText(todo)).toBeInTheDocument();
    });

    expect(screen.getByText(`Total: ${todos.length}`)).toBeInTheDocument();
  });
});
```

#### Testing with Navigation:

```jsx
// App.js
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { HomePage } from './pages/HomePage';
import { AboutPage } from './pages/AboutPage';
import { Navigation } from './Navigation';

export function App() {
  return (
    <BrowserRouter>
      <Navigation />
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/about" element={<AboutPage />} />
      </Routes>
    </BrowserRouter>
  );
}

// App.test.js
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { BrowserRouter } from 'react-router-dom';
import { App } from './App';

// Wrapper component for tests
function AppWrapper() {
  return (
    <BrowserRouter>
      <App />
    </BrowserRouter>
  );
}

describe('App Navigation', () => {
  test('navigates between pages', async () => {
    render(<AppWrapper />);

    // Should start on home page
    expect(screen.getByText(/welcome/i)).toBeInTheDocument();

    // Click about link
    const aboutLink = screen.getByRole('link', { name: /about/i });
    await userEvent.click(aboutLink);

    // Should be on about page
    expect(screen.getByText(/about us/i)).toBeInTheDocument();

    // Click home link
    const homeLink = screen.getByRole('link', { name: /home/i });
    await userEvent.click(homeLink);

    // Should be back on home page
    expect(screen.getByText(/welcome/i)).toBeInTheDocument();
  });
});
```

#### Testing with Redux:

```jsx
// store.js
import { createSlice, configureStore } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => { state.value += 1; },
    decrement: state => { state.value -= 1; }
  }
});

export const { increment, decrement } = counterSlice.actions;
export const store = configureStore({
  reducer: { counter: counterSlice.reducer }
});

// Counter.js
import { useDispatch, useSelector } from 'react-redux';
import { increment, decrement } from './store';

export function Counter() {
  const count = useSelector(state => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}

// Counter.test.js
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Provider } from 'react-redux';
import { Counter } from './Counter';
import { store } from './store';

describe('Counter with Redux', () => {
  test('increments and decrements count', async () => {
    render(
      <Provider store={store}>
        <Counter />
      </Provider>
    );

    const incrementBtn = screen.getByRole('button', { name: /\+/i });
    const decrementBtn = screen.getByRole('button', { name: /-/i });

    await userEvent.click(incrementBtn);
    expect(screen.getByText('Count: 1')).toBeInTheDocument();

    await userEvent.click(incrementBtn);
    expect(screen.getByText('Count: 2')).toBeInTheDocument();

    await userEvent.click(decrementBtn);
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });
});
```

---

### Debugging React Applications

#### 1. React DevTools

```jsx
// Install Chrome extension: React DevTools
// Features:
// - Inspect component hierarchy
// - View props and state
// - Track re-renders
// - Profile performance
// - Debug hooks
```

#### 2. Console Logging and Debugging

```jsx
function MyComponent() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log('Component mounted or count changed:', count);
    
    return () => {
      console.log('Cleanup');
    };
  }, [count]);

  useEffect(() => {
    // Detailed logging
    console.group('State Update');
    console.log('Old count:', count);
    console.log('Timestamp:', new Date().toISOString());
    console.groupEnd();
  }, [count]);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

#### 3. Breakpoints and Step Debugging

```jsx
// Open DevTools > Sources tab
function DebugExample() {
  const [value, setValue] = useState('');

  const handleChange = (e) => {
    console.log('handleChange called'); // Breakpoint here
    setValue(e.target.value);
  };

  useEffect(() => {
    console.log('Value changed to:', value); // Breakpoint here
  }, [value]);

  return <input onChange={handleChange} value={value} />;
}
```

#### 4. React Profiler

```jsx
import { Profiler } from 'react';

function onRenderCallback(
  id, // Component identifier
  phase, // "mount" or "update"
  actualDuration, // Time spent rendering
  baseDuration, // Estimated time to render
  startTime, // When React started rendering
  commitTime, // When commit was processed
  interactions // Set of interactions
) {
  console.log(`${id} (${phase}) took ${actualDuration}ms`);
}

export function App() {
  return (
    <Profiler id="App" onRender={onRenderCallback}>
      <MyComponent />
    </Profiler>
  );
}
```

#### 5. Error Boundary for Debugging

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    // Log error details for debugging
    console.error('Error caught:', error);
    console.error('Error info:', errorInfo);
    // Send to error tracking service
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h1>Something went wrong</h1>
          <details style={{ whiteSpace: 'pre-wrap' }}>
            {this.state.error?.toString()}
          </details>
        </div>
      );
    }

    return this.props.children;
  }
}

export { ErrorBoundary };
```

#### 6. Custom Hook for Debugging

```jsx
// useDebug.js
import { useEffect, useRef } from 'react';

export function useDebug(name, value) {
  const prevValue = useRef();

  useEffect(() => {
    console.log(`${name}:`, {
      previous: prevValue.current,
      current: value,
      changed: prevValue.current !== value
    });
    prevValue.current = value;
  }, [value, name]);
}

// Usage
function MyComponent() {
  const [count, setCount] = useState(0);
  useDebug('Count', count); // Logs count changes

  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

#### 7. Network Debugging

```jsx
// Mock interceptor for debugging API calls
export function useApiLogger() {
  useEffect(() => {
    const originalFetch = window.fetch;

    window.fetch = function(...args) {
      console.log('Fetch called:', args[0]);
      
      return originalFetch.apply(this, args)
        .then(response => {
          console.log('Response:', response.status, response.statusText);
          return response;
        })
        .catch(error => {
          console.error('Fetch error:', error);
          throw error;
        });
    };

    return () => {
      window.fetch = originalFetch;
    };
  }, []);
}
```

### Common Debugging Scenarios

```jsx
// 1. Why is component re-rendering?
function WhyRerender() {
  useEffect(() => {
    console.log('Re-render detected');
  });

  return <div>Content</div>;
}

// 2. Why is effect not running?
function EffectNotRunning() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log('Effect running'); // Check if this logs
  }, [count]); // Check dependencies

  return <button onClick={() => setCount(count + 1)}>Click: {count}</button>;
}

// 3. State not updating?
function StateNotUpdating() {
  const [user, setUser] = useState(null);

  const updateUser = (newUser) => {
    // ❌ Wrong - direct mutation
    // user.name = newUser.name;

    // ✅ Correct - create new object
    setUser({ ...user, ...newUser });
  };

  return <div>{user?.name}</div>;
}
```

### Key Takeaways:

- Use React DevTools for component inspection
- Console logging for tracing execution flow
- Breakpoints for step-by-step debugging
- Profiler to identify performance bottlenecks
- Error Boundaries to catch and log errors
- Custom hooks for reusable debug logic
- Network tab for API debugging
