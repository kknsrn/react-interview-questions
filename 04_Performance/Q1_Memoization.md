# Question 1: Memoization and React.memo

## Question
Explain memoization and how React.memo prevents unnecessary re-renders.

## Answer

Memoization is an optimization technique where a component only re-renders if its props have changed. React.memo is a higher-order component that helps prevent unnecessary re-renders.

### Basic React.memo Example:

```jsx
import React, { useState } from 'react';

// Without React.memo
function Counter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('John');

  console.log('Counter rendered');

  return (
    <div>
      <p>Count: {count}</p>
      <p>Name: {name}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setName('Jane')}>Change Name</button>
      
      <UserCard user={{ id: 1, name }} />
    </div>
  );
}

// Without React.memo, UserCard re-renders every time Counter re-renders
function UserCard({ user }) {
  console.log('UserCard rendered');
  return <div>User: {user.name}</div>;
}

// ✅ With React.memo - only re-renders if user prop changes
const MemoizedUserCard = React.memo(function UserCard({ user }) {
  console.log('UserCard rendered');
  return <div>User: {user.name}</div>;
});

function BetterCounter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('John');

  return (
    <div>
      <p>Count: {count}</p>
      <p>Name: {name}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setName('Jane')}>Change Name</button>
      
      <MemoizedUserCard user={{ id: 1, name }} />
    </div>
  );
}
```

### Problem with React.memo and Objects:

```jsx
// ❌ Problem: user object is created every render
// React.memo can't detect that it's the "same" object

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      {/* user object is new every render, so Child re-renders every time */}
      <MemoChild user={{ id: 1, name: 'John' }} />
    </div>
  );
}

const MemoChild = React.memo(function Child({ user }) {
  console.log('Child rendered');
  return <div>{user.name}</div>;
});

// ✅ Solution: Memoize the object or use useMemo
import { useMemo } from 'react';

function BetterParent() {
  const [count, setCount] = useState(0);

  const user = useMemo(() => ({ id: 1, name: 'John' }), []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <MemoChild user={user} />
    </div>
  );
}
```

### Custom Comparison Function:

```jsx
// Deep comparison for props
const MemoizedUserList = React.memo(
  function UserList({ users }) {
    return (
      <ul>
        {users.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    );
  },
  // Custom comparison
  (prevProps, nextProps) => {
    // Return true if props are equal (don't re-render)
    // Return false if props are different (re-render)
    return JSON.stringify(prevProps) === JSON.stringify(nextProps);
  }
);

// Or use a library for deep comparison
import { isEqual } from 'lodash';

const BetterMemoizedUserList = React.memo(
  function UserList({ users }) {
    return (
      <ul>
        {users.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    );
  },
  (prevProps, nextProps) => isEqual(prevProps, nextProps)
);
```

---

## useMemo and useCallback Hooks

### useMemo - Memoize Expensive Computations:

```jsx
import React, { useState, useMemo } from 'react';

function DataProcessor({ data }) {
  const [count, setCount] = useState(0);

  // ❌ Without useMemo - recalculates every render
  // const processedData = expensiveOperation(data);

  // ✅ With useMemo - only recalculates when data changes
  const processedData = useMemo(() => {
    console.log('Processing data...');
    return expensiveOperation(data);
  }, [data]);

  function expensiveOperation(arr) {
    // Simulate expensive computation
    let sum = 0;
    for (let i = 0; i < 1000000000; i++) {
      sum += i;
    }
    return arr.map(item => item * 2);
  }

  return (
    <div>
      <p>Processed: {processedData.join(', ')}</p>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>
    </div>
  );
}
```

### useCallback - Memoize Functions:

```jsx
import React, { useState, useCallback } from 'react';

function Parent() {
  const [count, setCount] = useState(0);

  // ❌ Without useCallback - new function every render
  // const handleClick = () => console.log('Clicked');

  // ✅ With useCallback - same function reference
  const handleClick = useCallback(() => {
    console.log('Clicked');
  }, []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <MemoChild onClick={handleClick} />
    </div>
  );
}

const MemoChild = React.memo(function Child({ onClick }) {
  console.log('Child rendered');
  return <button onClick={onClick}>Click Me</button>;
});
```

### Real-World Example: Todo List Performance:

```jsx
function TodoApp() {
  const [todos, setTodos] = useState([
    { id: 1, title: 'Learn React', completed: false },
    { id: 2, title: 'Build a project', completed: false }
  ]);
  const [filter, setFilter] = useState('all');

  // Memoize the filtered list
  const filteredTodos = useMemo(() => {
    console.log('Filtering todos...');
    return todos.filter(todo => {
      if (filter === 'completed') return todo.completed;
      if (filter === 'active') return !todo.completed;
      return true;
    });
  }, [todos, filter]);

  // Memoize callback
  const toggleTodo = useCallback((id) => {
    setTodos(prevTodos =>
      prevTodos.map(todo =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  }, []);

  const addTodo = useCallback((title) => {
    setTodos(prevTodos => [
      ...prevTodos,
      { id: Date.now(), title, completed: false }
    ]);
  }, []);

  return (
    <div>
      <h1>Todos</h1>
      <Filter value={filter} onChange={setFilter} />
      <TodoList todos={filteredTodos} onToggle={toggleTodo} />
      <AddTodoForm onAdd={addTodo} />
    </div>
  );
}

const Filter = React.memo(function Filter({ value, onChange }) {
  console.log('Filter rendered');
  return (
    <div>
      <label>
        <input
          type="radio"
          checked={value === 'all'}
          onChange={() => onChange('all')}
        />
        All
      </label>
      <label>
        <input
          type="radio"
          checked={value === 'active'}
          onChange={() => onChange('active')}
        />
        Active
      </label>
      <label>
        <input
          type="radio"
          checked={value === 'completed'}
          onChange={() => onChange('completed')}
        />
        Completed
      </label>
    </div>
  );
});

const TodoList = React.memo(function TodoList({ todos, onToggle }) {
  console.log('TodoList rendered');
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem key={todo.id} todo={todo} onToggle={onToggle} />
      ))}
    </ul>
  );
});

const TodoItem = React.memo(function TodoItem({ todo, onToggle }) {
  console.log('TodoItem rendered:', todo.id);
  return (
    <li>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
      />
      <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
        {todo.title}
      </span>
    </li>
  );
});

function AddTodoForm({ onAdd }) {
  const [input, setInput] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    if (input.trim()) {
      onAdd(input);
      setInput('');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="Add a todo..."
      />
      <button type="submit">Add</button>
    </form>
  );
}
```

### Performance Comparison Table:

| Technique | Use Case | Cost |
|-----------|----------|------|
| React.memo | Prevent child re-renders | Shallow prop comparison |
| useMemo | Expensive computations | Memory for cached value |
| useCallback | Function identity | Memory for cached function |
| useState | Local state | Re-render cost |

### When to Optimize:

```jsx
// ❌ Don't over-optimize
const OptimizedButton = React.memo(function Button({ label }) {
  return <button>{label}</button>;
});

// ✅ Optimize when:
// - Component renders frequently
// - Component has heavy computation
// - Component passes references to children
// - Component is pure (same props = same output)
```

### Key Takeaways:

1. **React.memo** - Prevents re-renders when props don't change
2. **useMemo** - Caches expensive computations
3. **useCallback** - Caches function references
4. Don't optimize prematurely - measure first
5. Use React DevTools Profiler to identify bottlenecks
6. Memoization has memory overhead - use judiciously
