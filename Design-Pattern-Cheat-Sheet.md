Design Patterns Cheat Sheet

# 1. Factory Pattern

## Purpose:
Abstracts object creation, allowing objects to be created without specifying the exact class.

## Usage Example:
Creating different types of payment gateways based on user selection (e.g., PayPal, CreditCard).

## Code:

```ts
interface PaymentStrategy {
    pay(amount: number): void;
}

class PayPalPayment implements PaymentStrategy {
    pay(amount: number) {
        console.log(\`Paid \${amount} using PayPal.\`);
    }
}

class CreditCardPayment implements PaymentStrategy {
    pay(amount: number) {
        console.log(\`Paid \${amount} using Credit Card.\`);
    }
}

class PaymentProcessor {
    private paymentStrategy: PaymentStrategy;

    constructor(paymentStrategy: PaymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    processPayment(amount: number) {
        this.paymentStrategy.pay(amount);
    }
}
```

```ts
// Usage:
const paypal = new PaymentProcessor(new PayPalPayment());
paypal.processPayment(100);

const creditCard = new PaymentProcessor(new CreditCardPayment());
creditCard.processPayment(200);
```

---

# 2. Builder Pattern

## Purpose:
Constructs complex objects step-by-step, allowing different representations of the same type of object.

## Usage Example:
Building a complex image exporter configuration (format, resolution, quality).

## Code:

```ts
class ImageExporterConfig {
    format: string;
    resolution: string;
    watermark: string | null;
    quality: number;

    private constructor(builder: ImageExporterConfigBuilder) {
        this.format = builder.format;
        this.resolution = builder.resolution;
        this.watermark = builder.watermark;
        this.quality = builder.quality;
    }

    static get Builder() {
        return new ImageExporterConfigBuilder();
    }
}

class ImageExporterConfigBuilder {
    format = 'JPEG';
    resolution = '1080p';
    watermark: string | null = null;
    quality = 80;

    setFormat(format: string) {
        this.format = format;
        return this;
    }

    setResolution(resolution: string) {
        this.resolution = resolution;
        return this;
    }

    setWatermark(watermark: string) {
        this.watermark = watermark;
        return this;
    }

    setQuality(quality: number) {
        this.quality = quality;
        return this;
    }

    build() {
        return new ImageExporterConfig(this);
    }
}
```

```ts
// Usage:
const config = ImageExporterConfig.Builder
    .setFormat('PNG')
    .setResolution('4K')
    .setWatermark('© MyCompany')
    .setQuality(90)
    .build();
```

---

# 3. Singleton Pattern

## Purpose:
Ensures a class has only one instance and provides a global access point.

## Usage Example:
Managing a single instance of an HTTP request manager.

## Code:

```ts
class HttpRequestManager {
    private static instance: HttpRequestManager;

    private constructor() {}

    static getInstance() {
        if (!HttpRequestManager.instance) {
            HttpRequestManager.instance = new HttpRequestManager();
        }
        return HttpRequestManager.instance;
    }

    sendRequest(url: string) {
        console.log(\`Sending request to: \${url}\`);
    }
}
```

```ts
// Usage:
const httpManager = HttpRequestManager.getInstance();
httpManager.sendRequest('https://api.example.com');
```

---

# 4. Adapter Pattern

## Purpose:
Converts one interface to another, enabling incompatible interfaces to work together.

## Usage Example:
Adapting a legacy image loader to work with a modern API.

## Code:

```ts
interface ImageLoader {
    load(path: string): Image;
}

class Image {
    constructor(public data: ArrayBuffer, public width: number, public height: number) {}
}

class LegacyImageLoader {
    legacyLoad(path: string): Image {
        console.log(\`Loading image from legacy system: \${path}\`);
        return new Image(new ArrayBuffer(100), 640, 480);
    }
}

class LegacyImageLoaderAdapter implements ImageLoader {
    private legacyLoader = new LegacyImageLoader();

    load(path: string): Image {
        return this.legacyLoader.legacyLoad(path);
    }
}
```

```ts
// Usage:
const loader = new LegacyImageLoaderAdapter();
const image = loader.load('path/to/image.jpg');
```

---

# 5. Decorator Pattern

## Purpose:
Dynamically add responsibilities or behavior to an object.

## Usage Example:
Adding filters, resizing, and compression to image processing.

## Code:

```ts
interface Image {
    process(): void;
}

class BaseImage implements Image {
    constructor(public data: ArrayBuffer, public width: number, public height: number) {}

    process() {
        console.log(\`Processing base image with dimensions: \${this.width}x\${this.height}\`);
    }
}

abstract class ImageDecorator implements Image {
    constructor(protected image: Image) {}

    process() {
        this.image.process();
    }
}

class FilterDecorator extends ImageDecorator {
    process() {
        super.process();
        console.log('Applying filter to image.');
    }
}

class ResizeDecorator extends ImageDecorator {
    process() {
        super.process();
        console.log('Resizing image.');
    }
}

class CompressionDecorator extends ImageDecorator {
    process() {
        super.process();
        console.log('Compressing image.');
    }
}
```

```ts
// Usage:
let image = new BaseImage(new ArrayBuffer(1000), 800, 600);
image = new FilterDecorator(image);
image = new ResizeDecorator(image);
image = new CompressionDecorator(image);
image.process();
```

---

# 6. Proxy Pattern

## Purpose:
Controls access to an object, adding extra functionality like caching, logging, or lazy loading.

## Usage Example:
Creating a proxy to control access to an image loader with caching.

## Code:

```ts
interface ImageLoader {
    load(path: string): Image;
}

class RealImageLoader implements ImageLoader {
    load(path: string): Image {
        console.log(\`Loading image from: \${path}\`);
        return new Image(new ArrayBuffer(1500), 800, 600);
    }
}

class ImageLoaderProxy implements ImageLoader {
    private realImageLoader = new RealImageLoader();
    private cache: Map<string, Image> = new Map();

    load(path: string): Image {
        if (this.cache.has(path)) {
            console.log('Returning cached image');
            return this.cache.get(path)!;
        }
        const image = this.realImageLoader.load(path);
        this.cache.set(path, image);
        return image;
    }
}
```

```ts
// Usage:
const proxy = new ImageLoaderProxy();
const image1 = proxy.load('path/to/image.jpg');
const image2 = proxy.load('path/to/image.jpg');  // Returns cached image
```

---

# 7. Iterator Pattern

## Purpose:
Provides a way to access elements of a collection sequentially without exposing its underlying representation.

## Usage Example:
Iterating over a collection of images for processing.

## Code:

```ts
interface Iterator<T> {
    next(): T | null;
    hasNext(): boolean;
}

class ImageCollection implements Iterator<Image> {
    private images: Image[] = [];
    private index = 0;

    constructor(images: Image[]) {
        this.images = images;
    }

    next(): Image | null {
        return this.hasNext() ? this.images[this.index++] : null;
    }

    hasNext(): boolean {
        return this.index < this.images.length;
    }
}
```

```ts
// Usage:
const images = [
    new Image(new ArrayBuffer(1000), 640, 480),
    new Image(new ArrayBuffer(1200), 800, 600),
];
const iterator = new ImageCollection(images);

while (iterator.hasNext()) {
    const image = iterator.next();
    console.log(`Processing image with dimensions: ${image?.width}x${image?.height}`);
}
```

---

# 8. Memento Pattern

## Purpose:
Captures and restores an object's state, allowing for undo/redo functionality.

## Usage Example:
Saving and restoring the state of favorites in an image gallery.

## Code:

```ts
class FavoriteState {
    constructor(public readonly count: number) {}
}

class FavoriteStateManager {
    private state: FavoriteState[] = [];
    private currentStateIndex: number = -1;

    addFavorite(count: number): void {
        this.saveState(count);
    }

    removeFavorite(count: number): void {
        this.saveState(count);
    }

    private saveState(count: number): void {
        this.state = this.state.slice(0, this.currentStateIndex + 1);
        this.state.push(new FavoriteState(count));
        this.currentStateIndex++;
    }

    undo(): void {
        if (this.currentStateIndex > 0) {
            this.currentStateIndex--;
            console.log(`Restored favorites count to: ${this.state[this.currentStateIndex].count}`);
        }
    }

    redo(): void {
        if (this.currentStateIndex < this.state.length - 1) {
            this.currentStateIndex++;
            console.log(`Restored favorites count to: ${this.state[this.currentStateIndex].count}`);
        }
    }
}
```

---

# 9. Observer Pattern

## Purpose:
Defines a one-to-many relationship where multiple objects are notified whenever a subject changes state.

## Usage Example:
Managing subscribers who want to be notified of changes in a favorites list.

## Code:

```ts
interface FavoriteObserver {
    updateFavoritesCount(count: number): void;
}

class FavoriteStore {
    private count: number = 0;
    private observers: Set<FavoriteObserver> = new Set();

    addFavorite() {
        this.count++;
        this.notifyObservers();
    }

    removeFavorite() {
        if (this.count > 0) {
            this.count--;
            this.notifyObservers();
        }
    }

    subscribe(observer: FavoriteObserver) {
        this.observers.add(observer);
    }

    unsubscribe(observer: FavoriteObserver) {
        this.observers.delete(observer);
    }

    private notifyObservers() {
        for (const observer of this.observers) {
            observer.updateFavoritesCount(this.count);
        }
    }
}
```

```ts
// Usage:
class FavoritesDisplay implements FavoriteObserver {
    updateFavoritesCount(count: number) {
        console.log(`Favorites count updated to: ${count}`);
    }
}

const store = new FavoriteStore();
const display = new FavoritesDisplay();

store.subscribe(display);
store.addFavorite(); // Favorites count updated to: 1
store.removeFavorite(); // Favorites count updated to: 0
```

---

# 10. Mediator Pattern

## Purpose:
Centralizes communication between different components, reducing direct dependencies and improving maintainability.

## Usage Example:
A mediator managing state synchronization between different UI components.

## Code:

```ts
interface FavoriteMediator {
    addFavorite(): void;
    removeFavorite(): void;
    subscribe(observer: FavoriteObserver): void;
    unsubscribe(observer: FavoriteObserver): void;
}

class FavoriteStoreMediator implements FavoriteMediator {
    private favoritesCount: number = 0;
    private subscribers: Set<FavoriteObserver> = new Set();

    addFavorite(): void {
        this.favoritesCount++;
        this.notifySubscribers();
    }

    removeFavorite(): void {
        if (this.favoritesCount > 0) {
            this.favoritesCount--;
            this.notifySubscribers();
        }
    }

    subscribe(observer: FavoriteObserver): void {
        this.subscribers.add(observer);
    }

    unsubscribe(observer: FavoriteObserver): void {
        this.subscribers.delete(observer);
    }

    private notifySubscribers(): void {
        for (const observer of this.subscribers) {
            observer.updateFavoritesCount(this.favoritesCount);
        }
    }
}
```

```ts
// Usage:
const mediator = new FavoriteStoreMediator();
mediator.subscribe(display);
mediator.addFavorite(); // Favorites count updated to: 1
```

---

# 11. Strategy Pattern

## Purpose:
Defines a family of algorithms, encapsulates each one, and makes them interchangeable based on the context.

## Usage Example:
Implementing different image sorting strategies in an application.

## Code:

```ts
interface ImageSortingStrategy {
    sort(images: Image[]): Image[];
}

class SortByResolution implements ImageSortingStrategy {
    sort(images: Image[]): Image[] {
        return images.sort((a, b) => (a.width * a.height) - (b.width * b.height));
    }
}

class SortBySize implements ImageSortingStrategy {
    sort(images: Image[]): Image[] {
        return images.sort((a, b) => a.data.byteLength - b.data.byteLength);
    }
}

class ImageSorter {
    constructor(private sortingStrategy: ImageSortingStrategy) {}

    setStrategy(sortingStrategy: ImageSortingStrategy) {
        this.sortingStrategy = sortingStrategy;
    }

    sortImages(images: Image[]): Image[] {
        return this.sortingStrategy.sort(images);
    }
}
```

```ts
// Usage:
const sorter = new ImageSorter(new SortByResolution());
const sortedImages = sorter.sortImages(images);
sorter.setStrategy(new SortBySize());
const sortedBySize = sorter.sortImages(images);
```