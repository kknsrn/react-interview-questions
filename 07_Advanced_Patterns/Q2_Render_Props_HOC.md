# Question 2: Render Props and Higher-Order Components

## Question
Explain Render Props and Higher-Order Components (HOC) patterns.

## Answer

These are advanced patterns for sharing component logic. While Hooks are now preferred, understanding these patterns is still valuable.

### Render Props Pattern

Render Props is a technique for sharing code between components using a prop that is a function.

#### Basic Example:

```jsx
// Component that provides some logic
function MouseTracker({ render }) {
  const [position, setPosition] = React.useState({ x: 0, y: 0 });

  const handleMouseMove = (e) => {
    setPosition({ x: e.clientX, y: e.clientY });
  };

  return (
    <div onMouseMove={handleMouseMove} style={{ height: '100vh' }}>
      {render(position)}
    </div>
  );
}

// Usage
function App() {
  return (
    <MouseTracker
      render={({ x, y }) => (
        <div>
          <p>Mouse position: ({x}, {y})</p>
        </div>
      )}
    />
  );
}

// Can also use children as render prop
function BetterMouseTracker({ children }) {
  const [position, setPosition] = React.useState({ x: 0, y: 0 });

  const handleMouseMove = (e) => {
    setPosition({ x: e.clientX, y: e.clientY });
  };

  return (
    <div onMouseMove={handleMouseMove} style={{ height: '100vh' }}>
      {children(position)}
    </div>
  );
}

// Usage with children
function BetterApp() {
  return (
    <BetterMouseTracker>
      {({ x, y }) => (
        <div>
          <p>Mouse position: ({x}, {y})</p>
        </div>
      )}
    </BetterMouseTracker>
  );
}
```

#### DataFetcher Render Prop:

```jsx
function DataFetcher({ url, render, renderLoading, renderError }) {
  const [data, setData] = React.useState(null);
  const [loading, setLoading] = React.useState(true);
  const [error, setError] = React.useState(null);

  React.useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err);
        setLoading(false);
      });
  }, [url]);

  if (loading) return renderLoading?.() || <div>Loading...</div>;
  if (error) return renderError?.(error) || <div>Error: {error.message}</div>;
  return render(data);
}

// Usage
function UserList() {
  return (
    <DataFetcher
      url="/api/users"
      renderLoading={() => <div className="spinner">Loading users...</div>}
      renderError={(error) => <div>Failed to load: {error.message}</div>}
      render={(users) => (
        <ul>
          {users.map(user => (
            <li key={user.id}>{user.name}</li>
          ))}
        </ul>
      )}
    />
  );
}
```

#### Form Validation Render Prop:

```jsx
function FormValidator({ initialValues, validate, onSubmit, render }) {
  const [values, setValues] = React.useState(initialValues);
  const [errors, setErrors] = React.useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues(prev => ({ ...prev, [name]: value }));

    // Validate on change
    const error = validate[name]?.(value);
    setErrors(prev => ({
      ...prev,
      [name]: error
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    // Validate all fields
    const newErrors = {};
    Object.keys(values).forEach(field => {
      const error = validate[field]?.(values[field]);
      if (error) newErrors[field] = error;
    });

    setErrors(newErrors);

    if (Object.keys(newErrors).length === 0) {
      onSubmit(values);
    }
  };

  return render({
    values,
    errors,
    handleChange,
    handleSubmit
  });
}

// Usage
function LoginForm() {
  return (
    <FormValidator
      initialValues={{ email: '', password: '' }}
      validate={{
        email: (value) => !value ? 'Email required' : '',
        password: (value) => value.length < 8 ? 'Min 8 chars' : ''
      }}
      onSubmit={(values) => console.log('Submit:', values)}
      render={({ values, errors, handleChange, handleSubmit }) => (
        <form onSubmit={handleSubmit}>
          <input
            name="email"
            value={values.email}
            onChange={handleChange}
            placeholder="Email"
          />
          {errors.email && <span>{errors.email}</span>}

          <input
            name="password"
            type="password"
            value={values.password}
            onChange={handleChange}
            placeholder="Password"
          />
          {errors.password && <span>{errors.password}</span>}

          <button type="submit">Login</button>
        </form>
      )}
    />
  );
}
```

---

### Higher-Order Components (HOC)

A HOC is a function that takes a component and returns an enhanced version of it.

#### Basic Example:

```jsx
// HOC that provides theme
function withTheme(Component) {
  return function ThemedComponent(props) {
    const [theme, setTheme] = React.useState('light');

    const toggleTheme = () => {
      setTheme(prev => prev === 'light' ? 'dark' : 'light');
    };

    return (
      <Component
        {...props}
        theme={theme}
        toggleTheme={toggleTheme}
      />
    );
  };
}

// Component that uses theme
function MyComponent({ theme, toggleTheme }) {
  return (
    <div className={`component ${theme}`}>
      <p>Current theme: {theme}</p>
      <button onClick={toggleTheme}>Toggle Theme</button>
    </div>
  );
}

// Apply HOC
const ThemedMyComponent = withTheme(MyComponent);

// Usage
function App() {
  return <ThemedMyComponent />;
}
```

#### Authentication HOC:

```jsx
function withAuth(Component) {
  return function ProtectedComponent(props) {
    const [user, setUser] = React.useState(null);
    const [loading, setLoading] = React.useState(true);

    React.useEffect(() => {
      // Check if user is authenticated
      checkAuthStatus().then(userData => {
        if (userData) {
          setUser(userData);
        }
        setLoading(false);
      });
    }, []);

    if (loading) return <div>Loading...</div>;

    if (!user) {
      return <div>Please log in</div>;
    }

    return <Component {...props} user={user} />;
  };
}

// Protected component
function Dashboard({ user }) {
  return <h1>Welcome, {user.name}!</h1>;
}

const ProtectedDashboard = withAuth(Dashboard);

// Usage
function App() {
  return <ProtectedDashboard />;
}
```

#### Data Fetching HOC:

```jsx
function withDataFetching(url) {
  return function(Component) {
    return function DataFetchingComponent(props) {
      const [data, setData] = React.useState(null);
      const [loading, setLoading] = React.useState(true);
      const [error, setError] = React.useState(null);

      React.useEffect(() => {
        fetch(url)
          .then(res => res.json())
          .then(data => {
            setData(data);
            setLoading(false);
          })
          .catch(err => {
            setError(err);
            setLoading(false);
          });
      }, []);

      return (
        <Component
          {...props}
          data={data}
          loading={loading}
          error={error}
        />
      );
    };
  };
}

// Usage
function PostList({ data, loading, error }) {
  if (loading) return <div>Loading posts...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <ul>
      {data.map(post => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}

const PostListWithData = withDataFetching('/api/posts')(PostList);

function App() {
  return <PostListWithData />;
}
```

#### Composition HOC:

```jsx
// Combining multiple HOCs
function withLogger(Component) {
  return function LoggedComponent(props) {
    React.useEffect(() => {
      console.log('Component mounted:', Component.name);
      return () => console.log('Component unmounted:', Component.name);
    }, []);

    return <Component {...props} />;
  };
}

function withTitle(title) {
  return function(Component) {
    return function TitledComponent(props) {
      return (
        <div>
          <h1>{title}</h1>
          <Component {...props} />
        </div>
      );
    };
  };
}

// Compose HOCs
function MyComponent() {
  return <p>My content</p>;
}

const Enhanced = withLogger(withTitle('My Page')(MyComponent));
```

---

### Render Props vs HOC vs Hooks

```jsx
// Same logic using different patterns

// 1. Render Props
function useMousePosition({ render }) {
  const [position, setPosition] = React.useState({ x: 0, y: 0 });
  // ... logic
  return render(position);
}

// 2. Higher-Order Component
const withMousePosition = (Component) => {
  return function(props) {
    const [position, setPosition] = React.useState({ x: 0, y: 0 });
    // ... logic
    return <Component {...props} position={position} />;
  };
};

// 3. Custom Hook (Recommended)
function useMousePosition() {
  const [position, setPosition] = React.useState({ x: 0, y: 0 });
  // ... logic
  return position;
}

// Usage

// Render Props
<RenderPropsComponent render={pos => <div>{pos.x}</div>} />

// HOC
const Enhanced = withMousePosition(MyComponent);

// Hook (Cleanest!)
function MyComponent() {
  const position = useMousePosition();
  return <div>{position.x}</div>;
}
```

### Comparison Table:

| Pattern | Pros | Cons |
|---------|------|------|
| Render Props | Flexible, explicit | Can be verbose |
| HOC | Reusable, clean | Can cause naming collisions |
| Hooks | Simple, readable | Requires React 16.8+ |

### Key Takeaways:

- **Render Props**: Use a function prop to share logic
- **HOC**: Wrap component to enhance it
- **Hooks**: Preferred modern approach (solves both patterns)
- Choose Hooks over Render Props and HOCs in new code
- Understand these patterns for legacy code maintenance
