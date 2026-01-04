# React

## Presentation

**React** is a JS/TS library to build user interfaces, open-sourced by Facebook in 2013 and still one of the de-facto standards.

It offers in our project: 
- *Code structuration and maintanability* through embedded components
- *Type safety* with TS
- Good *Dev experience* thanks to fast prototyping with Vite

### Pros and Cons

| Feature | Description | vs. Other Frameworks (Vue/Angular) |
| :--- | :--- | :--- |
| **Component-Based** | Builds encapsulated components that manage their own state. | Similar to Vue, but more flexible than Angular's rigid structure. |
| **Declarative** | Design simple views for each state; React updates the DOM efficiently. | More intuitive for UI logic than imperative DOM manipulation. |
| **Ecosystem** | Massive community, and choice of plugins | Larger than Vue or Svelte. |
| **JSX/TSX** | Syntax extension mixing HTML with JavaScript/TypeScript. | steeper learning curve than Vue's template syntax but offers full JS/TS power. |
| **"Unopinionated"** | It is a library, not a full framework. | Requires decisions on routing/state management (unlike Angular). |

## Setup

Launch dev server with `npm run dev`
cf [[Vite]]

### Project structure (subject to change)

```text
/
├── index.html              # Entry point
└── src/
    ├── main.tsx            # React root rendering
    ├── App.tsx             # Main application component & Routing
    ├── index.ts            # Global exports
    ├── components/         # Atomic Design folder
    │   ├── atoms/          # Basic building blocks (Buttons, Inputs, Icons)
    │   ├── molecules/      # Groups of atoms (Navbar)
    │   └── organisms/      # Complex sections
    └── pages/              # Full page views (Home, Profile)
```

## Methodology to build a page

1.  **Mock Data:** Start with a JSON representation of the data you need according to consumed API specs
2.  **Breakdown:** Visually decompose the UI into **Components**
3.  **Prototype:** (Optional) Use tools like [StackBlitz](https://stackblitz.com/) for rapid prototyping.
4.  **Implementation:** Build the components in TypeScript.
  - declare interface and types for props
  - declare returned HTML elements and/or components
  - style
5.  **Testing:** Done at 2. if TDD methodology

## TSX and component structure

- TS that generates JS manipulating the DOM
- some attributes differ from HTML : eg `className`, `htmlFor`

## State, hooks and lifecycle

* **useState:** For tracking data that changes.
* **useEffect:** For side effects (replaces lifecycle methods like `componentDidMount`).

## Lists and keys

* When rendering lists, always provide a unique `key` to help React identify changed items.

<details>
<summary>Example</summary>

```tsx
const MatchHistory = ({ matches }: { matches: Match[] }) => (
  <ul>
    {matches.map((match) => (
      <li key={match.id}> 
        {match.opponent} - {match.score}
      </li>
    ))}
  </ul>
);
```

</details>

## Forms

## Context API

- Avoid "prop drilling" (passing data through many layers) by using Context for global data like User or Auth

<details>
<summary>Example</summary>

```tsx
// src/context/AuthContext.tsx
import { createContext, useContext } from 'react';

const AuthContext = createContext<User | null>(null);

export const useAuth = () => useContext(AuthContext);

export const AuthProvider = ({ children, user }) => (
  <AuthContext.Provider value={user}>
    {children}
  </AuthContext.Provider>
);
```

</details>

## React Router

- Manage navigation in `App.tsx`

<details>
<summary>Example</summary>

```tsx
// src/App.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { Home } from './pages/Home';
import { Game } from './pages/Game';

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/game/:id" element={<Game />} />
      </Routes>
    </BrowserRouter>
  );
}
```

</details>

## Do's & Don'ts

| ✅ Do | ❌ Don't |
| :--- | :--- |
| **Use Fragments `<>...</>`** to group elements without adding extra nodes to the DOM. | Wrap everything in unnecessary `<div>` tags (leads to "div soup"). |
| **Keep Components Pure.** The same inputs (props/state) should always return the same JSX. | Mutate variables or objects outside the component scope during render. |
| **Use `key` props** unique to the item (like IDs). | Use array index as `key` if the list order can change. |
| **Lift State Up** to the closest common ancestor if multiple components need the same data. | Duplicate state across multiple components, causing sync issues. |
| **Use Vite** for fast HMR (Hot Module Replacement). | Rely on older bundlers like Webpack (slower for dev) unless necessary. |

---

## Resources

| Type | Resource | Notes |
| :---: | :--- | :--- |
| 📄 | [React 19 Official Docs](https://react.dev/) | Interactive. |
| 📄 | [Vite Documentation](https://vitejs.dev/guide/) | Build tool reference. |
| 📄 | [React Router](https://reactrouter.com/en/main) | Standard routing library for React. |
| 💻 | [StackBlitz](https://stackblitz.com/) | Instant online dev environment for prototyping. |
