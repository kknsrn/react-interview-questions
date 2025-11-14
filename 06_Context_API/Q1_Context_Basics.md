# Question 1: Context API Basics

## Question
Explain the Context API and how to use it to avoid prop drilling.

## Answer

The Context API allows you to pass data through the component tree without having to pass props down manually at every level (prop drilling).

### Creating and Using Context:

```jsx
import React, { createContext, useState } from 'react';

// Step 1: Create Context
const UserContext = createContext();

// Step 2: Create Provider Component
export function UserProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = (userData) => {
    setUser(userData);
  };

  const logout = () => {
    setUser(null);
  };

  return (
    <UserContext.Provider value={{ user, login, logout }}>
      {children}
    </UserContext.Provider>
  );
}

// Step 3: Create Custom Hook for Easy Access
export function useUser() {
  const context = useContext(UserContext);
  if (!context) {
    throw new Error('useUser must be used within UserProvider');
  }
  return context;
}

// Step 4: Wrap App with Provider
function App() {
  return (
    <UserProvider>
      <MainContent />
    </UserProvider>
  );
}

// Step 5: Use Context in Components
function UserProfile() {
  const { user, logout } = useUser();

  if (!user) {
    return <div>Please log in</div>;
  }

  return (
    <div>
      <h1>Welcome, {user.name}!</h1>
      <p>Email: {user.email}</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

### Before and After: Prop Drilling

**❌ Without Context API (Prop Drilling):**

```jsx
function App() {
  const [user, setUser] = useState(null);
  
  return <Page user={user} setUser={setUser} />;
}

function Page({ user, setUser }) {
  return <Layout user={user} setUser={setUser} />;
}

function Layout({ user, setUser }) {
  return <Header user={user} setUser={setUser} />;
}

function Header({ user, setUser }) {
  return <UserMenu user={user} setUser={setUser} />;
}

function UserMenu({ user, setUser }) {
  return (
    <div>
      {user ? (
        <button onClick={() => setUser(null)}>Logout</button>
      ) : (
        <button onClick={() => setUser({ name: 'John' })}>Login</button>
      )}
    </div>
  );
}
```

**✅ With Context API:**

```jsx
function App() {
  return (
    <UserProvider>
      <Page />
    </UserProvider>
  );
}

function Page() {
  return <Layout />;
}

function Layout() {
  return <Header />;
}

function Header() {
  return <UserMenu />;
}

function UserMenu() {
  const { user, login, logout } = useUser();

  return (
    <div>
      {user ? (
        <button onClick={logout}>Logout</button>
      ) : (
        <button onClick={() => login({ name: 'John' })}>Login</button>
      )}
    </div>
  );
}
```

### Multiple Contexts:

```jsx
import React, { createContext, useContext, useState } from 'react';

// Theme Context
const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  return useContext(ThemeContext);
}

// Auth Context
const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [user, setUser] = useState(null);

  const login = async (email, password) => {
    // API call to authenticate
    setIsAuthenticated(true);
    setUser({ email, name: 'John' });
  };

  const logout = () => {
    setIsAuthenticated(false);
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ isAuthenticated, user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}

// Combining Multiple Providers
function App() {
  return (
    <AuthProvider>
      <ThemeProvider>
        <MainApp />
      </ThemeProvider>
    </AuthProvider>
  );
}

function MainApp() {
  const { theme } = useTheme();
  const { isAuthenticated } = useAuth();

  return (
    <div className={`app ${theme}`}>
      {isAuthenticated ? <Dashboard /> : <LoginPage />}
    </div>
  );
}
```

### Context with State Management:

```jsx
import React, { createContext, useContext, useReducer } from 'react';

const AppContext = createContext();

const initialState = {
  notifications: [],
  isLoading: false,
  error: null
};

function appReducer(state, action) {
  switch (action.type) {
    case 'ADD_NOTIFICATION':
      return {
        ...state,
        notifications: [...state.notifications, action.payload]
      };

    case 'REMOVE_NOTIFICATION':
      return {
        ...state,
        notifications: state.notifications.filter(n => n.id !== action.payload)
      };

    case 'SET_LOADING':
      return {
        ...state,
        isLoading: action.payload
      };

    case 'SET_ERROR':
      return {
        ...state,
        error: action.payload
      };

    default:
      return state;
  }
}

export function AppProvider({ children }) {
  const [state, dispatch] = useReducer(appReducer, initialState);

  const addNotification = (message, type = 'info') => {
    const id = Date.now();
    dispatch({
      type: 'ADD_NOTIFICATION',
      payload: { id, message, type }
    });

    // Auto remove after 3 seconds
    setTimeout(() => {
      removeNotification(id);
    }, 3000);
  };

  const removeNotification = (id) => {
    dispatch({
      type: 'REMOVE_NOTIFICATION',
      payload: id
    });
  };

  const setLoading = (isLoading) => {
    dispatch({
      type: 'SET_LOADING',
      payload: isLoading
    });
  };

  const setError = (error) => {
    dispatch({
      type: 'SET_ERROR',
      payload: error
    });
  };

  return (
    <AppContext.Provider
      value={{
        ...state,
        addNotification,
        removeNotification,
        setLoading,
        setError
      }}
    >
      {children}
    </AppContext.Provider>
  );
}

export function useApp() {
  return useContext(AppContext);
}

// Usage
function MyComponent() {
  const { addNotification, setLoading, notifications } = useApp();

  const handleAction = async () => {
    setLoading(true);
    try {
      await someAsyncAction();
      addNotification('Success!', 'success');
    } catch (error) {
      addNotification('Error: ' + error.message, 'error');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <button onClick={handleAction}>Do Something</button>
      <div>
        {notifications.map(notification => (
          <div key={notification.id} className={notification.type}>
            {notification.message}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Real-World Example: Shopping Cart

```jsx
const CartContext = createContext();

export function CartProvider({ children }) {
  const [cart, setCart] = useState([]);

  const addToCart = (product) => {
    setCart(prevCart => {
      const existingItem = prevCart.find(item => item.id === product.id);
      if (existingItem) {
        return prevCart.map(item =>
          item.id === product.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        );
      }
      return [...prevCart, { ...product, quantity: 1 }];
    });
  };

  const removeFromCart = (productId) => {
    setCart(prevCart => prevCart.filter(item => item.id !== productId));
  };

  const updateQuantity = (productId, quantity) => {
    if (quantity === 0) {
      removeFromCart(productId);
    } else {
      setCart(prevCart =>
        prevCart.map(item =>
          item.id === productId ? { ...item, quantity } : item
        )
      );
    }
  };

  const clearCart = () => {
    setCart([]);
  };

  const totalPrice = cart.reduce(
    (sum, item) => sum + (item.price * item.quantity),
    0
  );

  const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);

  return (
    <CartContext.Provider
      value={{
        items: cart,
        totalPrice,
        totalItems,
        addToCart,
        removeFromCart,
        updateQuantity,
        clearCart
      }}
    >
      {children}
    </CartContext.Provider>
  );
}

export function useCart() {
  const context = useContext(CartContext);
  if (!context) {
    throw new Error('useCart must be used within CartProvider');
  }
  return context;
}

// Usage
function ProductCard({ product }) {
  const { addToCart } = useCart();

  return (
    <div>
      <h3>{product.name}</h3>
      <p>${product.price}</p>
      <button onClick={() => addToCart(product)}>Add to Cart</button>
    </div>
  );
}

function CartSummary() {
  const { totalItems, totalPrice } = useCart();

  return (
    <div>
      <p>Items: {totalItems}</p>
      <p>Total: ${totalPrice.toFixed(2)}</p>
    </div>
  );
}
```

### Performance Optimization:

```jsx
// Problem: All consumers re-render when context value changes
const MyContext = createContext();

// Solution: Split contexts by update frequency
const StateContext = createContext(); // Changes frequently
const DispatchContext = createContext(); // Stable reference

function Provider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);

  // Memoize dispatch to prevent unnecessary re-renders
  const dispatchValue = useMemo(() => dispatch, []);

  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatchValue}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

// Consumers only re-render when their specific context changes
function ComponentUsingState() {
  const state = useContext(StateContext);
  return <div>{state.value}</div>;
}

function ComponentUsingDispatch() {
  const dispatch = useContext(DispatchContext);
  return <button onClick={() => dispatch(action)}>Update</button>;
}
```

### Key Takeaways:

- Context API solves prop drilling
- Create custom hooks for easy access
- Combine with useReducer for complex state
- Split contexts by update frequency for performance
- Always provide error handling in custom hooks
- Good for global state (theme, auth, notifications)
