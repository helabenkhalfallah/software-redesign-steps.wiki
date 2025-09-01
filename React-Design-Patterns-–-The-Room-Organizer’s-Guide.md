# 🎨 React Design Patterns – The Interior Designer’s Guide  

If **architecture** is about organizing the house itself (walls, rooms, layout),  
then **design patterns** are about how we **arrange the furniture, lighting, and flows inside each room**.  

---

## 🌐 Universal Laws of Design Patterns  

1. **All patterns are context-dependent** 🏡  
   The same furniture may fit beautifully in a living room but look awkward in a kitchen.  
   → In code: the right pattern depends on context (scale, team, problem).  

2. **Patterns optimize trade-offs, not perfection** ⚖️  
   A sofa bed saves space (flexibility) but isn’t as comfortable as a real bed.  
   → In React: Decorator adds flexibility but increases indirection.  

3. **Patterns create a shared language** 🗣  
   Just as builders say “open-plan” or “loft,” developers say “Factory” or “Observer.”  
   → This shared vocabulary reduces miscommunication and speeds up collaboration.  

---

## 🏡 Creational Patterns – *How We Build the Furniture*  

### 1. Factory – *The Furniture Workshop* 🛠  

**Definition**: Abstracts creation logic, producing objects without exposing instantiation details.  
**Analogy**: Go to a workshop that produces chairs, tables, or sofas on demand.  

```ts
export function createNotification(type: "email"|"sms"|"push") {
  switch (type) {
    case "email": return new EmailNotification();
    case "sms": return new SMSNotification();
    case "push": return new PushNotification();
  }
}
```

✅ Centralized creation, easy to extend  
❌ Indirection — overkill for small needs  

---

### 2. Builder – *Custom Kitchen Assembly* 🍳  

**Definition**: Builds complex objects step by step with optional parameters.  
**Analogy**: Designing a modular kitchen step by step.  

```ts
const dashboardConfig = new DashboardBuilder()
  .setTheme("dark")
  .addWidget("chart")
  .addWidget("table")
  .build();
```

✅ Flexible, avoids constructor overload  
❌ Verbose, extra builder code  

---

### 3. Singleton – *The Central Thermostat* 🌡  

**Definition**: Ensures only one instance exists.  
**Analogy**: One thermostat controls the whole house.  

```ts
class AuthManager {
  private static instance: AuthManager;
  private constructor() {}
  static getInstance() {
    if (!AuthManager.instance) AuthManager.instance = new AuthManager();
    return AuthManager.instance;
  }
}
```

✅ Global coordination  
❌ Hidden dependencies, harder to test  

---

## 🏡 Structural Patterns – *How We Arrange and Connect the Furniture*  

### 4. Adapter – *Universal Power Plug* 🔌  

Makes incompatible interfaces work together.  
**Analogy**: Using a plug adapter for a foreign lamp.  

```ts
function useLegacyUserAdapter() {
  const legacyUser = legacyUserAPI.getUser();
  return { id: legacyUser.uid, name: legacyUser.fullName };
}
```

---

### 5. Decorator – *Couch with Extra Cushions* 🛋  

Dynamically adds responsibilities without altering the base.  

```tsx
const withLogger = (Component) => (props) => {
  console.log("Props:", props);
  return <Component {...props} />;
};
```

✅ Extensible  
❌ Too many wrappers = messy  

---

### 6. Facade – *Remote Control Panel* 🎛  

Simplified interface to a complex subsystem.  

```ts
function useRoutingFacade() {
  const navigate = useNavigate();
  return {
    goHome: () => navigate("/"),
    goProfile: (id) => navigate(`/user/${id}`)
  };
}
```

---

### 7. Proxy – *The Doorman* 🚪  

Controls access, adds caching or logging.  

```ts
class ApiProxy {
  private cache = new Map();
  async fetchData(url: string) {
    if (this.cache.has(url)) return this.cache.get(url);
    const data = await fetch(url).then(r => r.json());
    this.cache.set(url, data);
    return data;
  }
}
```

---

## 🏡 Behavioral Patterns – *How People Live in the House*  

- **Iterator – Tour Guide 🚶**: Sequential access without exposing structure.  
- **Memento – Photo Album 📸**: Save & restore state.  
- **Observer – Doorbell 🔔**: One action notifies many.  
- **Mediator – House Manager 🧑‍🔧**: Centralized communication.  
- **Strategy – Recipes 🍲**: Switchable algorithms at runtime.  

---

## 📊 Trade-off Matrix (Room Edition)  

| Pattern   | Room Metaphor  | Strengths              | Limitations             | Best Use             |
|-----------|----------------|------------------------|-------------------------|----------------------|
| Factory   | Workshop       | Centralized creation   | Indirection overhead    | Similar objects      |
| Builder   | Kitchen        | Flexible construction  | Verbose                 | Complex configs      |
| Singleton | Thermostat     | Global coordination    | Hidden dependencies     | Shared global state  |
| Adapter   | Power plug     | Compatibility          | Adds wrapper            | External APIs        |
| Decorator | Cushions       | Extensible             | Wrapper complexity      | UI enhancements      |
| Facade    | Remote control | Simplicity             | Hides details           | Complex subsystems   |
| Proxy     | Doorman        | Control, caching       | Indirection             | APIs, security       |
| Iterator  | Tour guide     | Sequential access      | Adds iteration layer    | Collections          |
| Memento   | Photo album    | Undo/redo              | Memory cost             | State history        |
| Observer  | Doorbell       | Reactive updates       | Notification storm      | Event-driven UIs     |
| Mediator  | House manager  | Decouples components   | Central bottleneck      | Complex interactions |
| Strategy  | Recipes        | Runtime flexibility    | More classes            | Swappable logic      |

---

⚖️ **The Interior Designer’s Moral**  
- A **Factory (Workshop)** makes many chairs.  
- A **Proxy (Doorman)** protects your lobby.  
- A **Memento (Photo Album)** lets you rewind your remodel.  

👉 The trick isn’t filling every room with fancy furniture — it’s choosing the right piece for the right room.  
