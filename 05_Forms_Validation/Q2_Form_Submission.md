# Question 2: Handling Form Submission

## Question
How do you handle form submission, file uploads, and form reset in React?

## Answer

Handling form submission involves managing the submission process, handling files, and resetting form state.

### Basic Form Submission:

```jsx
import React, { useState } from 'react';

function BasicFormSubmission() {
  const [formData, setFormData] = useState({
    firstName: '',
    lastName: '',
    email: ''
  });
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [submitMessage, setSubmitMessage] = useState('');

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);

    try {
      // Simulate API call
      const response = await fetch('/api/users', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(formData)
      });

      if (response.ok) {
        setSubmitMessage('Form submitted successfully!');
        // Reset form
        setFormData({
          firstName: '',
          lastName: '',
          email: ''
        });
      } else {
        setSubmitMessage('Failed to submit form');
      }
    } catch (error) {
      setSubmitMessage('Error: ' + error.message);
    } finally {
      setIsSubmitting(false);
    }
  };

  const handleReset = () => {
    setFormData({
      firstName: '',
      lastName: '',
      email: ''
    });
    setSubmitMessage('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>First Name:</label>
        <input
          type="text"
          name="firstName"
          value={formData.firstName}
          onChange={handleChange}
          required
        />
      </div>

      <div>
        <label>Last Name:</label>
        <input
          type="text"
          name="lastName"
          value={formData.lastName}
          onChange={handleChange}
          required
        />
      </div>

      <div>
        <label>Email:</label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          required
        />
      </div>

      {submitMessage && (
        <div className={submitMessage.includes('success') ? 'success' : 'error'}>
          {submitMessage}
        </div>
      )}

      <div>
        <button type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Submitting...' : 'Submit'}
        </button>
        <button type="reset" onClick={handleReset}>
          Reset
        </button>
      </div>
    </form>
  );
}
```

### File Upload Handling:

```jsx
import React, { useState } from 'react';

function FileUploadForm() {
  const [selectedFile, setSelectedFile] = useState(null);
  const [previewUrl, setPreviewUrl] = useState('');
  const [isUploading, setIsUploading] = useState(false);
  const [uploadMessage, setUploadMessage] = useState('');

  const handleFileSelect = (e) => {
    const file = e.target.files[0];

    if (file) {
      // Validate file type
      const validTypes = ['image/jpeg', 'image/png', 'image/gif'];
      if (!validTypes.includes(file.type)) {
        setUploadMessage('Please select a valid image file');
        return;
      }

      // Validate file size (max 5MB)
      if (file.size > 5 * 1024 * 1024) {
        setUploadMessage('File size must be less than 5MB');
        return;
      }

      setSelectedFile(file);
      setUploadMessage('');

      // Create preview URL
      const reader = new FileReader();
      reader.onloadend = () => {
        setPreviewUrl(reader.result);
      };
      reader.readAsDataURL(file);
    }
  };

  const handleSubmit = async (e) => {
    e.preventDefault();

    if (!selectedFile) {
      setUploadMessage('Please select a file');
      return;
    }

    setIsUploading(true);

    try {
      const formData = new FormData();
      formData.append('file', selectedFile);

      const response = await fetch('/api/upload', {
        method: 'POST',
        body: formData
      });

      if (response.ok) {
        const data = await response.json();
        setUploadMessage('File uploaded successfully!');
        setSelectedFile(null);
        setPreviewUrl('');
      } else {
        setUploadMessage('Failed to upload file');
      }
    } catch (error) {
      setUploadMessage('Error: ' + error.message);
    } finally {
      setIsUploading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Select Image:</label>
        <input
          type="file"
          accept="image/*"
          onChange={handleFileSelect}
          disabled={isUploading}
        />
      </div>

      {previewUrl && (
        <div>
          <p>Preview:</p>
          <img src={previewUrl} alt="Preview" style={{ maxWidth: '200px' }} />
        </div>
      )}

      {selectedFile && (
        <p>Selected: {selectedFile.name} ({(selectedFile.size / 1024).toFixed(2)} KB)</p>
      )}

      {uploadMessage && (
        <div className={uploadMessage.includes('success') ? 'success' : 'error'}>
          {uploadMessage}
        </div>
      )}

      <button type="submit" disabled={isUploading || !selectedFile}>
        {isUploading ? 'Uploading...' : 'Upload'}
      </button>
    </form>
  );
}
```

### Multiple File Upload:

```jsx
function MultipleFileUpload() {
  const [selectedFiles, setSelectedFiles] = useState([]);
  const [uploadProgress, setUploadProgress] = useState({});
  const [isUploading, setIsUploading] = useState(false);

  const handleFileSelect = (e) => {
    const files = Array.from(e.target.files);
    setSelectedFiles(files);
    // Initialize progress for each file
    const progressMap = {};
    files.forEach((file, index) => {
      progressMap[index] = 0;
    });
    setUploadProgress(progressMap);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();

    if (selectedFiles.length === 0) {
      alert('Please select files');
      return;
    }

    setIsUploading(true);

    try {
      const uploadPromises = selectedFiles.map((file, index) => {
        const formData = new FormData();
        formData.append('file', file);

        return fetch('/api/upload', {
          method: 'POST',
          body: formData
        }).then(response => {
          setUploadProgress(prev => ({
            ...prev,
            [index]: 100
          }));
          return response.ok;
        });
      });

      const results = await Promise.all(uploadPromises);

      if (results.every(r => r)) {
        alert('All files uploaded successfully!');
        setSelectedFiles([]);
      }
    } catch (error) {
      alert('Error uploading files: ' + error.message);
    } finally {
      setIsUploading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Select Files:</label>
        <input
          type="file"
          multiple
          onChange={handleFileSelect}
          disabled={isUploading}
        />
      </div>

      {selectedFiles.length > 0 && (
        <div>
          <p>Files selected: {selectedFiles.length}</p>
          <ul>
            {selectedFiles.map((file, index) => (
              <li key={index}>
                {file.name}
                <div className="progress-bar">
                  <div
                    className="progress"
                    style={{ width: `${uploadProgress[index] || 0}%` }}
                  />
                </div>
              </li>
            ))}
          </ul>
        </div>
      )}

      <button type="submit" disabled={isUploading || selectedFiles.length === 0}>
        {isUploading ? 'Uploading...' : 'Upload Files'}
      </button>
    </form>
  );
}
```

### Form Submission with Error Handling:

```jsx
function AdvancedFormSubmission() {
  const [formData, setFormData] = useState({
    email: '',
    password: ''
  });
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [submitStatus, setSubmitStatus] = useState(null); // 'success', 'error', null

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
    // Clear error for this field when user starts typing
    if (errors[name]) {
      setErrors(prev => ({
        ...prev,
        [name]: ''
      }));
    }
  };

  const validateForm = () => {
    const newErrors = {};

    if (!formData.email) newErrors.email = 'Email is required';
    if (!formData.password) newErrors.password = 'Password is required';

    return newErrors;
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setSubmitStatus(null);

    // Validate form
    const newErrors = validateForm();
    if (Object.keys(newErrors).length > 0) {
      setErrors(newErrors);
      return;
    }

    setIsSubmitting(true);

    try {
      const response = await fetch('/api/login', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(formData),
        signal: AbortSignal.timeout(5000) // 5 second timeout
      });

      if (response.ok) {
        const data = await response.json();
        setSubmitStatus('success');
        // Clear form
        setFormData({ email: '', password: '' });
        setErrors({});
        // Show success message
        alert('Login successful!');
      } else if (response.status === 401) {
        setSubmitStatus('error');
        setErrors({
          form: 'Invalid email or password'
        });
      } else {
        setSubmitStatus('error');
        setErrors({
          form: 'Something went wrong. Please try again.'
        });
      }
    } catch (error) {
      setSubmitStatus('error');
      if (error.name === 'AbortError') {
        setErrors({
          form: 'Request timeout. Please try again.'
        });
      } else {
        setErrors({
          form: 'Network error: ' + error.message
        });
      }
    } finally {
      setIsSubmitting(false);
    }
  };

  const handleReset = () => {
    setFormData({ email: '', password: '' });
    setErrors({});
    setSubmitStatus(null);
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      {errors.form && (
        <div className="error-banner">{errors.form}</div>
      )}

      <div>
        <label>Email:</label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          disabled={isSubmitting}
          className={errors.email ? 'field-error' : ''}
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? 'email-error' : undefined}
        />
        {errors.email && (
          <span id="email-error" className="error-text">{errors.email}</span>
        )}
      </div>

      <div>
        <label>Password:</label>
        <input
          type="password"
          name="password"
          value={formData.password}
          onChange={handleChange}
          disabled={isSubmitting}
          className={errors.password ? 'field-error' : ''}
          aria-invalid={!!errors.password}
          aria-describedby={errors.password ? 'password-error' : undefined}
        />
        {errors.password && (
          <span id="password-error" className="error-text">{errors.password}</span>
        )}
      </div>

      <div className="button-group">
        <button
          type="submit"
          disabled={isSubmitting}
          className={isSubmitting ? 'loading' : ''}
        >
          {isSubmitting ? 'Logging in...' : 'Log In'}
        </button>
        <button
          type="reset"
          onClick={handleReset}
          disabled={isSubmitting}
        >
          Clear
        </button>
      </div>

      {submitStatus === 'success' && (
        <div className="success-message">Form submitted successfully!</div>
      )}
    </form>
  );
}
```

### Preventing Double Submission:

```jsx
function PreventDoubleSubmission() {
  const [formData, setFormData] = useState({ name: '' });
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();

    // Prevent double submission
    if (isSubmitting) return;

    setIsSubmitting(true);

    try {
      await fetch('/api/submit', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData)
      });

      setFormData({ name: '' });
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={formData.name}
        onChange={(e) => setFormData({ name: e.target.value })}
        disabled={isSubmitting}
      />
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Submitting...' : 'Submit'}
      </button>
    </form>
  );
}
```

### Key Takeaways:

1. **Always prevent default** - Use `e.preventDefault()`
2. **Handle loading state** - Disable form during submission
3. **Show feedback** - Display success/error messages
4. **Validate files** - Check type and size
5. **Handle errors gracefully** - Network errors, timeouts, etc.
6. **Prevent double submission** - Disable button while submitting
7. **Clear sensitive data** - Reset form after successful submission
8. **Use FormData for files** - Don't stringify file uploads
