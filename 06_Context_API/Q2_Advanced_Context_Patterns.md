# Question 2: Advanced Context Patterns

## Question
What are advanced patterns for using Context API effectively?

## Answer

Advanced Context patterns help with performance optimization, code organization, and handling complex scenarios.

### Pattern 1: Composition Pattern

```jsx
import React, { createContext, useState } from 'react';

// Create multiple focused contexts
const NotificationContext = createContext();
const ModalContext = createContext();
const ToastContext = createContext();

// Create separate providers
export function NotificationProvider({ children }) {
  const [notifications, setNotifications] = useState([]);

  const addNotification = (notification) => {
    const id = Date.now();
    setNotifications(prev => [...prev, { ...notification, id }]);
    return id;
  };

  const removeNotification = (id) => {
    setNotifications(prev => prev.filter(n => n.id !== id));
  };

  return (
    <NotificationContext.Provider value={{ notifications, addNotification, removeNotification }}>
      {children}
    </NotificationContext.Provider>
  );
}

export function ModalProvider({ children }) {
  const [openModals, setOpenModals] = useState({});

  const openModal = (name) => {
    setOpenModals(prev => ({ ...prev, [name]: true }));
  };

  const closeModal = (name) => {
    setOpenModals(prev => ({ ...prev, [name]: false }));
  };

  return (
    <ModalContext.Provider value={{ openModals, openModal, closeModal }}>
      {children}
    </ModalContext.Provider>
  );
}

export function ToastProvider({ children }) {
  const [toasts, setToasts] = useState([]);

  const showToast = (message, duration = 3000) => {
    const id = Date.now();
    setToasts(prev => [...prev, { id, message }]);
    setTimeout(() => removeToast(id), duration);
  };

  const removeToast = (id) => {
    setToasts(prev => prev.filter(t => t.id !== id));
  };

  return (
    <ToastContext.Provider value={{ toasts, showToast, removeToast }}>
      {children}
    </ToastContext.Provider>
  );
}

// Compose all providers
export function RootProvider({ children }) {
  return (
    <NotificationProvider>
      <ModalProvider>
        <ToastProvider>
          {children}
        </ToastProvider>
      </ModalProvider>
    </NotificationProvider>
  );
}

// Custom hooks
export function useNotifications() {
  return React.useContext(NotificationContext);
}

export function useModal() {
  return React.useContext(ModalContext);
}

export function useToast() {
  return React.useContext(ToastContext);
}

// Usage
function App() {
  return (
    <RootProvider>
      <MyComponent />
    </RootProvider>
  );
}
```

### Pattern 2: Selector Pattern (Avoid Unnecessary Re-renders)

```jsx
import React, { createContext, useContext, useState, useCallback } from 'react';

const StateContext = createContext();
const DispatchContext = createContext();

export function Provider({ children }) {
  const [state, setState] = useState({
    user: null,
    theme: 'light',
    notifications: [],
    isLoading: false
  });

  const dispatch = useCallback((action) => {
    setState(prev => {
      switch (action.type) {
        case 'SET_USER':
          return { ...prev, user: action.payload };
        case 'SET_THEME':
          return { ...prev, theme: action.payload };
        case 'ADD_NOTIFICATION':
          return { ...prev, notifications: [...prev.notifications, action.payload] };
        case 'SET_LOADING':
          return { ...prev, isLoading: action.payload };
        default:
          return prev;
      }
    });
  }, []);

  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

// Selector hook - only re-renders when selected value changes
export function useSelector(selector) {
  const [state, setState] = useState(null);
  const stateContext = useContext(StateContext);

  React.useEffect(() => {
    setState(selector(stateContext));
  }, [stateContext, selector]);

  return state;
}

// Usage
function ThemeSwitcher() {
  const theme = useSelector(state => state.theme);
  const dispatch = useContext(DispatchContext);

  return (
    <button onClick={() => dispatch({ type: 'SET_THEME', payload: theme === 'light' ? 'dark' : 'light' })}>
      Current theme: {theme}
    </button>
  );
}

function UserProfile() {
  const user = useSelector(state => state.user);
  return <div>User: {user?.name}</div>;
}
```

### Pattern 3: Local Context (Scoped State)

```jsx
import React, { createContext, useContext, useState } from 'react';

// Local context for a feature/component tree
const TodosContext = createContext();

function TodosProvider({ children }) {
  const [todos, setTodos] = useState([]);

  const addTodo = (title) => {
    setTodos(prev => [...prev, { id: Date.now(), title, completed: false }]);
  };

  const toggleTodo = (id) => {
    setTodos(prev =>
      prev.map(todo =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  const removeTodo = (id) => {
    setTodos(prev => prev.filter(todo => todo.id !== id));
  };

  return (
    <TodosContext.Provider value={{ todos, addTodo, toggleTodo, removeTodo }}>
      {children}
    </TodosContext.Provider>
  );
}

function useTodos() {
  return useContext(TodosContext);
}

// This context is only available within TodosProvider
function TodosApp() {
  return (
    <TodosProvider>
      <TodoList />
      <AddTodoForm />
    </TodosProvider>
  );
}

function TodoList() {
  const { todos, toggleTodo, removeTodo } = useTodos();

  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() => toggleTodo(todo.id)}
          />
          <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
            {todo.title}
          </span>
          <button onClick={() => removeTodo(todo.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}

function AddTodoForm() {
  const { addTodo } = useTodos();
  const [input, setInput] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    if (input.trim()) {
      addTodo(input);
      setInput('');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={input} onChange={(e) => setInput(e.target.value)} placeholder="Add a todo..." />
      <button type="submit">Add</button>
    </form>
  );
}
```

### Pattern 4: Provider with Hooks for Side Effects

```jsx
import React, { createContext, useContext, useState, useEffect } from 'react';

const DataContext = createContext();

export function DataProvider({ children }) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [isLoading, setIsLoading] = useState(false);

  const fetchData = async (url) => {
    setIsLoading(true);
    setError(null);

    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error('Failed to fetch');
      const result = await response.json();
      setData(result);
    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  };

  const resetData = () => {
    setData(null);
    setError(null);
  };

  return (
    <DataContext.Provider value={{ data, error, isLoading, fetchData, resetData }}>
      {children}
    </DataContext.Provider>
  );
}

export function useData() {
  const context = useContext(DataContext);
  if (!context) {
    throw new Error('useData must be used within DataProvider');
  }
  return context;
}

// Usage with automatic fetching
function UsersList() {
  const { data: users, isLoading, error, fetchData } = useData();

  useEffect(() => {
    fetchData('/api/users');
  }, []);

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <ul>
      {users?.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### Pattern 5: Combined Context + useReducer

```jsx
import React, { createContext, useContext, useReducer } from 'react';

const AppStateContext = createContext();
const AppDispatchContext = createContext();

const initialState = {
  user: null,
  theme: 'light',
  sidebarOpen: false,
  notifications: []
};

function appReducer(state, action) {
  switch (action.type) {
    case 'LOGIN':
      return { ...state, user: action.payload };
    case 'LOGOUT':
      return { ...state, user: null };
    case 'TOGGLE_THEME':
      return { ...state, theme: state.theme === 'light' ? 'dark' : 'light' };
    case 'TOGGLE_SIDEBAR':
      return { ...state, sidebarOpen: !state.sidebarOpen };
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
    default:
      return state;
  }
}

export function AppProvider({ children }) {
  const [state, dispatch] = useReducer(appReducer, initialState);

  const actions = {
    login: (user) => dispatch({ type: 'LOGIN', payload: user }),
    logout: () => dispatch({ type: 'LOGOUT' }),
    toggleTheme: () => dispatch({ type: 'TOGGLE_THEME' }),
    toggleSidebar: () => dispatch({ type: 'TOGGLE_SIDEBAR' }),
    addNotification: (notification) => {
      const id = Date.now();
      dispatch({ type: 'ADD_NOTIFICATION', payload: { ...notification, id } });
      return id;
    },
    removeNotification: (id) => dispatch({ type: 'REMOVE_NOTIFICATION', payload: id })
  };

  return (
    <AppStateContext.Provider value={state}>
      <AppDispatchContext.Provider value={actions}>
        {children}
      </AppDispatchContext.Provider>
    </AppStateContext.Provider>
  );
}

export function useAppState() {
  return useContext(AppStateContext);
}

export function useAppActions() {
  return useContext(AppDispatchContext);
}

// Usage
function App() {
  return (
    <AppProvider>
      <MainApp />
    </AppProvider>
  );
}

function MainApp() {
  const { user, theme, sidebarOpen } = useAppState();
  const { login, logout, toggleTheme } = useAppActions();

  return (
    <div className={`app ${theme}`}>
      <header>
        <button onClick={toggleTheme}>Toggle Theme</button>
        {user ? (
          <button onClick={logout}>Logout {user.name}</button>
        ) : (
          <button onClick={() => login({ id: 1, name: 'John' })}>Login</button>
        )}
      </header>
      {sidebarOpen && <Sidebar />}
    </div>
  );
}
```

### Best Practices:

1. **Split contexts by concern** - Don't create one mega context
2. **Use custom hooks** - Simplify access and provide error handling
3. **Memoize context value** - Prevent unnecessary re-renders
4. **Combine with useReducer** - For complex state management
5. **Local contexts for features** - Not everything needs global scope
6. **Consider alternatives** - For simple state, just use useState
7. **Performance optimization** - Use selectors or separate dispatch context

### When to Use Context:

✅ **Good for:**
- Theme/dark mode
- Language/internationalization
- Authentication state
- Global UI state (modals, notifications)
- Feature flags

❌ **Not ideal for:**
- Frequently changing data
- Large amounts of data
- Data that needs selective subscriptions (use Redux)
