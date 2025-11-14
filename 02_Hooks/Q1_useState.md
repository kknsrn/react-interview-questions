# Question 1: What is useState Hook?

## Question
Explain the useState Hook and provide practical examples.

## Answer

The `useState` Hook is a function that lets you add state to functional components. It's one of the most commonly used Hooks in React.

### Syntax:

```jsx
const [value, setValue] = useState(initialValue);
```

- **value**: Current state value
- **setValue**: Function to update the state
- **initialValue**: Initial value of the state (can be any data type)

### Basic Example:

```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default Counter;
```

### Multiple State Variables:

```jsx
function UserForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [age, setAge] = useState(0);

  return (
    <div>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter name"
      />
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Enter email"
      />
      <input
        type="number"
        value={age}
        onChange={(e) => setAge(Number(e.target.value))}
        placeholder="Enter age"
      />
    </div>
  );
}
```

### State with Objects:

```jsx
function Profile() {
  const [user, setUser] = useState({
    name: 'John',
    age: 30,
    email: 'john@example.com'
  });

  // Updating object state - must spread existing properties
  const updateName = (newName) => {
    setUser({
      ...user,
      name: newName
    });
  };

  return (
    <div>
      <p>Name: {user.name}</p>
      <p>Age: {user.age}</p>
      <button onClick={() => updateName('Jane')}>Update Name</button>
    </div>
  );
}
```

### State with Arrays:

```jsx
function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React' },
    { id: 2, text: 'Build a project' }
  ]);

  // Adding a new todo
  const addTodo = (text) => {
    setTodos([...todos, { id: Date.now(), text }]);
  };

  // Removing a todo
  const removeTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id));
  };

  // Updating a todo
  const updateTodo = (id, newText) => {
    setTodos(todos.map(todo =>
      todo.id === id ? { ...todo, text: newText } : todo
    ));
  };

  return (
    <div>
      {todos.map(todo => (
        <div key={todo.id}>
          <p>{todo.text}</p>
          <button onClick={() => removeTodo(todo.id)}>Delete</button>
        </div>
      ))}
    </div>
  );
}
```

### Lazy Initialization:

For expensive initial state computation, use a function:

```jsx
import React, { useState } from 'react';

function DataComponent() {
  // This function only runs once on mount
  const [data, setData] = useState(() => {
    console.log('Computing initial state...');
    // Expensive operation here
    return { value: Math.random() };
  });

  return <div>{data.value}</div>;
}
```

### Using Functional Update:

```jsx
function SmartCounter() {
  const [count, setCount] = useState(0);

  // Accessing previous state
  const increment = () => {
    setCount(prevCount => prevCount + 1);
  };

  const incrementTwice = () => {
    setCount(prevCount => prevCount + 1);
    setCount(prevCount => prevCount + 1);
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>Increment</button>
      <button onClick={incrementTwice}>Increment Twice</button>
    </div>
  );
}
```

### Important Rules:

1. **Only in functional components** - Cannot use in class components
2. **At top level** - Don't call Hooks inside loops, conditions, or nested functions
3. **State updates are asynchronous** - Updates may be batched
4. **Immutable updates** - Always create new objects/arrays when updating state

### Common Pitfall:

```jsx
// ❌ WRONG - Directly mutating state
const [user, setUser] = useState({ name: 'John' });
user.name = 'Jane'; // Don't do this!

// ✅ CORRECT - Create new object
setUser({ ...user, name: 'Jane' });
```

### Use Cases:

- Form input values
- Toggle states (modals, dropdowns)
- Lists of items
- Counters
- Loading states
- Error messages
- Any component-level data that needs to trigger re-renders
