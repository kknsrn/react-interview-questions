# Question 2: Controlled vs Uncontrolled Components

## Question
Explain controlled and uncontrolled components with examples.

## Answer

### Controlled Components

A controlled component is one where React controls the form element's value through state.

#### Basic Controlled Component:

```jsx
import React, { useState } from 'react';

function ControlledInput() {
  const [value, setValue] = useState('');

  return (
    <div>
      <input
        type="text"
        value={value}
        onChange={(e) => setValue(e.target.value)}
        placeholder="Type here..."
      />
      <p>Value: {value}</p>
    </div>
  );
}
```

#### Complex Controlled Form:

```jsx
function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: '',
    subscribe: false
  });

  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    
    // Validation
    const newErrors = {};
    if (!formData.name) newErrors.name = 'Name is required';
    if (!formData.email) newErrors.email = 'Email is required';
    
    if (Object.keys(newErrors).length > 0) {
      setErrors(newErrors);
      return;
    }

    console.log('Form submitted:', formData);
    // Reset form
    setFormData({ name: '', email: '', message: '', subscribe: false });
    setErrors({});
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Name:</label>
        <input
          type="text"
          name="name"
          value={formData.name}
          onChange={handleChange}
        />
        {errors.name && <span>{errors.name}</span>}
      </div>

      <div>
        <label>Email:</label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
        />
        {errors.email && <span>{errors.email}</span>}
      </div>

      <div>
        <label>Message:</label>
        <textarea
          name="message"
          value={formData.message}
          onChange={handleChange}
        />
      </div>

      <div>
        <label>
          <input
            type="checkbox"
            name="subscribe"
            checked={formData.subscribe}
            onChange={handleChange}
          />
          Subscribe to newsletter
        </label>
      </div>

      <button type="submit">Submit</button>
    </form>
  );
}
```

#### Select and Multiple Inputs:

```jsx
function ControlledSelectForm() {
  const [formData, setFormData] = useState({
    country: '',
    hobbies: [],
    age: ''
  });

  const handleChange = (e) => {
    const { name, value, options } = e.target;
    
    if (name === 'hobbies') {
      // For multiple select
      const selectedValues = Array.from(options)
        .filter(option => option.selected)
        .map(option => option.value);
      setFormData(prev => ({
        ...prev,
        hobbies: selectedValues
      }));
    } else {
      setFormData(prev => ({
        ...prev,
        [name]: value
      }));
    }
  };

  return (
    <form>
      <div>
        <label>Country:</label>
        <select
          name="country"
          value={formData.country}
          onChange={handleChange}
        >
          <option value="">Select a country</option>
          <option value="us">USA</option>
          <option value="uk">UK</option>
          <option value="ca">Canada</option>
        </select>
      </div>

      <div>
        <label>Hobbies:</label>
        <select
          name="hobbies"
          multiple
          value={formData.hobbies}
          onChange={handleChange}
        >
          <option value="reading">Reading</option>
          <option value="sports">Sports</option>
          <option value="gaming">Gaming</option>
          <option value="music">Music</option>
        </select>
      </div>

      <p>Selected: {formData.hobbies.join(', ')}</p>
    </form>
  );
}
```

### Uncontrolled Components

An uncontrolled component stores its own state in the DOM. React doesn't control the value - you access it using refs.

#### Basic Uncontrolled Component:

```jsx
import React, { useRef } from 'react';

function UncontrolledInput() {
  const inputRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Input value:', inputRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        ref={inputRef}
        placeholder="Type here..."
        defaultValue="Hello"
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

#### Uncontrolled Form with Multiple Fields:

```jsx
function UncontrolledForm() {
  const nameRef = useRef();
  const emailRef = useRef();
  const messageRef = useRef();
  const subscribeRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    
    const formData = {
      name: nameRef.current.value,
      email: emailRef.current.value,
      message: messageRef.current.value,
      subscribe: subscribeRef.current.checked
    };

    console.log('Form data:', formData);
    
    // Reset form
    e.target.reset();
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Name:</label>
        <input type="text" ref={nameRef} defaultValue="John" />
      </div>

      <div>
        <label>Email:</label>
        <input type="email" ref={emailRef} defaultValue="john@example.com" />
      </div>

      <div>
        <label>Message:</label>
        <textarea ref={messageRef} defaultValue="Hello" />
      </div>

      <div>
        <label>
          <input type="checkbox" ref={subscribeRef} defaultChecked={true} />
          Subscribe to newsletter
        </label>
      </div>

      <button type="submit">Submit</button>
    </form>
  );
}
```

### Comparison Table:

| Feature | Controlled | Uncontrolled |
|---------|-----------|--------------|
| State management | React manages state | DOM manages state |
| Access value | Via state | Via ref.current.value |
| Validation | Real-time | On submit |
| Default value | `value` prop | `defaultValue` prop |
| Use cases | Most cases | Simple, quick forms |
| Performance | Slightly slower | Slightly faster |
| Testing | Easier | Harder |

### When to Use Each:

**Use Controlled Components When:**
- ✅ Real-time validation
- ✅ Conditional rendering based on input
- ✅ Disabling buttons based on input
- ✅ Formatting input automatically
- ✅ Submitting data to server

**Use Uncontrolled Components When:**
- ✅ Simple forms with no validation
- ✅ Integrating with non-React code
- ✅ File inputs (can't be controlled)
- ✅ Performance is critical
- ✅ You just need the final value on submit

### File Input Example (Always Uncontrolled):

```jsx
function FileUpload() {
  const fileRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    const file = fileRef.current.files[0];
    console.log('Selected file:', file);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="file" ref={fileRef} />
      <button type="submit">Upload</button>
    </form>
  );
}
```

### Mixed Approach:

```jsx
function MixedForm() {
  const [name, setName] = useState('');
  const emailRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    const formData = {
      name,
      email: emailRef.current.value
    };
    console.log(formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Controlled input"
      />
      <input
        type="email"
        ref={emailRef}
        placeholder="Uncontrolled input"
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Best Practice:

For most React applications, **controlled components are recommended** because they:
- Give you full control over form behavior
- Enable real-time validation
- Make it easier to implement complex UI patterns
- Better integrate with React's state management philosophy
