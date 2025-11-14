# Question 1: What is JSX and How Does It Work?

## Question
Explain what JSX is and how it gets converted to JavaScript.

## Answer

JSX (JavaScript XML) is a syntax extension for JavaScript that allows you to write HTML-like code in JavaScript. It looks like XML/HTML but it's actually JavaScript.

### How JSX Works:

**JSX Code:**
```jsx
const element = <h1 className="greeting">Hello, World!</h1>;
```

**Converted to JavaScript (via Babel):**
```javascript
const element = React.createElement('h1', { className: 'greeting' }, 'Hello, World!');
```

### Key Points:

1. **JSX is syntactic sugar** - It's not valid JavaScript; it needs to be transpiled (converted) by Babel before the browser can execute it.

2. **React.createElement()** - JSX compiles to this function call:
   ```javascript
   React.createElement(type, props, ...children)
   ```
   - `type`: HTML tag name (string) or component (function/class)
   - `props`: Object containing attributes and properties
   - `children`: Content inside the element

3. **Expression Embedding** - You can embed JavaScript expressions using curly braces:
   ```jsx
   const name = 'John';
   const element = <h1>Hello, {name}!</h1>;
   ```

4. **Custom Components** - Component names must start with uppercase:
   ```jsx
   // Valid component
   <MyComponent />
   
   // Not valid (HTML tag)
   <myComponent />
   ```

5. **Class Names** - Use `className` instead of `class` (reserved keyword in JavaScript):
   ```jsx
   <div className="container">Content</div>
   ```

### Why JSX?

- **Readability** - More readable and maintainable than nested createElement calls
- **Familiarity** - Looks like HTML, easy for developers to understand
- **Composability** - Easy to compose components together

### Example with Multiple Children:
```jsx
const app = (
  <div className="app">
    <h1>Welcome</h1>
    <p>This is a paragraph</p>
  </div>
);

// Converts to:
const app = React.createElement(
  'div',
  { className: 'app' },
  React.createElement('h1', null, 'Welcome'),
  React.createElement('p', null, 'This is a paragraph')
);
```
