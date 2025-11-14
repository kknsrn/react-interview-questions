# React Interview Coding Challenges

Practice these challenges to solidify your React knowledge!

---

## 🎯 Beginner Challenges

### Challenge 1: Build a Counter with Increment/Decrement
**Difficulty:** ⭐ Easy

**Requirements:**
- Display a count number
- Increment button
- Decrement button
- Reset button

```jsx
// Solution guide in Q1_useState.md
```

### Challenge 2: Simple Todo List
**Difficulty:** ⭐ Easy

**Requirements:**
- Add todo
- Display todos list
- Mark complete/incomplete
- Delete todo
- Show total count

```jsx
// Solution guide in Q3_Lifting_State_Up.md
```

### Challenge 3: Form with Validation
**Difficulty:** ⭐⭐ Medium

**Requirements:**
- Email input with validation
- Password input with strength indicator
- Submit button (disabled if invalid)
- Show error messages

```jsx
// Solution guide in Q1_Form_Validation.md
```

---

## 🎯 Intermediate Challenges

### Challenge 4: Shopping Cart
**Difficulty:** ⭐⭐ Medium

**Requirements:**
- Display products
- Add to cart
- Remove from cart
- Update quantity
- Calculate total price
- Cart count in header

```jsx
// Solution guide in Q2_Controlled_Uncontrolled.md
// and Q3_Lifting_State_Up.md
```

### Challenge 5: Theme Switcher with Context
**Difficulty:** ⭐⭐ Medium

**Requirements:**
- Light/Dark theme toggle
- Apply theme to entire app
- Persist theme to localStorage
- Multiple components use theme

```jsx
// Solution guide in Q1_Context_Basics.md
```

### Challenge 6: Data Fetching with Loading States
**Difficulty:** ⭐⭐ Medium

**Requirements:**
- Fetch user data from API
- Show loading state
- Show error state
- Display data when loaded
- Retry on error

```jsx
// Solution guide in Q2_useEffect.md
```

---

## 🎯 Advanced Challenges

### Challenge 7: Custom Form Hook
**Difficulty:** ⭐⭐⭐ Hard

**Requirements:**
- Create useForm custom hook
- Handle form values
- Validate fields
- Track touched fields
- Handle form submission
- Reset form

```jsx
// Solution guide in Q3_Custom_Form_Hooks.md
```

### Challenge 8: Compound Component (Tabs)
**Difficulty:** ⭐⭐⭐ Hard

**Requirements:**
- Tabs component with compound API
- Tab triggers
- Tab panels
- Switch between tabs
- Flexible structure

```jsx
// Solution guide in Q1_Compound_Components.md
```

### Challenge 9: Authentication System
**Difficulty:** ⭐⭐⭐ Hard

**Requirements:**
- Login form
- Auth context
- Protected routes
- Logout functionality
- Persist auth state

```jsx
// Solution guide in Q1_Context_Basics.md
// and Q2_useEffect.md
```

### Challenge 10: Advanced Todo App
**Difficulty:** ⭐⭐⭐⭐ Very Hard

**Requirements:**
- CRUD operations (Create, Read, Update, Delete)
- Filter (all, active, completed)
- Sort functionality
- Persist to localStorage
- Undo functionality (useReducer)
- Performance optimized

```jsx
// Solution guide in Q3_useContext_useReducer.md
// and Q1_Memoization.md
```

---

## 💡 Challenge Solutions Strategy

### For Each Challenge:
1. **Read the requirements** carefully
2. **Plan your component structure** (draw it out)
3. **Identify state management** needs
4. **Write tests** first (TDD)
5. **Implement** the solution
6. **Optimize** performance
7. **Handle edge cases**

### Example: Todo List Challenge

```jsx
// 1. Plan structure
// TodoApp (main)
//   ├── AddTodoForm
//   ├── TodoFilter
//   └── TodoList
//       └── TodoItem

// 2. Identify state
// - todos: array of todo objects
// - filter: all/active/completed

// 3. Write tests (pseudocode)
// test("add todo")
// test("toggle complete")
// test("delete todo")
// test("filter todos")

// 4. Implement
// (see Q3_Lifting_State_Up.md for full example)

// 5. Optimize
// - Memoize TodoItem
// - useCallback for handlers

// 6. Handle edge cases
// - Empty list
// - Duplicate names
// - Persistence
```

---

## 📊 Difficulty Progression

```
Week 1: Challenges 1-3 (Beginner)
Week 2: Challenges 4-6 (Intermediate)
Week 3: Challenges 7-9 (Advanced)
Week 4: Challenge 10 (Very Hard)
```

---

## 🔍 Common Interview Variations

### Variation 1: Todo List with LocalStorage
**Based on:** Challenge 2

Add:
- Save to localStorage after each action
- Load from localStorage on mount
- Handle localStorage errors

### Variation 2: API Integration for Products
**Based on:** Challenge 4

Add:
- Fetch products from mock API
- Handle loading/error states
- Pagination
- Search/filter

### Variation 3: Multi-step Form
**Based on:** Challenge 3

Add:
- Step 1: Basic info
- Step 2: Address
- Step 3: Review
- Navigation between steps

### Variation 4: Real-time Collaboration
**Based on:** Challenge 10

Add:
- WebSocket for real-time updates
- Conflict resolution
- User awareness

---

## 🎓 Interview Tips for Coding Challenges

### Do:
- ✅ **Ask clarifying questions** - "Should I persist data?"
- ✅ **Explain your approach** - "I'll use Context API for this"
- ✅ **Start simple** - Get basics working first
- ✅ **Test as you go** - Don't wait until the end
- ✅ **Handle errors** - Show you think about edge cases
- ✅ **Discuss trade-offs** - "I could also use Redux"
- ✅ **Refactor** - Show clean code practices

### Don't:
- ❌ Jump to implementation immediately
- ❌ Ignore requirements
- ❌ Copy-paste without understanding
- ❌ Forget about performance
- ❌ Skip error handling
- ❌ Write hacky code
- ❌ Be silent - explain your thinking

---

## 📝 Template for Solving Challenges

```jsx
// 1. Understand Requirements
// What does the component need to do?
// What state do I need?
// What are the edge cases?

// 2. Create Component Structure
// Draft your component hierarchy

// 3. Create Tests
describe('ComponentName', () => {
  test('should ...', () => {
    // test code
  });
});

// 4. Implement Basic Version
function Component() {
  // basic implementation
}

// 5. Add Features
// Validation, error handling, etc.

// 6. Optimize
// Memoization, useCallback, etc.

// 7. Final Review
// Clean code? All tests pass? Edge cases handled?
```

---

## 🚀 How to Use These Challenges

### Self-Study
1. Pick a challenge
2. Attempt without looking at solutions
3. Check your approach
4. Review solution guide in the corresponding Q&A file
5. Refactor your code

### Interview Simulation
1. Set a time limit (30-45 minutes for medium, 60 for hard)
2. Use browser DevTools only (no external help)
3. Explain your approach before coding
4. Ask questions if unclear
5. Submit working solution

### Group Practice
1. Work on same challenge in pairs
2. Discuss approach first
3. Code together
4. Review and refactor
5. Learn from differences

---

## 💪 Progressive Difficulty Scale

**Beginner (Easy):**
- Basic state management
- Simple rendering
- No API calls
- No complex patterns

**Intermediate (Medium):**
- Multiple state variables
- Form handling
- API integration
- Basic hooks combinations

**Advanced (Hard):**
- Custom hooks
- Multiple contexts
- Complex state logic
- Performance optimization

**Very Hard (Extreme):**
- Complete feature
- Multiple concepts
- Edge case handling
- Production-ready code

---

## 🎯 Challenge Mapping to Topics

| Challenge | Topics | Difficulty |
|-----------|--------|-----------|
| 1. Counter | useState | ⭐ |
| 2. Todo List | useState, map, filter | ⭐ |
| 3. Form Validation | useState, validation | ⭐⭐ |
| 4. Shopping Cart | Lifting State Up | ⭐⭐ |
| 5. Theme Context | useContext | ⭐⭐ |
| 6. Data Fetching | useEffect, async | ⭐⭐ |
| 7. Custom Hook | Custom Hooks | ⭐⭐⭐ |
| 8. Tabs Component | Compound Components | ⭐⭐⭐ |
| 9. Auth System | Context, Effects | ⭐⭐⭐ |
| 10. Advanced Todo | useReducer, Optimization | ⭐⭐⭐⭐ |

---

## ✨ Bonus Challenges

### Bonus 1: Infinite Scroll
Implement a list that loads more items as user scrolls

### Bonus 2: Autocomplete
Search input with matching suggestions

### Bonus 3: Image Gallery
Gallery with lazy loading and navigation

### Bonus 4: Real-time Chat
WebSocket-based messaging system

### Bonus 5: File Upload Progress
Show progress bar while uploading files

---

## 📊 Success Metrics

You're ready for React interviews when you can:
- [ ] Complete Challenge 1-3 in 15 minutes each
- [ ] Complete Challenge 4-6 in 30 minutes each
- [ ] Complete Challenge 7-9 in 45 minutes each
- [ ] Complete Challenge 10 in 60 minutes
- [ ] Explain your approach clearly
- [ ] Write clean, readable code
- [ ] Handle edge cases
- [ ] Think about performance
- [ ] Write tests for your code
- [ ] Discuss alternatives

---

## 🎓 After Completing Challenges

1. **Review solutions** in Q&A documents
2. **Compare approaches** with different solutions
3. **Optimize** your code further
4. **Add tests** for edge cases
5. **Try variations** mentioned above
6. **Teach someone** else - best way to learn
7. **Build real projects** combining challenges

---

## 💡 Pro Tips

1. **Start with pseudocode** - Plan before coding
2. **Use console.log** liberally - Debug as you go
3. **Test frequently** - Don't wait until the end
4. **Refactor** - Make code cleaner after it works
5. **Ask questions** - In interviews, clarify requirements
6. **Think out loud** - Explain what you're doing
7. **Handle errors** - Show production-ready thinking
8. **Optimize** - But only after basic version works

---

Happy Coding! 🚀

Each challenge builds on previous concepts. Complete them in order for best learning outcomes.
