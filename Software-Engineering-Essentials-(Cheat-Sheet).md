# Software Engineering Essentials

---

## 1. Software Architecture

* **Definition**: Fundamental organization of a system, including its components, relationships, and guiding principles.
* **Key Dimensions**:
  - **Structure**: Logical arrangement of components and their interactions.
  - **Characteristics ("ilities")**: Non-functional requirements like scalability, performance, and reliability.
  - **Decisions**: High-impact choices, such as technology selection, database, and system architecture.
  - **Principles**: Core design philosophies, e.g., separation of concerns, modularity.
* **Architecture Laws**:
  - **Trade-offs**: Understand and balance competing needs.
  - **Focus on "Why" over "How"**: Drive design with purpose.
  - **Conway's Law**: System design often mirrors organizational structure.
* **Risk Analysis**: Proactively identify and mitigate weaknesses using techniques like risk matrices and fitness functions.

---

## 2. Architecture Styles

* **MVC/MVP (Model-View-Controller/Presenter)**: Separates data, presentation, and logic, enhancing modularity.
* **Feature-Sliced Design**: Organizes code by feature for flexibility and scalability.
* **Unidirectional (Flux/Redux)**: Uses a single data flow, which simplifies state management and predictability.
* **Hexagonal (Ports and Adapters)**: Encapsulates core logic and allows easy swapping of implementations.
* **Onion Architecture**: Layers focus on the core domain, with dependencies flowing inward, enhancing adaptability.
* **HOFA (Hexagonal, Onion, Feature-Sliced, Atomic Design)**: Combines principles for a robust, scalable, and maintainable frontend architecture.

---

## 3. Design Patterns

* **Definition**: Reusable solutions to common design challenges.

### 1. Creational Patterns
These patterns focus on creating objects in a manner suitable to the situation.

* **Factory**: Centralizes object creation to manage complexity and scalability.
  - **Example**: `ImageExporterFactory` - creates different image export configurations (JPEG, PNG, TIFF).

* **Builder**: Builds complex objects step-by-step, allowing customization without multiple constructors.
  - **Example**: `ImageExporterConfigBuilder` - constructs image export configurations with format, resolution, and quality options.

* **Singleton**: Ensures a single instance of a class, providing a global access point.
  - **Example**: `HttpRequestManager` - manages HTTP requests across the application.

### 2. Structural Patterns
These patterns define ways to organize relationships between entities to form larger structures.

* **Adapter**: Adapts incompatible interfaces for compatibility.
  - **Example**: `ImageLoaderAdapter` - adapts different image loading methods for a common interface.

* **Decorator**: Adds responsibilities to objects dynamically, enhancing modularity.
  - **Example**: `ImageProcessManager` - dynamically applies image processing tasks (filters, resize) without altering the base logic.

* **Facade**: Simplifies complex subsystems, providing a single interface.
  - **Example**: `useRoutingFacade` - abstracts routing logic for easier navigation management in React or Next.js.

* **Proxy**: Controls access to an object, adding functionality like caching or lazy loading.
  - **Example**: `FavoriteProxy` - adds caching to avoid redundant operations in favorites management.

### 3. Behavioral Patterns
These patterns focus on communication and interaction between objects.

* **Iterator**: Provides sequential access to elements in a collection without exposing its internal structure.
  - **Example**: `ImageCollectionIterator` - iterates through images, applying transformations or filters.

* **Memento**: Captures and restores an object's state for undo/redo functionality.
  - **Example**: `FavoriteState` - stores the state of favorites, enabling undo/redo operations.

* **Observer**: Defines a one-to-many dependency, updating dependent objects when a state changes.
  - **Example**: `FavoriteObserver` - listens for changes in favorites count and updates the UI accordingly.

* **Mediator**: Manages and coordinates interactions between components to reduce dependencies.
  - **Example**: `FavoriteMediator` - coordinates favorites actions and observer subscription management.

* **Strategy**: Encapsulates algorithms, allowing them to be changed at runtime.
  - **Example**: `PaymentProcessor` - switches between different payment methods based on user input.

---

## 4. Clean Code

* **Self-Documenting Code**: Prioritize clear names, structure, and logic over excessive comments.
* **Key Principles**:
  - **Single Responsibility**: Each function/class should have only one reason to change.
  - **DRY (Don't Repeat Yourself)**: Avoid redundant code to minimize inconsistency.
  - **KISS (Keep It Simple, Stupid)**: Embrace simplicity for better maintainability.
  - **SoC (Separation of Concerns)**: Isolate functionality to improve modularity.
  - **Open/Closed**: Classes should be open to extension but closed to modification.
  - **Small is Better**: Focus on small, clear functions.
* **Functional Programming Basics**:
  - **Pure Functions**: No side effects; predictable and easy to test.
  - **Immutability**: Avoid modifying existing data.
  - **Declarative Style**: Focus on *what* the program should do, not *how*.
* **Unit Testing**: Use tests to catch bugs early, improve code quality, and facilitate refactoring.

---

![image](https://github.com/user-attachments/assets/18857dcf-4cc6-4be7-bf43-75e0d7b2b22d)

Source of the [image](https://www.freecodecamp.org/news/software-design/).

---

This cheat sheet provides a concise overview of essential topics in software engineering. Each section emphasizes core principles, patterns, and techniques for building effective and maintainable software systems.
