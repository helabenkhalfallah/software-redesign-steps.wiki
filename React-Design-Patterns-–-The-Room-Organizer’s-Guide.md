# 🎨 React Design Patterns – The Room Organizer’s Guide  

---

## 🪟 What are Design Patterns?  

*Reusable solutions to common design problems.*  
If **architecture** decides how the **house is structured** (rooms, walls, utilities),  
**design patterns** decide **how each room is organized** (furniture layout, appliances, interactions).  

**Why important?**   
- Avoid reinventing the wheel → reuse proven layouts.  
- Improve collaboration → everyone speaks the same “interior design language.”  
- Support scalability → rooms can evolve without constant remodeling.  

---

## 🏡 Categories of Patterns  

---

### 1. Creational Patterns – *How to Build the Furniture*  

**House Analogy:** Different ways to make furniture: buy ready-made, build modular kits, or commission a single unique piece.  

- **Factory 🪑 (Furniture Store):**  
  Go to IKEA, pick a type (chair, sofa), the store gives you the right one.  
  *React:* `ImageExporterFactory` – creates export configs without knowing exact class.  
  *Trade-off:* ✅ Standardized, simple. ❌ Less customization.

- **Builder 🛠 (Custom Kitchen):**  
  Assemble step-by-step: choose materials, drawers, colors.  
  *React:* `ImageExporterConfigBuilder` – builds complex export configs piece by piece.  
  *Trade-off:* ✅ Flexible, clear. ❌ Takes longer upfront.

- **Singleton 🔑 (One Key to the House):**  
  Only one master key exists. Everyone uses it.  
  *React:* `HttpRequestManager` – one shared instance for requests.  
  *Trade-off:* ✅ Centralized control. ❌ Risk of bottleneck or misuse.

---

### 2. Structural Patterns – *How to Arrange the Furniture*  

**House Analogy:** How furniture and utilities connect, adapt, or hide complexity.  

- **Adapter 🔌 (Plug Converter):**  
  Foreign lamp? Use an adapter to fit your outlet.  
  *React:* `ImageLoaderAdapter` – adapts different loading methods.  
  *Trade-off:* ✅ Compatibility. ❌ Adds indirection.  

- **Decorator 🖼 (Wallpaper & Add-ons):**  
  Add new decorations without rebuilding walls.  
  *React:* `ImageProcessManager` – dynamically applies filters/resizing.  
  *Trade-off:* ✅ Extensible. ❌ Can pile up and get messy.  

- **Facade 🚪 (Front Door):**  
  Instead of learning each lock, just use one main key.  
  *React:* `useRoutingFacade` – one hook for complex routing.  
  *Trade-off:* ✅ Simplicity. ❌ Hides too much, may limit flexibility.  

- **Proxy 🛡 (Doorman):**  
  Visitors can’t enter directly — the doorman decides.  
  *React:* `FavoriteProxy` – caching, lazy loading, access rules.  
  *Trade-off:* ✅ Security & caching. ❌ Adds latency.  

---

### 3. Behavioral Patterns – *How People Interact in the Room*  

**House Analogy:** Rules and habits inside a room: who speaks first, who listens, who keeps history.  

- **Iterator 👣 (Tour Guide):**  
  Walk room to room in order without peeking at floor plans.  
  *React:* `ImageCollectionIterator` – iterate images, apply filters.  
  *Trade-off:* ✅ Simple traversal. ❌ Limited flexibility.

- **Memento 📸 (Polaroid Camera):**  
  Take snapshots of room states (before/after rearranging).  
  *React:* `FavoriteState` – supports undo/redo.  
  *Trade-off:* ✅ History & rollback. ❌ Memory cost.

- **Observer 👀 (Family Chatter):**  
  One person changes the TV channel, everyone reacts.  
  *React:* `FavoriteObserver` – updates UI on state change.  
  *Trade-off:* ✅ Reactive, decoupled. ❌ Risk of “notification storms.”

- **Mediator 🤝 (Housekeeper):**  
  Coordinates between cook, cleaner, and electrician.  
  *React:* `FavoriteMediator` – manages favorite actions & subscriptions.  
  *Trade-off:* ✅ Less coupling. ❌ Mediator can become a bottleneck.  

- **Strategy 🧩 (Choose Dinner Menu):**  
  Pick pizza, salad, or soup at runtime.  
  *React:* `PaymentProcessor` – switch algorithms (PayPal, Stripe, etc.).  
  *Trade-off:* ✅ Flexible. ❌ Too many options may confuse.  

---

## 📊 Room Trade-off Matrix  

| Pattern Type | House Analogy       | Strengths              | Limitations             | React Example              |
|--------------|---------------------|------------------------|-------------------------|----------------------------|
| Factory      | Furniture store     | Standardized, simple   | Less custom             | `ImageExporterFactory`     |
| Builder      | Custom kitchen      | Flexible, clear        | Slower                  | `ImageExporterConfigBuilder` |
| Singleton    | One key             | Centralized            | Bottleneck risk         | `HttpRequestManager`       |
| Adapter      | Plug converter      | Compatibility          | Indirection             | `ImageLoaderAdapter`       |
| Decorator    | Wallpaper           | Extensible             | Can clutter             | `ImageProcessManager`      |
| Facade       | Front door          | Simplicity             | Hidden complexity       | `useRoutingFacade`         |
| Proxy        | Doorman             | Control, caching       | Latency                 | `FavoriteProxy`            |
| Iterator     | Tour guide          | Sequential             | Limited                 | `ImageCollectionIterator`  |
| Memento      | Polaroid            | Undo/redo              | Memory cost             | `FavoriteState`            |
| Observer     | Family chatter      | Reactive               | Notification storm      | `FavoriteObserver`         |
| Mediator     | Housekeeper         | Decouples              | Central bottleneck      | `FavoriteMediator`         |
| Strategy     | Dinner menu         | Flexible               | Option overload         | `PaymentProcessor`         |

---

## ⚖️ The Decorator’s Moral  

*An empty room is useless. A cluttered room is unlivable.  
The right design pattern arranges furniture so people (users & developers) can live comfortably and evolve the house over time.*  
