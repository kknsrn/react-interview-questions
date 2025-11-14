# Question 1: Compound Components Pattern

## Question
Explain the Compound Components pattern and its benefits.

## Answer

The Compound Components pattern is an advanced React pattern where a set of components work together to manage shared implicit state. It's useful for creating flexible, composable component APIs.

### Basic Example: Accordion Component

```jsx
import React, { createContext, useContext, useState } from 'react';

// Context for sharing state between compound components
const AccordionContext = createContext();

function useAccordion() {
  const context = useContext(AccordionContext);
  if (!context) {
    throw new Error('Accordion.* must be used within Accordion component');
  }
  return context;
}

// Parent Component - manages state
export function Accordion({ children }) {
  const [activeId, setActiveId] = useState(null);

  return (
    <AccordionContext.Provider value={{ activeId, setActiveId }}>
      <div className="accordion">
        {children}
      </div>
    </AccordionContext.Provider>
  );
}

// Item Component - compound component
export function AccordionItem({ id, children }) {
  return (
    <div className="accordion-item" data-id={id}>
      {children}
    </div>
  );
}

// Trigger Component - manages click
export function AccordionTrigger({ id, children }) {
  const { activeId, setActiveId } = useAccordion();

  const handleClick = () => {
    setActiveId(activeId === id ? null : id);
  };

  return (
    <button
      className={`accordion-trigger ${activeId === id ? 'active' : ''}`}
      onClick={handleClick}
    >
      {children}
    </button>
  );
}

// Panel Component - shows/hides content
export function AccordionPanel({ id, children }) {
  const { activeId } = useAccordion();

  return (
    <div
      className={`accordion-panel ${activeId === id ? 'open' : 'closed'}`}
      hidden={activeId !== id}
    >
      {children}
    </div>
  );
}

// Usage
function MyAccordion() {
  return (
    <Accordion>
      <AccordionItem id="1">
        <AccordionTrigger id="1">Section 1</AccordionTrigger>
        <AccordionPanel id="1">
          <p>Content for section 1</p>
        </AccordionPanel>
      </AccordionItem>

      <AccordionItem id="2">
        <AccordionTrigger id="2">Section 2</AccordionTrigger>
        <AccordionPanel id="2">
          <p>Content for section 2</p>
        </AccordionPanel>
      </AccordionItem>

      <AccordionItem id="3">
        <AccordionTrigger id="3">Section 3</AccordionTrigger>
        <AccordionPanel id="3">
          <p>Content for section 3</p>
        </AccordionPanel>
      </AccordionItem>
    </Accordion>
  );
}
```

### Advanced Example: Dropdown/Menu Component

```jsx
import React, { createContext, useContext, useState, useRef, useEffect } from 'react';

const MenuContext = createContext();

function useMenu() {
  const context = useContext(MenuContext);
  if (!context) {
    throw new Error('Menu.* must be used within Menu component');
  }
  return context;
}

export function Menu({ children }) {
  const [isOpen, setIsOpen] = useState(false);
  const menuRef = useRef(null);

  // Close menu when clicking outside
  useEffect(() => {
    function handleClickOutside(event) {
      if (menuRef.current && !menuRef.current.contains(event.target)) {
        setIsOpen(false);
      }
    }

    document.addEventListener('mousedown', handleClickOutside);
    return () => document.removeEventListener('mousedown', handleClickOutside);
  }, []);

  return (
    <MenuContext.Provider value={{ isOpen, setIsOpen }}>
      <div className="menu" ref={menuRef}>
        {children}
      </div>
    </MenuContext.Provider>
  );
}

export function MenuButton({ children }) {
  const { isOpen, setIsOpen } = useMenu();

  return (
    <button
      className={`menu-button ${isOpen ? 'open' : ''}`}
      onClick={() => setIsOpen(!isOpen)}
      aria-haspopup="true"
      aria-expanded={isOpen}
    >
      {children}
    </button>
  );
}

export function MenuItems({ children }) {
  const { isOpen } = useMenu();

  return (
    <>
      {isOpen && (
        <div className="menu-items">
          {children}
        </div>
      )}
    </>
  );
}

export function MenuItem({ children, onClick }) {
  const { setIsOpen } = useMenu();

  const handleClick = (e) => {
    onClick?.(e);
    setIsOpen(false);
  };

  return (
    <div className="menu-item" onClick={handleClick} role="menuitem">
      {children}
    </div>
  );
}

// Usage
function UserMenu() {
  return (
    <Menu>
      <MenuButton>
        👤 Profile
      </MenuButton>
      <MenuItems>
        <MenuItem onClick={() => console.log('View Profile')}>
          View Profile
        </MenuItem>
        <MenuItem onClick={() => console.log('Settings')}>
          Settings
        </MenuItem>
        <MenuItem onClick={() => console.log('Logout')}>
          Logout
        </MenuItem>
      </MenuItems>
    </Menu>
  );
}
```

### Tabs Component Example

```jsx
import React, { createContext, useContext, useState } from 'react';

const TabsContext = createContext();

function useTabs() {
  const context = useContext(TabsContext);
  if (!context) {
    throw new Error('Tabs.* must be used within Tabs component');
  }
  return context;
}

export function Tabs({ children, defaultTab }) {
  const [activeTab, setActiveTab] = useState(defaultTab || 0);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">
        {children}
      </div>
    </TabsContext.Provider>
  );
}

export function TabsList({ children }) {
  return (
    <div className="tabs-list" role="tablist">
      {children}
    </div>
  );
}

export function TabsTrigger({ index, children }) {
  const { activeTab, setActiveTab } = useTabs();

  return (
    <button
      className={`tab-trigger ${activeTab === index ? 'active' : ''}`}
      onClick={() => setActiveTab(index)}
      role="tab"
      aria-selected={activeTab === index}
    >
      {children}
    </button>
  );
}

export function TabsContent({ index, children }) {
  const { activeTab } = useTabs();

  return (
    <>
      {activeTab === index && (
        <div className="tab-content" role="tabpanel">
          {children}
        </div>
      )}
    </>
  );
}

// Usage
function MyTabs() {
  return (
    <Tabs defaultTab={0}>
      <TabsList>
        <TabsTrigger index={0}>Tab 1</TabsTrigger>
        <TabsTrigger index={1}>Tab 2</TabsTrigger>
        <TabsTrigger index={2}>Tab 3</TabsTrigger>
      </TabsList>

      <TabsContent index={0}>
        <p>Content for tab 1</p>
      </TabsContent>

      <TabsContent index={1}>
        <p>Content for tab 2</p>
      </TabsContent>

      <TabsContent index={2}>
        <p>Content for tab 3</p>
      </TabsContent>
    </Tabs>
  );
}
```

### Modal/Dialog Component

```jsx
import React, { createContext, useContext, useState } from 'react';
import ReactDOM from 'react-dom';

const DialogContext = createContext();

function useDialog() {
  const context = useContext(DialogContext);
  if (!context) {
    throw new Error('Dialog.* must be used within Dialog component');
  }
  return context;
}

export function Dialog({ children }) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <DialogContext.Provider value={{ isOpen, setIsOpen }}>
      <div>
        {children}
      </div>
    </DialogContext.Provider>
  );
}

export function DialogTrigger({ children }) {
  const { setIsOpen } = useDialog();

  return (
    <button onClick={() => setIsOpen(true)}>
      {children}
    </button>
  );
}

export function DialogContent({ children, title }) {
  const { isOpen, setIsOpen } = useDialog();

  if (!isOpen) return null;

  return ReactDOM.createPortal(
    <div className="dialog-overlay" onClick={() => setIsOpen(false)}>
      <div className="dialog-content" onClick={(e) => e.stopPropagation()}>
        <div className="dialog-header">
          <h2>{title}</h2>
          <button onClick={() => setIsOpen(false)}>&times;</button>
        </div>
        <div className="dialog-body">
          {children}
        </div>
      </div>
    </div>,
    document.body
  );
}

export function DialogActions({ children }) {
  return (
    <div className="dialog-actions">
      {children}
    </div>
  );
}

// Usage
function ConfirmDialog() {
  return (
    <Dialog>
      <DialogTrigger>Delete Item</DialogTrigger>

      <DialogContent title="Confirm Delete">
        <p>Are you sure you want to delete this item?</p>
        <DialogActions>
          <button onClick={() => console.log('Deleted')}>Delete</button>
          <button>Cancel</button>
        </DialogActions>
      </DialogContent>
    </Dialog>
  );
}
```

### Benefits of Compound Components:

1. **Implicit State Management** - Components share state implicitly
2. **Flexible API** - Users can arrange components as needed
3. **Separation of Concerns** - Each component has a single responsibility
4. **Easy to Compose** - Components work well together
5. **Readable JSX** - Clear intent when reading component hierarchy
6. **Accessible** - Easier to implement ARIA attributes

### Comparison: Before and After

**❌ Without Compound Components (rigid API):**

```jsx
// Fixed structure, hard to customize
<Tabs 
  tabs={[
    { id: 1, label: 'Tab 1', content: <p>Content 1</p> },
    { id: 2, label: 'Tab 2', content: <p>Content 2</p> }
  ]}
  activeTab={0}
  onTabChange={handleChange}
/>
```

**✅ With Compound Components (flexible API):**

```jsx
// Flexible structure, easy to customize
<Tabs defaultTab={0}>
  <TabsList>
    <TabsTrigger index={0}>Tab 1</TabsTrigger>
    <TabsTrigger index={1}>Tab 2</TabsTrigger>
  </TabsList>
  <TabsContent index={0}>Content 1</TabsContent>
  <TabsContent index={1}>Content 2</TabsContent>
</Tabs>
```

### Key Takeaways:

- Compound Components provide flexible, composable APIs
- Use context to share state between components
- Create custom hooks for accessing context
- Provide clear error messages if used incorrectly
- Perfect for complex UI patterns (modals, menus, tabs, etc.)
