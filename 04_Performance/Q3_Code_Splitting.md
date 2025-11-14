# Question 3: Code Splitting and Lazy Loading

## Question
What is code splitting and how do you implement lazy loading in React?

## Answer

Code splitting allows you to split your bundle into smaller chunks that are loaded on demand. This improves initial page load time, especially for large applications.

### Basic Lazy Loading with React.lazy:

```jsx
import React, { lazy, Suspense } from 'react';

// Regular import (bundled with main app)
import Header from './Header';

// Lazy import (separate chunk)
const Dashboard = lazy(() => import('./Dashboard'));
const Settings = lazy(() => import('./Settings'));
const Profile = lazy(() => import('./Profile'));

function App() {
  const [page, setPage] = useState('dashboard');

  return (
    <div>
      <Header />
      <nav>
        <button onClick={() => setPage('dashboard')}>Dashboard</button>
        <button onClick={() => setPage('settings')}>Settings</button>
        <button onClick={() => setPage('profile')}>Profile</button>
      </nav>

      {/* Suspense shows fallback while lazy component loads */}
      <Suspense fallback={<div>Loading...</div>}>
        {page === 'dashboard' && <Dashboard />}
        {page === 'settings' && <Settings />}
        {page === 'profile' && <Profile />}
      </Suspense>
    </div>
  );
}
```

### Suspense Boundaries:

```jsx
import React, { Suspense } from 'react';

// Granular loading states
function App() {
  return (
    <div>
      <Header />
      
      {/* Global loading fallback */}
      <Suspense fallback={<div>Loading page...</div>}>
        <MainContent />
      </Suspense>
    </div>
  );
}

function MainContent() {
  const Dashboard = lazy(() => import('./Dashboard'));
  const Comments = lazy(() => import('./Comments'));
  const RecommendedPosts = lazy(() => import('./RecommendedPosts'));

  return (
    <div className="main-content">
      {/* Different fallback for each section */}
      <Suspense fallback={<DashboardSkeleton />}>
        <Dashboard />
      </Suspense>

      <div className="sidebar">
        <Suspense fallback={<CommentsSkeleton />}>
          <Comments />
        </Suspense>

        <Suspense fallback={<div>Loading recommendations...</div>}>
          <RecommendedPosts />
        </Suspense>
      </div>
    </div>
  );
}

function DashboardSkeleton() {
  return <div className="skeleton">Loading dashboard...</div>;
}

function CommentsSkeleton() {
  return <div className="skeleton">Loading comments...</div>;
}
```

### Route-Based Code Splitting:

```jsx
import React, { lazy, Suspense } from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';

// Lazy load entire pages
const HomePage = lazy(() => import('./pages/HomePage'));
const AboutPage = lazy(() => import('./pages/AboutPage'));
const ContactPage = lazy(() => import('./pages/ContactPage'));
const NotFoundPage = lazy(() => import('./pages/NotFoundPage'));

function App() {
  return (
    <Router>
      <Suspense fallback={<LoadingSpinner />}>
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/about" element={<AboutPage />} />
          <Route path="/contact" element={<ContactPage />} />
          <Route path="*" element={<NotFoundPage />} />
        </Routes>
      </Suspense>
    </Router>
  );
}

function LoadingSpinner() {
  return (
    <div className="spinner">
      <div>Loading...</div>
    </div>
  );
}
```

### Dynamic Imports for Heavy Components:

```jsx
import React, { useState } from 'react';

function DynamicComponentLoader() {
  const [componentName, setComponentName] = useState(null);
  const [component, setComponent] = useState(null);
  const [isLoading, setIsLoading] = useState(false);

  const loadComponent = async (name) => {
    setIsLoading(true);
    try {
      // Dynamically import component
      const module = await import(`./components/${name}`);
      setComponent(() => module.default);
      setComponentName(name);
    } catch (error) {
      console.error('Failed to load component:', error);
    } finally {
      setIsLoading(false);
    }
  };

  const Component = component;

  return (
    <div>
      <button onClick={() => loadComponent('UserProfile')}>
        Load User Profile
      </button>
      <button onClick={() => loadComponent('Settings')}>
        Load Settings
      </button>

      {isLoading && <div>Loading {componentName}...</div>}
      {Component && <Component />}
    </div>
  );
}
```

### Advanced: Prefetching:

```jsx
import React, { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  const [showComponent, setShowComponent] = useState(false);

  // Prefetch component on hover
  const handleMouseEnter = () => {
    // Trigger the import without showing the component
    import('./HeavyComponent');
  };

  return (
    <div>
      <button
        onMouseEnter={handleMouseEnter}
        onClick={() => setShowComponent(true)}
      >
        Hover to Load, Click to Show
      </button>

      {showComponent && (
        <Suspense fallback={<div>Loading...</div>}>
          <HeavyComponent />
        </Suspense>
      )}
    </div>
  );
}
```

### Error Boundary for Code Splitting:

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
    console.error('Error caught:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h1>Failed to load component</h1>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try Again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// Usage with lazy components
function App() {
  const Dashboard = lazy(() => import('./Dashboard'));

  return (
    <ErrorBoundary>
      <Suspense fallback={<div>Loading...</div>}>
        <Dashboard />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### Real-World Example: E-commerce App:

```jsx
import React, { lazy, Suspense, useState } from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';

// Regular components
import Header from './components/Header';
import Navigation from './components/Navigation';

// Lazy loaded pages
const ProductListingPage = lazy(() =>
  import('./pages/ProductListing')
);
const ProductDetailPage = lazy(() =>
  import('./pages/ProductDetail')
);
const CartPage = lazy(() =>
  import('./pages/Cart')
);
const CheckoutPage = lazy(() =>
  import('./pages/Checkout')
);
const UserAccountPage = lazy(() =>
  import('./pages/UserAccount')
);

function LoadingFallback() {
  return (
    <div className="loading">
      <div className="spinner"></div>
      <p>Loading...</p>
    </div>
  );
}

function EcommerceApp() {
  return (
    <Router>
      <div className="app">
        <Header />
        <Navigation />

        <main>
          <Suspense fallback={<LoadingFallback />}>
            <Routes>
              <Route
                path="/"
                element={<ProductListingPage />}
              />
              <Route
                path="/product/:id"
                element={<ProductDetailPage />}
              />
              <Route
                path="/cart"
                element={<CartPage />}
              />
              <Route
                path="/checkout"
                element={<CheckoutPage />}
              />
              <Route
                path="/account"
                element={<UserAccountPage />}
              />
            </Routes>
          </Suspense>
        </main>
      </div>
    </Router>
  );
}

export default EcommerceApp;
```

### Performance Metrics:

```jsx
import React, { lazy, Suspense, useEffect } from 'react';

const HeavyComponent = lazy(() =>
  import('./HeavyComponent').then(module => {
    // Log performance metrics
    console.log('HeavyComponent chunk loaded');
    return module;
  })
);

function App() {
  useEffect(() => {
    // Track initial load time
    const navigationTiming = performance.getEntriesByType('navigation')[0];
    console.log('Time to interactive:', navigationTiming.domInteractive);
  }, []);

  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

### Best Practices:

1. **Route-based splitting** - Split at route boundaries first
2. **Component-based splitting** - For heavy components below the fold
3. **Meaningful loading states** - Show skeletons, not just "Loading..."
4. **Error boundaries** - Catch and handle chunk loading failures
5. **Prefetch critical chunks** - Load on hover/focus for better UX
6. **Monitor bundle size** - Use webpack-bundle-analyzer

### Bundle Analysis:

```json
{
  "devDependencies": {
    "webpack-bundle-analyzer": "^4.5.0"
  },
  "scripts": {
    "analyze": "webpack-bundle-analyzer build/static/js/main.*.js"
  }
}
```

### Key Takeaways:

- Code splitting reduces initial bundle size
- `React.lazy()` + `Suspense` enable dynamic imports
- Route-based splitting provides best UX
- Error boundaries handle failed chunk loads
- Proper loading states improve user experience
- Prefetching can hide loading delays
