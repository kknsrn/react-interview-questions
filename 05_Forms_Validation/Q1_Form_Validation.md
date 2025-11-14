# Question 1: Form Validation Techniques

## Question
How do you validate forms in React? Show different validation approaches.

## Answer

Form validation is essential for ensuring data quality. Here are several approaches to validate forms in React.

### Basic Manual Validation:

```jsx
import React, { useState } from 'react';

function SimpleFormValidation() {
  const [formData, setFormData] = useState({
    email: '',
    password: ''
  });
  const [errors, setErrors] = useState({});

  const validateForm = () => {
    const newErrors = {};

    // Email validation
    if (!formData.email) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(formData.email)) {
      newErrors.email = 'Email is invalid';
    }

    // Password validation
    if (!formData.password) {
      newErrors.password = 'Password is required';
    } else if (formData.password.length < 8) {
      newErrors.password = 'Password must be at least 8 characters';
    }

    return newErrors;
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const newErrors = validateForm();

    if (Object.keys(newErrors).length === 0) {
      console.log('Form submitted:', formData);
      // Submit to server
    } else {
      setErrors(newErrors);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Email:</label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          className={errors.email ? 'error' : ''}
        />
        {errors.email && <span className="error-text">{errors.email}</span>}
      </div>

      <div>
        <label>Password:</label>
        <input
          type="password"
          name="password"
          value={formData.password}
          onChange={handleChange}
          className={errors.password ? 'error' : ''}
        />
        {errors.password && <span className="error-text">{errors.password}</span>}
      </div>

      <button type="submit">Login</button>
    </form>
  );
}
```

### Real-time Field Validation:

```jsx
function RealTimeValidationForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  });
  const [fieldErrors, setFieldErrors] = useState({});
  const [touched, setTouched] = useState({});

  const validateField = (name, value) => {
    switch (name) {
      case 'username':
        if (!value) return 'Username is required';
        if (value.length < 3) return 'Username must be at least 3 characters';
        if (!/^[a-zA-Z0-9_]+$/.test(value)) return 'Username can only contain letters, numbers, and underscores';
        return '';

      case 'email':
        if (!value) return 'Email is required';
        if (!/\S+@\S+\.\S+/.test(value)) return 'Email is invalid';
        return '';

      case 'password':
        if (!value) return 'Password is required';
        if (value.length < 8) return 'Password must be at least 8 characters';
        if (!/(?=.*[a-z])/.test(value)) return 'Password must contain lowercase letters';
        if (!/(?=.*[A-Z])/.test(value)) return 'Password must contain uppercase letters';
        if (!/(?=.*\d)/.test(value)) return 'Password must contain numbers';
        return '';

      case 'confirmPassword':
        if (!value) return 'Please confirm your password';
        if (value !== formData.password) return 'Passwords do not match';
        return '';

      default:
        return '';
    }
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));

    // Real-time validation if field is touched
    if (touched[name]) {
      const error = validateField(name, value);
      setFieldErrors(prev => ({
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

    const error = validateField(name, formData[name]);
    setFieldErrors(prev => ({
      ...prev,
      [name]: error
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    // Validate all fields on submit
    const allErrors = {};
    Object.keys(formData).forEach(field => {
      const error = validateField(field, formData[field]);
      if (error) allErrors[field] = error;
    });

    if (Object.keys(allErrors).length === 0) {
      console.log('Form submitted:', formData);
    } else {
      setFieldErrors(allErrors);
      setTouched(Object.keys(formData).reduce((acc, key) => ({ ...acc, [key]: true }), {}));
    }
  };

  const isFormValid = Object.keys(formData).every(field => !validateField(field, formData[field]));

  return (
    <form onSubmit={handleSubmit}>
      {['username', 'email', 'password', 'confirmPassword'].map(field => (
        <div key={field}>
          <label>{field.charAt(0).toUpperCase() + field.slice(1)}:</label>
          <input
            type={field.includes('password') ? 'password' : field === 'email' ? 'email' : 'text'}
            name={field}
            value={formData[field]}
            onChange={handleChange}
            onBlur={handleBlur}
            className={fieldErrors[field] ? 'error' : ''}
          />
          {fieldErrors[field] && touched[field] && (
            <span className="error-text">{fieldErrors[field]}</span>
          )}
          {!fieldErrors[field] && touched[field] && (
            <span className="success-text">✓</span>
          )}
        </div>
      ))}

      <button type="submit" disabled={!isFormValid}>Register</button>
    </form>
  );
}
```

### Using React Hook Form (Recommended):

```jsx
import React from 'react';
import { useForm } from 'react-hook-form';

function ReactHookFormExample() {
  const {
    register,
    handleSubmit,
    watch,
    formState: { errors }
  } = useForm({
    defaultValues: {
      email: '',
      password: ''
    }
  });

  const onSubmit = (data) => {
    console.log('Form submitted:', data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <label>Email:</label>
        <input
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /\S+@\S+\.\S+/,
              message: 'Email is invalid'
            }
          })}
        />
        {errors.email && <span className="error-text">{errors.email.message}</span>}
      </div>

      <div>
        <label>Password:</label>
        <input
          type="password"
          {...register('password', {
            required: 'Password is required',
            minLength: {
              value: 8,
              message: 'Password must be at least 8 characters'
            }
          })}
        />
        {errors.password && <span className="error-text">{errors.password.message}</span>}
      </div>

      <button type="submit">Submit</button>
    </form>
  );
}
```

### Complex Form with Formik:

```jsx
import React from 'react';
import { Formik, Form, Field, ErrorMessage, FieldArray } from 'formik';
import * as Yup from 'yup';

// Define validation schema
const validationSchema = Yup.object().shape({
  firstName: Yup.string()
    .required('First name is required')
    .min(2, 'First name must be at least 2 characters'),
  lastName: Yup.string()
    .required('Last name is required'),
  email: Yup.string()
    .email('Invalid email')
    .required('Email is required'),
  addresses: Yup.array().of(
    Yup.object().shape({
      street: Yup.string().required('Street is required'),
      city: Yup.string().required('City is required'),
      zipCode: Yup.string()
        .matches(/^\d{5}$/, 'Zip code must be 5 digits')
        .required('Zip code is required')
    })
  )
});

function FormikExample() {
  return (
    <Formik
      initialValues={{
        firstName: '',
        lastName: '',
        email: '',
        addresses: [{ street: '', city: '', zipCode: '' }]
      }}
      validationSchema={validationSchema}
      onSubmit={(values) => {
        console.log('Form submitted:', values);
      }}
    >
      {({ values, errors, touched }) => (
        <Form>
          <div>
            <label>First Name:</label>
            <Field name="firstName" />
            <ErrorMessage name="firstName">
              {msg => <span className="error">{msg}</span>}
            </ErrorMessage>
          </div>

          <div>
            <label>Last Name:</label>
            <Field name="lastName" />
            <ErrorMessage name="lastName">
              {msg => <span className="error">{msg}</span>}
            </ErrorMessage>
          </div>

          <div>
            <label>Email:</label>
            <Field name="email" type="email" />
            <ErrorMessage name="email">
              {msg => <span className="error">{msg}</span>}
            </ErrorMessage>
          </div>

          <fieldset>
            <legend>Addresses</legend>
            <FieldArray name="addresses">
              {(fieldArrayProps) => {
                const { push, remove, form } = fieldArrayProps;
                const { values } = form;
                const { addresses } = values;

                return (
                  <div>
                    {addresses.map((address, index) => (
                      <div key={index}>
                        <Field
                          name={`addresses.${index}.street`}
                          placeholder="Street"
                        />
                        <ErrorMessage name={`addresses.${index}.street`}>
                          {msg => <span className="error">{msg}</span>}
                        </ErrorMessage>

                        <Field
                          name={`addresses.${index}.city`}
                          placeholder="City"
                        />
                        <ErrorMessage name={`addresses.${index}.city`}>
                          {msg => <span className="error">{msg}</span>}
                        </ErrorMessage>

                        <Field
                          name={`addresses.${index}.zipCode`}
                          placeholder="Zip Code"
                        />
                        <ErrorMessage name={`addresses.${index}.zipCode`}>
                          {msg => <span className="error">{msg}</span>}
                        </ErrorMessage>

                        <button
                          type="button"
                          onClick={() => remove(index)}
                        >
                          Remove
                        </button>
                      </div>
                    ))}
                    <button
                      type="button"
                      onClick={() => push({ street: '', city: '', zipCode: '' })}
                    >
                      Add Address
                    </button>
                  </div>
                );
              }}
            </FieldArray>
          </fieldset>

          <button type="submit">Submit</button>
        </Form>
      )}
    </Formik>
  );
}
```

### Async Validation:

```jsx
function AsyncValidationForm() {
  const [formData, setFormData] = useState({
    username: ''
  });
  const [errors, setErrors] = useState({});
  const [isValidating, setIsValidating] = useState(false);

  // Simulate API call to check username availability
  const checkUsernameAvailability = async (username) => {
    setIsValidating(true);
    try {
      await new Promise(resolve => setTimeout(resolve, 1000)); // Simulate API call
      
      const takenUsernames = ['john', 'admin', 'user'];
      if (takenUsernames.includes(username.toLowerCase())) {
        return 'Username is already taken';
      }
      return '';
    } finally {
      setIsValidating(false);
    }
  };

  const handleChange = async (e) => {
    const { value } = e.target;
    setFormData({ username: value });

    if (value.length >= 3) {
      const error = await checkUsernameAvailability(value);
      setErrors({ username: error });
    }
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!errors.username && formData.username) {
      console.log('Form submitted:', formData);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Username:</label>
        <input
          name="username"
          value={formData.username}
          onChange={handleChange}
        />
        {isValidating && <span>Checking...</span>}
        {errors.username && <span className="error">{errors.username}</span>}
        {!errors.username && formData.username && <span className="success">✓ Available</span>}
      </div>
      <button type="submit" disabled={!formData.username || !!errors.username}>
        Register
      </button>
    </form>
  );
}
```

### Validation Comparison:

| Approach | Pros | Cons |
|----------|------|------|
| Manual | Full control | Repetitive, error-prone |
| React Hook Form | Lightweight, performant | Less features |
| Formik | Feature-rich, flexible | Larger bundle size |
| Yup | Type-safe validation | Verbose for complex forms |

### Best Practices:

1. **Validate on blur** - Don't overwhelm with real-time errors
2. **Show success indicators** - Visual feedback is important
3. **Clear error messages** - Be specific, not generic
4. **Server-side validation** - Always validate on the backend
5. **Disable submit** - Until all fields are valid
6. **Sanitize input** - Prevent XSS attacks
7. **Use appropriate input types** - `type="email"` for emails, etc.
