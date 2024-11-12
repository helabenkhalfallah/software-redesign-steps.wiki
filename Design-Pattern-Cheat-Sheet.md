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
