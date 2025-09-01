# 📘 TypeScript Cheat Sheet – The Blueprint Guide

A compact overview from foundations to advanced patterns, with React-oriented examples and best practices.

---

## 🌱 Foundations
**Goal:** Get comfortable with types, interfaces, and common usage in React.

### Basic Types
```ts
let username: string = "Héla";
let isAdmin: boolean = true;
```

### Union Types
```ts
let status: "loading" | "success" | "error";
```

### Type Aliases & Interfaces
```ts
type ID = string | number;
interface User { id: number; name: string; age?: number }
```

### React Props
```tsx
type ButtonProps = { label: string; onClick: () => void; }
function Button({ label, onClick }: ButtonProps) {
  return <button onClick={onClick}>{label}</button>;
}
```

---

## 🌿 Power Usage
**Goal:** Work with generics, utility types, and React patterns.

### Generics
```ts
function identity<T>(value: T): T { return value; }
```

### Generic Components
```tsx
type ListProps<T> = { items: T[]; render: (item: T) => JSX.Element }
function List<T>({ items, render }: ListProps<T>) {
  return <ul>{items.map(render)}</ul>;
}
```

### Utility Types
`Partial<T>`, `Pick<T>`, `Omit<T>`, `Record<K,V>`

### Discriminated Unions
```ts
type Shape = { kind: "circle"; radius: number } | { kind: "square"; side: number };
```

### React Hooks with Types
```tsx
function useToggle(initial=false): [boolean, () => void] {
  const [value, setValue] = useState(initial);
  return [value, () => setValue(v => !v)];
}
```

---

## 🌳 Advanced
**Goal:** Type-level programming, conditional types, inference, and advanced React.

### Mapped Types
```ts
type ReadonlyUser = Readonly<User>;
```

### Conditional Types & Infer
```ts
type ReturnTypeOf<T> = T extends (...args:any[]) => infer R ? R : never;
```

### Template Literal Types
```ts
type Theme = "light" | "dark";
type ThemeClass = `theme-${Theme}`;
```

### Polymorphic Components
```tsx
function Box<C extends React.ElementType = "div">({ as, ...props }: AsProp<C>) {
  const Component = as || "div";
  return <Component {...props} />;
}
```

### Type-Safe State Machines
```ts
type State = 
  | { status:"idle"} 
  | { status:"loading"} 
  | { status:"success"; data:string } 
  | { status:"error"; error:Error };
```

---

## ✅ Best Practices & Recommendations
- ❌ Never use `any` → ✅ prefer generics or `unknown`.
- Prefer `type` for unions, `interface` for objects.
- Leverage `Partial`, `Pick`, `Omit`, `Record`.
- Use discriminated unions instead of boolean flags.
- Favor immutability (`readonly`, `Readonly<T>`).
- Keep types small & composable (preferably in their own folder).
- Always type React props, state, and hooks.
- Enable `strict` mode in `tsconfig.json` from the start.
- Be sure to use lint (static kit) with TypeScript rules enabled.
- JS with defensive programming is always preferable to TS with `any`.

---

## ⚖️ Moral of the Blueprint
- **Labels** keep rooms clear (types).
- **Utilities** help rearrange furniture quickly.
- **Advanced types** are hidden wiring that makes everything flexible and safe.

👉 Clean, typed code = a house that grows without collapsing.

TypeScript, as a static type checker, together with a linter, forms a strong defensive layer against runtime bugs — ensuring our code stays readable, reliable, and maintainable. These two tools are mandatory foundations: we cannot start development without them.

And remember: JavaScript with defensive programming strategy is always preferable to TypeScript with any. Typing everything poorly is worse than not typing at all (huge technical debts and runtime issues).