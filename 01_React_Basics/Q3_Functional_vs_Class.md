# Question 3: Functional Components vs Class Components

## Question
Compare functional components and class components. When would you use each?

## Answer

Both functional and class components are valid in React. However, functional components with Hooks are now the preferred approach.

### Functional Components

**Definition:**
```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// OR using arrow function
const Welcome = (props) => {
  return <h1>Hello, {props.name}!</h1>;
};
```

### Class Components

**Definition:**
```jsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

### Comparison Table:

| Feature | Functional | Class |
|---------|-----------|-------|
| Syntax | Simpler, functions | More verbose, ES6 classes |
| State Management | useState Hook | this.state |
| Lifecycle | useEffect Hook | Lifecycle methods |
| Props | Function parameters | this.props |
| Bundle Size | Smaller | Larger |
| Performance | Better | Slightly slower |
| Learning Curve | Easier | Steeper |
| Testing | Easier | More complex |

### State Management Comparison:

**Functional Component with Hooks:**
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
```

**Class Component:**
```jsx
import React from 'react';

class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  render() {
    return (
      <div>
        <p>Count: {this.state.count}</p>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Increment
        </button>
      </div>
    );
  }
}
```

### Lifecycle Methods Comparison:

**Class Component:**
```jsx
class MyComponent extends React.Component {
  componentDidMount() {
    // Called after component mounts
    console.log('Component mounted');
  }

  componentDidUpdate(prevProps, prevState) {
    // Called after component updates
    console.log('Component updated');
  }

  componentWillUnmount() {
    // Called before component unmounts
    console.log('Component unmounting');
  }

  render() {
    return <div>Hello</div>;
  }
}
```

**Functional Component with Hooks:**
```jsx
import React, { useEffect } from 'react';

function MyComponent() {
  // componentDidMount & componentDidUpdate
  useEffect(() => {
    console.log('Component mounted or updated');

    // componentWillUnmount
    return () => {
      console.log('Component unmounting');
    };
  }, []); // Empty dependency array runs on mount only

  return <div>Hello</div>;
}
```

### When to Use Each:

**Use Functional Components (Recommended):**
- ✅ All new components
- ✅ Modern React applications (React 16.8+)
- ✅ When you need simpler syntax
- ✅ When you want smaller bundle size
- ✅ When Hooks are sufficient

**Use Class Components:**
- Legacy code bases that haven't migrated
- Error Boundaries (not yet available in functional components)
- When you need specific lifecycle control and state management

### Key Advantages of Functional Components:

1. **Simpler to understand and maintain**
2. **Better for code splitting**
3. **Easier to test**
4. **Easier to optimize**
5. **Smaller bundle size**
6. **Hooks allow code reuse without class syntax**

### Modern Best Practice:

```jsx
// This is the modern, recommended way
import React, { useState, useEffect } from 'react';

function MyComponent({ name }) {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log('Component mounted');
    return () => console.log('Component unmounting');
  }, []);

  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

export default MyComponent;
```
