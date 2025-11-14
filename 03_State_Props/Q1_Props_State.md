# Question 1: Props in React

## Question
What are props? How do you pass and access props in React?

## Answer

Props (short for "properties") are a way to pass data from a parent component to a child component. They are read-only and help make components reusable and configurable.

### Basic Props Example:

```jsx
// Parent Component
function App() {
  return <Greeting name="John" age={30} />;
}

// Child Component
function Greeting(props) {
  return (
    <div>
      <h1>Hello, {props.name}!</h1>
      <p>Age: {props.age}</p>
    </div>
  );
}
```

### Destructuring Props:

```jsx
// More readable way
function Greeting({ name, age }) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Age: {age}</p>
    </div>
  );
}
```

### Different Data Types:

```jsx
function ComponentWithProps({
  title,                    // String
  count,                    // Number
  isActive,                 // Boolean
  items,                    // Array
  user,                     // Object
  onClick,                  // Function
  children                  // Special prop for nested content
}) {
  return (
    <div>
      <h1>{title}</h1>
      <p>Count: {count}</p>
      <p>Active: {isActive ? 'Yes' : 'No'}</p>
      <ul>
        {items.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
      <p>User: {user.name}</p>
      <button onClick={onClick}>Click Me</button>
      <div>{children}</div>
    </div>
  );
}

// Usage
function App() {
  const user = { name: 'Alice', email: 'alice@example.com' };
  const handleClick = () => console.log('Clicked!');

  return (
    <ComponentWithProps
      title="My Component"
      count={5}
      isActive={true}
      items={['Apple', 'Banana', 'Orange']}
      user={user}
      onClick={handleClick}
    >
      <p>This is the children content</p>
    </ComponentWithProps>
  );
}
```

### Default Props:

```jsx
// Using default parameters (Recommended)
function Welcome({ name = 'Guest', greeting = 'Hello' }) {
  return <h1>{greeting}, {name}!</h1>;
}

// Using defaultProps (Legacy)
function OldWelcome(props) {
  return <h1>{props.greeting}, {props.name}!</h1>;
}
OldWelcome.defaultProps = {
  name: 'Guest',
  greeting: 'Hello'
};
```

### Spreading Props:

```jsx
function Button({ className, ...rest }) {
  return <button className={`btn ${className}`} {...rest} />;
}

// Usage
<Button className="primary" onClick={() => {}} disabled>
  Click Me
</Button>
```

### Children Props:

```jsx
// Receiving children
function Card({ title, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="card-content">
        {children}
      </div>
    </div>
  );
}

// Usage
function App() {
  return (
    <Card title="User Profile">
      <p>Name: John</p>
      <p>Email: john@example.com</p>
    </Card>
  );
}
```

### Prop Drilling Problem:

```jsx
// ❌ Prop drilling - passing props through multiple levels
function App() {
  const user = { id: 1, name: 'John' };
  return <Page user={user} />;
}

function Page({ user }) {
  return <Layout user={user} />;
}

function Layout({ user }) {
  return <Header user={user} />;
}

function Header({ user }) {
  return <div>{user.name}</div>;
}

// ✅ Better solution using Context API (solves prop drilling)
import { useContext } from 'react';
const UserContext = createContext();

function App() {
  const user = { id: 1, name: 'John' };
  return (
    <UserContext.Provider value={user}>
      <Page />
    </UserContext.Provider>
  );
}

function Header() {
  const user = useContext(UserContext);
  return <div>{user.name}</div>;
}
```

### PropTypes (Type Checking):

```jsx
import PropTypes from 'prop-types';

function UserCard({ user, onSelect, isSelected }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <button onClick={() => onSelect(user.id)}>
        {isSelected ? 'Selected' : 'Select'}
      </button>
    </div>
  );
}

UserCard.propTypes = {
  user: PropTypes.shape({
    id: PropTypes.number.required,
    name: PropTypes.string.required,
    email: PropTypes.string
  }).isRequired,
  onSelect: PropTypes.func.isRequired,
  isSelected: PropTypes.bool
};
```

---

## State in React

State is data that changes over time within a component. Unlike props, state is managed within the component and can be updated.

### Key Differences:

| Feature | Props | State |
|---------|-------|-------|
| Passed from | Parent component | Component itself |
| Mutable | Read-only | Can be changed |
| Affect re-render | Yes | Yes |
| Purpose | Configure component | Track dynamic data |

### Examples Already Covered:
- See `02_Hooks/Q1_useState.md` for state management details

### Props vs State Summary:

```jsx
function Parent() {
  const [isOpen, setIsOpen] = useState(false); // State

  return (
    <Child
      title="My Child"           // Props
      onOpen={() => setIsOpen(true)}  // Props (function)
    />
  );
}

function Child({ title, onOpen }) {
  // title and onOpen are props (read-only from parent)
  const [count, setCount] = useState(0); // Local state

  return (
    <div>
      <h1>{title}</h1>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={onOpen}>Open</button>
    </div>
  );
}
```

### Immutable Props Update Pattern:

```jsx
// Parent passes state update function as prop
function UserList() {
  const [users, setUsers] = useState([
    { id: 1, name: 'John', active: true },
    { id: 2, name: 'Jane', active: false }
  ]);

  const toggleUserStatus = (id) => {
    setUsers(users.map(user =>
      user.id === id ? { ...user, active: !user.active } : user
    ));
  };

  return (
    <div>
      {users.map(user => (
        <UserItem
          key={user.id}
          user={user}
          onToggle={() => toggleUserStatus(user.id)}
        />
      ))}
    </div>
  );
}

function UserItem({ user, onToggle }) {
  return (
    <div>
      <span>{user.name}</span>
      <button onClick={onToggle}>
        {user.active ? 'Active' : 'Inactive'}
      </button>
    </div>
  );
}
```

### Key Takeaways:

- Props are for parent-to-child communication
- State is for component-internal data
- Props are immutable
- State can be updated
- Use React DevTools to inspect props and state
