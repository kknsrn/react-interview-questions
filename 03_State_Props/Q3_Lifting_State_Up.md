# Question 3: Lifting State Up

## Question
Explain the concept of "Lifting State Up" and provide examples of when and how to use it.

## Answer

"Lifting state up" means moving state from child components to a parent component so that multiple child components can share the same state and synchronize their data.

### The Problem - State in Child Components:

```jsx
function Parent() {
  return (
    <div>
      <ChildA />
      <ChildB />
    </div>
  );
}

function ChildA() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h2>Child A</h2>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

function ChildB() {
  // ❌ Problem: ChildB can't access ChildA's count
  return (
    <div>
      <h2>Child B</h2>
      <p>Count from A: ???</p>
    </div>
  );
}
```

### The Solution - Lifting State Up:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <ChildA count={count} onIncrement={() => setCount(count + 1)} />
      <ChildB count={count} />
    </div>
  );
}

function ChildA({ count, onIncrement }) {
  return (
    <div>
      <h2>Child A</h2>
      <p>Count: {count}</p>
      <button onClick={onIncrement}>Increment</button>
    </div>
  );
}

function ChildB({ count }) {
  return (
    <div>
      <h2>Child B</h2>
      <p>Count from A: {count}</p>
    </div>
  );
}
```

### Practical Example: Temperature Converter

```jsx
function TemperatureConverter() {
  const [celsius, setCelsius] = useState('');

  const fahrenheit = celsius === '' ? '' : (Number(celsius) * 9/5) + 32;

  const handleCelsiusChange = (e) => {
    setCelsius(e.target.value);
  };

  const handleFahrenheitChange = (e) => {
    const f = e.target.value;
    setCelsius(f === '' ? '' : (Number(f) - 32) * 5/9);
  };

  return (
    <div>
      <h1>Temperature Converter</h1>
      <TemperatureInput
        label="Celsius:"
        value={celsius}
        onChange={handleCelsiusChange}
      />
      <TemperatureInput
        label="Fahrenheit:"
        value={fahrenheit === '' ? '' : fahrenheit.toFixed(2)}
        onChange={handleFahrenheitChange}
      />
      <Summary celsius={celsius} fahrenheit={fahrenheit} />
    </div>
  );
}

function TemperatureInput({ label, value, onChange }) {
  return (
    <div>
      <label>{label}</label>
      <input value={value} onChange={onChange} type="number" />
    </div>
  );
}

function Summary({ celsius, fahrenheit }) {
  const c = Number(celsius) || 0;
  let state = '';
  if (c < 0) state = 'Freezing';
  else if (c > 100) state = 'Boiling';
  else state = 'Normal';

  return <p>Temperature state: {state}</p>;
}
```

### Complex Example: Multi-Level State Sharing

```jsx
// Parent Component manages shared state
function App() {
  const [user, setUser] = useState({
    id: 1,
    name: 'John Doe',
    email: 'john@example.com',
    preferences: {
      theme: 'light',
      notifications: true
    }
  });

  const updateUserName = (newName) => {
    setUser(prev => ({
      ...prev,
      name: newName
    }));
  };

  const updateTheme = (theme) => {
    setUser(prev => ({
      ...prev,
      preferences: {
        ...prev.preferences,
        theme
      }
    }));
  };

  return (
    <div>
      <Header user={user} onUpdateName={updateUserName} />
      <MainContent user={user} />
      <Settings
        preferences={user.preferences}
        onUpdateTheme={updateTheme}
      />
    </div>
  );
}

function Header({ user, onUpdateName }) {
  const [isEditing, setIsEditing] = useState(false);
  const [inputValue, setInputValue] = useState(user.name);

  const handleSave = () => {
    onUpdateName(inputValue);
    setIsEditing(false);
  };

  return (
    <header>
      {isEditing ? (
        <div>
          <input
            value={inputValue}
            onChange={(e) => setInputValue(e.target.value)}
          />
          <button onClick={handleSave}>Save</button>
        </div>
      ) : (
        <h1 onClick={() => setIsEditing(true)}>{user.name}</h1>
      )}
    </header>
  );
}

function MainContent({ user }) {
  return (
    <main>
      <p>Email: {user.email}</p>
    </main>
  );
}

function Settings({ preferences, onUpdateTheme }) {
  return (
    <div>
      <h2>Settings</h2>
      <label>
        Theme:
        <select
          value={preferences.theme}
          onChange={(e) => onUpdateTheme(e.target.value)}
        >
          <option value="light">Light</option>
          <option value="dark">Dark</option>
        </select>
      </label>
    </div>
  );
}
```

### Real-World Example: Shopping Cart

```jsx
function ShoppingApp() {
  const [cartItems, setCartItems] = useState([]);

  const addToCart = (product) => {
    const existingItem = cartItems.find(item => item.id === product.id);
    
    if (existingItem) {
      setCartItems(cartItems.map(item =>
        item.id === product.id
          ? { ...item, quantity: item.quantity + 1 }
          : item
      ));
    } else {
      setCartItems([...cartItems, { ...product, quantity: 1 }]);
    }
  };

  const removeFromCart = (productId) => {
    setCartItems(cartItems.filter(item => item.id !== productId));
  };

  const updateQuantity = (productId, quantity) => {
    if (quantity === 0) {
      removeFromCart(productId);
    } else {
      setCartItems(cartItems.map(item =>
        item.id === productId ? { ...item, quantity } : item
      ));
    }
  };

  const totalPrice = cartItems.reduce(
    (sum, item) => sum + (item.price * item.quantity),
    0
  );

  return (
    <div>
      <h1>Shopping App</h1>
      <ProductList onAddToCart={addToCart} />
      <ShoppingCart
        items={cartItems}
        onUpdateQuantity={updateQuantity}
        onRemove={removeFromCart}
        total={totalPrice}
      />
    </div>
  );
}

function ProductList({ onAddToCart }) {
  const products = [
    { id: 1, name: 'Laptop', price: 1000 },
    { id: 2, name: 'Phone', price: 500 },
    { id: 3, name: 'Tablet', price: 300 }
  ];

  return (
    <div>
      <h2>Products</h2>
      {products.map(product => (
        <div key={product.id}>
          <span>{product.name} - ${product.price}</span>
          <button onClick={() => onAddToCart(product)}>Add to Cart</button>
        </div>
      ))}
    </div>
  );
}

function ShoppingCart({ items, onUpdateQuantity, onRemove, total }) {
  return (
    <div>
      <h2>Shopping Cart ({items.length} items)</h2>
      {items.length === 0 ? (
        <p>Cart is empty</p>
      ) : (
        <div>
          {items.map(item => (
            <div key={item.id}>
              <span>{item.name}</span>
              <input
                type="number"
                min="1"
                value={item.quantity}
                onChange={(e) => onUpdateQuantity(item.id, Number(e.target.value))}
              />
              <span>${item.price * item.quantity}</span>
              <button onClick={() => onRemove(item.id)}>Remove</button>
            </div>
          ))}
          <h3>Total: ${total}</h3>
        </div>
      )}
    </div>
  );
}
```

### When to Lift State Up:

1. **Multiple components need the same state**
2. **Child components need to communicate with siblings**
3. **You need to synchronize data between components**
4. **A parent needs to react to changes in child components**

### Alternatives to Lifting State:

For deeply nested components or complex state, consider:

1. **Context API** (see `06_Context_API` folder)
2. **State Management Libraries** (Redux, Zustand, Recoil)
3. **Custom Hooks** for shared logic

### Key Principles:

- ✅ State should live at the lowest common ancestor
- ✅ Pass state and update functions as props
- ✅ Use descriptive prop names
- ✅ Consider performance when passing large objects
- ✅ Use Context API or state management for deeply nested components
