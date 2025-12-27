# React 2025 Complete Developer Guide

## Table of Contents
1. [Core Concepts & Fundamentals](#core-concepts)
2. [React 19 Features & Latest Syntax](#react-19-features)
3. [Hooks Deep Dive](#hooks-deep-dive)
4. [State Management](#state-management)
5. [Server Components & Next.js](#server-components)
6. [Performance Optimization](#performance-optimization)
7. [Testing React Applications](#testing)
8. [Interview Questions & Answers](#interview-questions)

---

## Core Concepts & Fundamentals {#core-concepts}

### React, Elements, Components, and Nodes

**React** is a JavaScript library for building user interfaces using reusable, encapsulated components that manage their own state. It uses a virtual DOM to efficiently update the actual DOM.

**React Element** - An immutable plain JavaScript object describing a UI piece:
```javascript
const element = React.createElement('h1', { className: 'greeting' }, 'Hello!');
// JSX equivalent:
const element = <h1 className="greeting">Hello!</h1>;
```

**React Component** - A JavaScript function or class that returns a React element:
```javascript
// Functional component (preferred)
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// Class component (legacy)
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

**React Node** - Everything that can be rendered: strings, numbers, elements, arrays, portals, fragments, or booleans.

### JSX (JavaScript XML)

JSX is syntactic sugar that gets compiled to `React.createElement()` calls:

```javascript
// JSX
const element = <div className="container">
  <h1>Hello {name}</h1>
  <p>Welcome back</p>
</div>;

// Compiles to:
const element = React.createElement(
  'div',
  { className: 'container' },
  React.createElement('h1', null, 'Hello ', name),
  React.createElement('p', null, 'Welcome back')
);
```

### Props vs State

**Props** - Read-only, passed from parent to child, immutable:
```javascript
function Child({ name, age }) {
  return <p>{name} is {age} years old</p>;
}

<Child name="Alice" age={25} />
```

**State** - Mutable, managed within a component, triggers re-render when changed:
```javascript
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}
```

### Controlled vs Uncontrolled Components

**Controlled Component** - React state controls the input value:
```javascript
function Form() {
  const [email, setEmail] = useState('');
  
  return (
    <input
      type="email"
      value={email}
      onChange={(e) => setEmail(e.target.value)}
      placeholder="Enter email"
    />
  );
}
```

**Uncontrolled Component** - DOM manages the input value using refs:
```javascript
function Form() {
  const emailRef = useRef(null);
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(emailRef.current.value);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input ref={emailRef} type="email" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## React 19 Features & Latest Syntax {#react-19-features}

### Server Components

React 19 introduces Server Components that render on the server before sending to the client:

```javascript
// Server Component (default in Next.js 14)
export default async function UserProfile({ userId }) {
  const user = await fetchUserFromDB(userId);
  
  return <div>
    <h1>{user.name}</h1>
    <p>{user.bio}</p>
  </div>;
}

// Client Component (marked with 'use client')
'use client';

import { useState } from 'react';

export function InteractiveComponent() {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
      {isOpen && <p>Content</p>}
    </div>
  );
}
```

**Benefits of Server Components:**
- Reduced JavaScript bundle size
- Direct database access without exposing credentials
- Secrets remain on the server
- Improved initial page load

### New React 19 Hooks

**useActionState** - Manages form action states:
```javascript
'use client';

async function updateName(prevState, formData) {
  const name = formData.get('name');
  try {
    await updateUserInDB(name);
    return { success: true, message: 'Updated!' };
  } catch (error) {
    return { success: false, message: error.message };
  }
}

export function NameForm() {
  const [state, formAction, pending] = useActionState(updateName, null);
  
  return (
    <form action={formAction}>
      <input name="name" type="text" />
      <button disabled={pending}>{pending ? 'Updating...' : 'Update'}</button>
      {state?.message && <p>{state.message}</p>}
    </form>
  );
}
```

**useFormStatus** - Access form submission status:
```javascript
'use client';

import { useFormStatus } from 'react-dom';

export function SubmitButton() {
  const { pending } = useFormStatus();
  
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Submitting...' : 'Submit'}
    </button>
  );
}
```

**useOptimistic** - Update UI optimistically while async operation completes:
```javascript
'use client';

import { useOptimistic } from 'react';

export function TodoList({ todos, addTodo }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (state, newTodo) => [...state, newTodo]
  );
  
  const handleAddTodo = async (formData) => {
    const todo = formData.get('todo');
    addOptimisticTodo({ id: Date.now(), text: todo });
    await addTodo(todo);
  };
  
  return (
    <form action={handleAddTodo}>
      <input name="todo" />
      <button>Add</button>
      <ul>
        {optimisticTodos.map(t => <li key={t.id}>{t.text}</li>)}
      </ul>
    </form>
  );
}
```

**use()** - Unwrap promises in components:
```javascript
'use client';

import { use } from 'react';

async function getUser(userId) {
  const res = await fetch(`/api/users/${userId}`);
  return res.json();
}

export function UserCard({ userPromise }) {
  const user = use(userPromise);
  
  return <div>{user.name}</div>;
}
```

**useTransition** - Non-blocking state updates:
```javascript
'use client';

import { useTransition } from 'react';

export function SearchResults({ query }) {
  const [isPending, startTransition] = useTransition();
  const [results, setResults] = useState([]);
  
  const handleSearch = (newQuery) => {
    startTransition(async () => {
      const data = await fetch(`/api/search?q=${newQuery}`).then(r => r.json());
      setResults(data);
    });
  };
  
  return (
    <div>
      {isPending && <p>Searching...</p>}
      <ul>
        {results.map(r => <li key={r.id}>{r.name}</li>)}
      </ul>
    </div>
  );
}
```

---

## Hooks Deep Dive {#hooks-deep-dive}

### Rules of Hooks
1. Only call hooks at the top level (not in loops, conditions, or nested functions)
2. Only call hooks from React function components or custom hooks

### Essential Hooks

**useState** - Add state to functional components:
```javascript
const [state, setState] = useState(initialValue);
// Setter can be value or updater function
setState(newValue);
setState(prevState => prevState + 1);
```

**useEffect** - Side effects and cleanup:
```javascript
useEffect(() => {
  const subscription = subscribe();
  
  return () => subscription.unsubscribe(); // Cleanup
}, [dependency]); // Dependency array

// No dependency: runs after every render
// Empty array: runs once on mount
// [dependency]: runs when dependency changes
```

**useLayoutEffect** - Similar to useEffect but fires synchronously before DOM mutations:
```javascript
useLayoutEffect(() => {
  // Read layout from DOM
  const height = element.clientHeight;
  // Cause a layout recalculation
}, []);
```

**useContext** - Access context values:
```javascript
const theme = useContext(ThemeContext);
```

**useReducer** - Complex state logic:
```javascript
const [state, dispatch] = useReducer(reducer, initialState);

function reducer(state, action) {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    case 'DECREMENT':
      return { count: state.count - 1 };
    default:
      return state;
  }
}
```

**useRef** - Persist mutable values that don't cause re-render:
```javascript
const inputRef = useRef(null);

const handleFocus = () => inputRef.current?.focus();

return (
  <>
    <input ref={inputRef} />
    <button onClick={handleFocus}>Focus</button>
  </>
);
```

**useCallback** - Memoize function to prevent unnecessary re-renders:
```javascript
const handleClick = useCallback(() => {
  dispatch(action);
}, [dispatch]); // Only recreate if dispatch changes
```

**useMemo** - Memoize expensive computations:
```javascript
const memoizedValue = useMemo(() => {
  return expensiveCalculation(a, b);
}, [a, b]);
```

**useId** - Generate unique IDs for accessibility:
```javascript
const id = useId();

return (
  <>
    <label htmlFor={id}>Name:</label>
    <input id={id} type="text" />
  </>
);
```

---

## State Management {#state-management}

### React Context API

Good for: Theme, authentication, localization, small-medium apps

```javascript
// Create context
const UserContext = React.createContext();

// Provider component
export function UserProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);
  
  const value = { user, setUser, loading, setLoading };
  
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}

// Usage
export function useUser() {
  return useContext(UserContext);
}

// In component
function Profile() {
  const { user } = useUser();
  return <h1>{user?.name}</h1>;
}
```

**Performance Optimization:** Split contexts by update frequency:
```javascript
const UserContext = createContext(); // Slow updates
const UserActionsContext = createContext(); // Fast updates

export function UserProvider({ children }) {
  const [user, setUser] = useState(null);
  
  const actions = useMemo(() => ({
    updateUser: (data) => setUser(data),
  }), []);
  
  return (
    <UserContext.Provider value={user}>
      <UserActionsContext.Provider value={actions}>
        {children}
      </UserActionsContext.Provider>
    </UserContext.Provider>
  );
}
```

### Zustand State Management

Lightweight, hook-based state management:

```javascript
import { create } from 'zustand';

const useStore = create((set) => ({
  count: 0,
  user: null,
  
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  setUser: (user) => set({ user }),
  reset: () => set({ count: 0, user: null }),
}));

// Usage
function Counter() {
  const { count, increment, decrement } = useStore();
  
  return (
    <div>
      <p>{count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  );
}

// DevTools integration
import { devtools } from 'zustand/middleware';

const useStore = create(
  devtools((set) => ({
    // store logic
  }))
);
```

### Redux Toolkit (RTK)

Enterprise-grade state management:

```javascript
import { createSlice, configureStore } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    },
  },
});

const store = configureStore({
  reducer: {
    counter: counterSlice.reducer,
  },
});

// Usage in component
import { useDispatch, useSelector } from 'react-redux';

function Counter() {
  const dispatch = useDispatch();
  const count = useSelector((state) => state.counter.value);
  
  return (
    <div>
      <p>{count}</p>
      <button onClick={() => dispatch(counterSlice.actions.increment())}>
        +
      </button>
    </div>
  );
}
```

### Jotai (Atomic State Management)

Perfect for complex, interdependent state:

```javascript
import { atom, useAtom } from 'jotai';

const countAtom = atom(0);
const userAtom = atom({ name: '', age: 0 });
const derivedAtom = atom((get) => {
  const count = get(countAtom);
  return count * 2;
});

function Counter() {
  const [count, setCount] = useAtom(countAtom);
  const [doubled] = useAtom(derivedAtom);
  
  return (
    <div>
      <p>Count: {count}</p>
      <p>Doubled: {doubled}</p>
      <button onClick={() => setCount(c => c + 1)}>+</button>
    </div>
  );
}
```

### When to Use Which

| Use Case | Solution |
|----------|----------|
| Simple app, prop drilling | React Context API |
| Medium app, fast iterations | Zustand |
| Large enterprise app, complex logic | Redux Toolkit |
| Atomic state with dependencies | Jotai |

---

## Server Components & Next.js {#server-components}

### Next.js 14 App Router

File-based routing structure:
```
app/
├── layout.tsx (root layout)
├── page.tsx (home page)
├── dashboard/
│   ├── layout.tsx (dashboard layout)
│   ├── page.tsx (/dashboard)
│   └── settings/
│       └── page.tsx (/dashboard/settings)
└── api/
    └── route.ts (API endpoint)
```

### Server vs Client Components

```javascript
// Server Component (default) - fetch data, access secrets
export default async function Products() {
  const products = await db.products.findMany();
  
  return (
    <div>
      {products.map(p => (
        <ProductCard key={p.id} product={p}>
          <AddToCart productId={p.id} /> {/* Error: can't use state here */}
        </ProductCard>
      ))}
    </div>
  );
}

// Client Component - interactive features
'use client';

import { useState } from 'react';

export function AddToCart({ productId }) {
  const [added, setAdded] = useState(false);
  
  const handleAdd = async () => {
    await fetch('/api/cart', {
      method: 'POST',
      body: JSON.stringify({ productId }),
    });
    setAdded(true);
  };
  
  return <button onClick={handleAdd}>{added ? 'Added!' : 'Add'}</button>;
}
```

### Data Fetching in Server Components

```javascript
// Caching by default
async function getData() {
  const res = await fetch('https://api.example.com/data', {
    // Caches by default for the duration of the request
  });
  return res.json();
}

// Revalidate every 1 hour
async function getProducts() {
  const res = await fetch('https://api.example.com/products', {
    next: { revalidate: 3600 }
  });
  return res.json();
}

// Always fresh
async function getUser() {
  const res = await fetch('https://api.example.com/user', {
    cache: 'no-store'
  });
  return res.json();
}

export default async function Page() {
  const data = await getData();
  return <div>{data}</div>;
}
```

### Server Actions

```javascript
// actions.ts
'use server';

import { db } from '@/lib/db';

export async function createPost(formData) {
  const title = formData.get('title');
  const content = formData.get('content');
  
  const post = await db.posts.create({
    data: { title, content }
  });
  
  revalidatePath('/posts');
  return post;
}

// page.tsx
'use client';

import { createPost } from './actions';

export default function NewPost() {
  return (
    <form action={createPost}>
      <input name="title" placeholder="Title" />
      <textarea name="content" placeholder="Content" />
      <button type="submit">Publish</button>
    </form>
  );
}
```

---

## Performance Optimization {#performance-optimization}

### Code Splitting

```javascript
// Dynamic imports with React.lazy
import { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('./HeavyComponent'));

export default function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

### Memoization

```javascript
// Memoize expensive components
const MemoizedList = memo(function List({ items, onSelect }) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => onSelect(item)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});
```

### Virtual Lists for Large Data

```javascript
import { FixedSizeList as List } from 'react-window';

function LargeList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );
  
  return (
    <List
      height={600}
      itemCount={items.length}
      itemSize={35}
      width="100%"
    >
      {Row}
    </List>
  );
}
```

### Image Optimization

```javascript
// Next.js Image component handles optimization
import Image from 'next/image';

export default function Hero() {
  return (
    <Image
      src="/hero.jpg"
      alt="Hero"
      width={1200}
      height={600}
      priority // Load immediately
      sizes="(max-width: 768px) 100vw, 50vw"
    />
  );
}
```

---

## Testing React Applications {#testing}

### Jest & React Testing Library Setup

```bash
npm install --save-dev jest @testing-library/react @testing-library/jest-dom
```

### Basic Component Test

```javascript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './Button';

describe('Button', () => {
  it('renders button with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: /click me/i })).toBeInTheDocument();
  });
  
  it('calls onClick handler when clicked', async () => {
    const handleClick = jest.fn();
    const user = userEvent.setup();
    
    render(<Button onClick={handleClick}>Click</Button>);
    
    await user.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledOnce();
  });
});
```

### Testing Hooks

```javascript
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('increments count', () => {
    const { result } = renderHook(() => useCounter());
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });
});
```

### Testing Async Operations

```javascript
it('fetches and displays user data', async () => {
  global.fetch = jest.fn(() =>
    Promise.resolve({
      json: () => Promise.resolve({ name: 'John' })
    })
  );
  
  render(<UserProfile userId="1" />);
  
  expect(await screen.findByText('John')).toBeInTheDocument();
});
```

---

## Interview Questions & Answers {#interview-questions}

### Must-Know Concepts

**Q: What is the Virtual DOM and how does it improve performance?**

A: The Virtual DOM is a lightweight copy of the real DOM in memory. React:
1. Creates a Virtual DOM representation of components
2. When state changes, creates a new Virtual DOM
3. Compares (diffs) old and new Virtual DOM
4. Updates only changed elements in the real DOM

This reduces expensive DOM operations.

**Q: Explain React's reconciliation process.**

A: React's algorithm for determining which parts of the tree changed:
1. Components with different types → different trees
2. Elements with `key` prop → matched across renders
3. Uses keys to identify elements in lists

Without keys, React may re-render or lose state in lists.

**Q: What are React Fragments and when should you use them?**

A: Fragments allow grouping multiple elements without adding extra DOM nodes:
```javascript
// Instead of wrapper div
return <div><Item1 /><Item2 /></div>;

// Use Fragment
return <>
  <Item1 />
  <Item2 />
</>;
```

**Q: How do you handle errors in React?**

A: Error Boundaries catch errors in render, lifecycle methods, and constructors:
```javascript
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error(error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong</h1>;
    }
    return this.props.children;
  }
}
```

**Q: What is prop drilling and how do you solve it?**

A: Passing props through many intermediate components:
```javascript
// Prop drilling
<GrandParent user={user} />
  <Parent user={user} />
    <Child user={user} />

// Solutions: Context API or state management
<UserProvider>
  <Child /> // Direct access via useUser()
</UserProvider>
```

**Q: Explain Higher-Order Components (HOC).**

A: A pattern for reusing component logic:
```javascript
function withTheme(Component) {
  return function ThemedComponent(props) {
    const theme = useTheme();
    return <Component {...props} theme={theme} />;
  };
}

const ThemedButton = withTheme(Button);
```

**Q: What is the difference between useCallback and useMemo?**

A: 
- `useCallback` memoizes a function
- `useMemo` memoizes a value

```javascript
const memoizedCallback = useCallback(
  () => doSomething(a, b),
  [a, b]
);

const memoizedValue = useMemo(
  () => expensiveComputation(a, b),
  [a, b]
);
```

**Q: How do you optimize performance in React Context?**

A: Split contexts by update frequency:
```javascript
// Separate fast-updating and slow-updating state
<StateContext.Provider value={slowState}>
  <ActionsContext.Provider value={fastActions}>
    {children}
  </ActionsContext.Provider>
</StateContext.Provider>
```

---

## Best Practices Checklist

- [ ] Use functional components with hooks
- [ ] Implement error boundaries for error handling
- [ ] Optimize re-renders with React.memo, useMemo, useCallback
- [ ] Use React DevTools for debugging
- [ ] Write tests using Jest and React Testing Library
- [ ] Implement proper key props in lists
- [ ] Use TypeScript for type safety
- [ ] Follow React hooks rules strictly
- [ ] Use Next.js for server-side rendering and SEO
- [ ] Implement proper accessibility (aria labels, semantic HTML)