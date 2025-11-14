# Question 3: Custom Form Hooks

## Question
How do you create custom hooks for form handling?

## Answer

Custom hooks allow you to reuse form logic across multiple components. Here are practical examples.

### Basic useForm Hook:

```jsx
import { useState } from 'react';

function useForm(initialValues, onSubmit) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setValues(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  const handleBlur = (e) => {
    const { name } = e.target;
    setTouched(prev => ({
      ...prev,
      [name]: true
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);

    try {
      await onSubmit(values);
    } finally {
      setIsSubmitting(false);
    }
  };

  const resetForm = () => {
    setValues(initialValues);
    setErrors({});
    setTouched({});
  };

  return {
    values,
    errors,
    touched,
    isSubmitting,
    handleChange,
    handleBlur,
    handleSubmit,
    resetForm,
    setFieldValue: (name, value) => {
      setValues(prev => ({ ...prev, [name]: value }));
    },
    setFieldError: (name, error) => {
      setErrors(prev => ({ ...prev, [name]: error }));
    }
  };
}

// Usage
function LoginForm() {
  const form = useForm(
    { email: '', password: '' },
    async (values) => {
      // Handle form submission
      console.log('Submitted:', values);
    }
  );

  return (
    <form onSubmit={form.handleSubmit}>
      <input
        name="email"
        {...form}
        placeholder="Email"
      />
      <input
        name="password"
        type="password"
        {...form}
        placeholder="Password"
      />
      <button type="submit" disabled={form.isSubmitting}>
        Submit
      </button>
      <button type="button" onClick={form.resetForm}>
        Reset
      </button>
    </form>
  );
}
```

### useForm Hook with Validation:

```jsx
function useFormWithValidation(initialValues, validate, onSubmit) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const validateField = (name, value) => {
    if (validate && validate[name]) {
      return validate[name](value);
    }
    return '';
  };

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    const newValue = type === 'checkbox' ? checked : value;
    
    setValues(prev => ({
      ...prev,
      [name]: newValue
    }));

    // Real-time validation if field is touched
    if (touched[name]) {
      const error = validateField(name, newValue);
      setErrors(prev => ({
        ...prev,
        [name]: error
      }));
    }
  };

  const handleBlur = (e) => {
    const { name } = e.target;
    setTouched(prev => ({
      ...prev,
      [name]: true
    }));

    const error = validateField(name, values[name]);
    setErrors(prev => ({
      ...prev,
      [name]: error
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();

    // Validate all fields
    const newErrors = {};
    Object.keys(values).forEach(field => {
      const error = validateField(field, values[field]);
      if (error) newErrors[field] = error;
    });

    setErrors(newErrors);

    if (Object.keys(newErrors).length === 0) {
      setIsSubmitting(true);
      try {
        await onSubmit(values);
      } finally {
        setIsSubmitting(false);
      }
    }
  };

  const resetForm = () => {
    setValues(initialValues);
    setErrors({});
    setTouched({});
  };

  const isFormValid = Object.keys(values).every(
    field => !validateField(field, values[field])
  );

  return {
    values,
    errors,
    touched,
    isSubmitting,
    isFormValid,
    handleChange,
    handleBlur,
    handleSubmit,
    resetForm,
    setFieldValue: (name, value) => {
      setValues(prev => ({ ...prev, [name]: value }));
    }
  };
}

// Usage
function RegisterForm() {
  const form = useFormWithValidation(
    { username: '', email: '', password: '' },
    {
      username: (value) => {
        if (!value) return 'Username is required';
        if (value.length < 3) return 'Username must be at least 3 characters';
        return '';
      },
      email: (value) => {
        if (!value) return 'Email is required';
        if (!/\S+@\S+\.\S+/.test(value)) return 'Email is invalid';
        return '';
      },
      password: (value) => {
        if (!value) return 'Password is required';
        if (value.length < 8) return 'Password must be at least 8 characters';
        return '';
      }
    },
    async (values) => {
      console.log('Register:', values);
    }
  );

  return (
    <form onSubmit={form.handleSubmit}>
      <div>
        <input
          name="username"
          value={form.values.username}
          onChange={form.handleChange}
          onBlur={form.handleBlur}
          placeholder="Username"
        />
        {form.errors.username && form.touched.username && (
          <span className="error">{form.errors.username}</span>
        )}
      </div>

      <div>
        <input
          name="email"
          type="email"
          value={form.values.email}
          onChange={form.handleChange}
          onBlur={form.handleBlur}
          placeholder="Email"
        />
        {form.errors.email && form.touched.email && (
          <span className="error">{form.errors.email}</span>
        )}
      </div>

      <div>
        <input
          name="password"
          type="password"
          value={form.values.password}
          onChange={form.handleChange}
          onBlur={form.handleBlur}
          placeholder="Password"
        />
        {form.errors.password && form.touched.password && (
          <span className="error">{form.errors.password}</span>
        )}
      </div>

      <button type="submit" disabled={!form.isFormValid || form.isSubmitting}>
        {form.isSubmitting ? 'Registering...' : 'Register'}
      </button>
      <button type="button" onClick={form.resetForm}>
        Reset
      </button>
    </form>
  );
}
```

### useFileUpload Hook:

```jsx
function useFileUpload(onUpload) {
  const [file, setFile] = useState(null);
  const [preview, setPreview] = useState('');
  const [isUploading, setIsUploading] = useState(false);
  const [error, setError] = useState('');

  const handleFileSelect = (e) => {
    const selectedFile = e.target.files[0];

    if (!selectedFile) return;

    // Validate file
    const validTypes = ['image/jpeg', 'image/png', 'image/gif'];
    const maxSize = 5 * 1024 * 1024; // 5MB

    if (!validTypes.includes(selectedFile.type)) {
      setError('Invalid file type. Please select an image.');
      return;
    }

    if (selectedFile.size > maxSize) {
      setError('File is too large. Maximum size is 5MB.');
      return;
    }

    setFile(selectedFile);
    setError('');

    // Create preview
    const reader = new FileReader();
    reader.onloadend = () => {
      setPreview(reader.result);
    };
    reader.readAsDataURL(selectedFile);
  };

  const handleUpload = async () => {
    if (!file) {
      setError('Please select a file');
      return;
    }

    setIsUploading(true);

    try {
      const formData = new FormData();
      formData.append('file', file);
      
      await onUpload(formData);
      
      // Reset after successful upload
      setFile(null);
      setPreview('');
    } catch (err) {
      setError(err.message || 'Upload failed');
    } finally {
      setIsUploading(false);
    }
  };

  const resetFile = () => {
    setFile(null);
    setPreview('');
    setError('');
  };

  return {
    file,
    preview,
    isUploading,
    error,
    handleFileSelect,
    handleUpload,
    resetFile
  };
}

// Usage
function ProfilePhotoUpload() {
  const upload = useFileUpload(async (formData) => {
    const response = await fetch('/api/upload-photo', {
      method: 'POST',
      body: formData
    });

    if (!response.ok) {
      throw new Error('Upload failed');
    }
  });

  return (
    <div>
      <input
        type="file"
        onChange={upload.handleFileSelect}
        accept="image/*"
        disabled={upload.isUploading}
      />

      {upload.preview && (
        <img src={upload.preview} alt="Preview" style={{ maxWidth: '200px' }} />
      )}

      {upload.error && <div className="error">{upload.error}</div>}

      <button
        onClick={upload.handleUpload}
        disabled={upload.isUploading || !upload.file}
      >
        {upload.isUploading ? 'Uploading...' : 'Upload Photo'}
      </button>

      {upload.file && (
        <button onClick={upload.resetFile} disabled={upload.isUploading}>
          Clear
        </button>
      )}
    </div>
  );
}
```

### useFormState Hook (Advanced):

```jsx
function useFormState(initialValues) {
  const [state, dispatch] = useReducer(formReducer, {
    values: initialValues,
    errors: {},
    touched: {},
    isSubmitting: false,
    submitCount: 0
  });

  const formReducer = (state, action) => {
    switch (action.type) {
      case 'SET_FIELD':
        return {
          ...state,
          values: {
            ...state.values,
            [action.field]: action.value
          }
        };

      case 'SET_ERROR':
        return {
          ...state,
          errors: {
            ...state.errors,
            [action.field]: action.error
          }
        };

      case 'TOUCH_FIELD':
        return {
          ...state,
          touched: {
            ...state.touched,
            [action.field]: true
          }
        };

      case 'START_SUBMIT':
        return {
          ...state,
          isSubmitting: true
        };

      case 'END_SUBMIT':
        return {
          ...state,
          isSubmitting: false,
          submitCount: state.submitCount + 1
        };

      case 'RESET':
        return {
          values: initialValues,
          errors: {},
          touched: {},
          isSubmitting: false,
          submitCount: 0
        };

      default:
        return state;
    }
  };

  return {
    ...state,
    setFieldValue: (field, value) => {
      dispatch({ type: 'SET_FIELD', field, value });
    },
    setFieldError: (field, error) => {
      dispatch({ type: 'SET_ERROR', field, error });
    },
    touchField: (field) => {
      dispatch({ type: 'TOUCH_FIELD', field });
    },
    startSubmit: () => {
      dispatch({ type: 'START_SUBMIT' });
    },
    endSubmit: () => {
      dispatch({ type: 'END_SUBMIT' });
    },
    reset: () => {
      dispatch({ type: 'RESET' });
    }
  };
}
```

### Best Practices for Custom Form Hooks:

1. **Keep hooks reusable** - Don't hard-code validation rules
2. **Separate concerns** - Keep validation logic separate
3. **Provide good defaults** - Make hooks work out of the box
4. **Document usage** - Show examples and prop requirements
5. **Handle edge cases** - Think about async operations, errors
6. **Optimize performance** - Use useCallback for handlers
7. **Type safety** - Use TypeScript for better DX

### Key Takeaways:

- Custom hooks reduce code duplication
- Encapsulate form logic in reusable hooks
- Easy to test and maintain
- Can be shared across projects
