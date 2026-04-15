---
name: fullstory-stable-selectors-web
version: v4
platform: web
sdk: fullstory-browser
description: Web implementation guide for stable selectors using HTML data-* attributes following the Fullstory Data Attributes Guide convention (data-component, data-id, data-section, data-position, data-state). Covers React, Angular, Vue, Svelte, Next.js, Astro, Solid.js, Web Components, and server-side templates. Includes the Framework Approach (shared component auto-decoration) and TypeScript patterns.
parent_skill: fullstory-stable-selectors
related_skills:
  - fullstory-element-properties
  - fullstory-privacy-controls
  - fullstory-test-automation
---

# Fullstory Stable Selectors — Web Implementation

> **Core Concepts**: See [SKILL.md](./SKILL.md) for naming conventions, taxonomy, the Two Approaches, and platform-agnostic principles.
> **Mobile Implementation**: See [SKILL-MOBILE.md](./SKILL-MOBILE.md) for iOS, Android, Flutter, React Native.

---

## Overview

This guide covers implementing stable selectors in **web applications** using HTML `data-*` attributes. These attributes provide stable, semantic identifiers that survive CSS-in-JS hash changes, build tool optimizations, and framework updates.

This guide follows the Fullstory Data Attributes Guide convention with five core attributes: `data-component`, `data-id`, `data-section`, `data-position`, and `data-state`.

---

## Web-Specific Problem

Modern web build tools generate dynamic, unpredictable class names:

```html
<!-- What your code looks like -->
<button className={styles.primaryButton}>Add to Cart</button>

<!-- What renders in the browser -->
<button class="Button_primaryButton__x7Ks2">Add to Cart</button>
                                    ↑
                        This hash changes every build!
```

**Dynamic class names come from:**
- ❌ CSS Modules (hash suffixes)
- ❌ styled-components / Emotion (random class names)
- ❌ Tailwind CSS (class purging changes the set)
- ❌ Build optimizations (minification, renaming)
- ❌ Component libraries (internal naming conventions)
- ❌ Shadow DOM / Web Components (encapsulated styles)

---

## The Solution: data-* Attributes

Add stable `data-*` attributes that survive build changes:

```html
<!-- Before: Brittle selector -->
<button class="Button_primaryButton__x7Ks2">Add to Cart</button>

<!-- After: Stable selector -->
<button
  class="Button_primaryButton__x7Ks2"
  data-component="button"
  data-id="add-to-cart"
>
  Add to Cart
</button>
```

**Benefits:**
- ✅ Survives all build changes
- ✅ Semantic and self-documenting
- ✅ Works in ANY web framework
- ✅ Enables reliable Fullstory CSS selector searches
- ✅ Powers defined elements and click maps
- ✅ No external plugins required

---

## Web Attribute Reference

### Core Attributes

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `data-component` | Component **type** identifier | `card`, `button`, `accordion`, `form` |
| `data-id` | Specific **instance** identifier (unique within parent section/component) | `wireless-headphones`, `add-to-cart`, `Get Demo` |
| `data-section` | Major **page section** | `header`, `footer`, `navigation`, `hero` |
| `data-position` | **Position** in a repeated list | `1`, `2`, `3` |
| `data-state` | Current **state** of the component | `expanded`, `collapsed`, `loading`, `checked` |

### Development Attributes (Strip in Production)

| Attribute | Purpose |
|-----------|---------|
| `data-source-file` | Source file reference for debugging |
| `data-source-line` | Line number for debugging |

---

## Framework Approach: Shared Component Auto-Decoration

The **Framework Approach** builds data attributes into shared, reusable components so every instance is automatically decorated. This is the recommended approach for teams with a design system or component library.

### React Framework Component

```jsx
// components/FullstoryButton.jsx
function FullstoryButton({ i18nKey, onClick, children, ...props }) {
  const label = children || i18n.t(i18nKey);

  return (
    <button
      data-component="button"
      data-id={i18nKey}
      onClick={onClick}
      {...props}
    >
      {label}
    </button>
  );
}

// Usage — zero manual decoration needed
<FullstoryButton i18nKey="checkout.submit" onClick={handleSubmit}>
  Place Order
</FullstoryButton>
// Renders: <button data-component="button" data-id="checkout.submit">Place Order</button>
```

### React Framework Card

```jsx
// components/FullstoryCard.jsx
function FullstoryCard({ id, position, children, ...props }) {
  return (
    <article
      data-component="card"
      data-id={id}
      {...(position && { 'data-position': String(position) })}
      {...props}
    >
      {children}
    </article>
  );
}

// Usage
<FullstoryCard id="wireless-headphones" position={1}>
  <h3>Wireless Headphones</h3>
  <span>$149.99</span>
</FullstoryCard>
```

### Angular Framework Directive

```typescript
// stable-selector.directive.ts
import { Directive, ElementRef, Input, OnInit } from '@angular/core';

@Directive({
  selector: '[fsComponent], [fsId], [fsSection]'
})
export class StableSelectorDirective implements OnInit {
  @Input() fsComponent: string;
  @Input() fsId: string;
  @Input() fsSection: string;
  @Input() fsPosition: string;
  @Input() fsState: string;

  constructor(private el: ElementRef) {}

  ngOnInit() {
    if (this.fsComponent) {
      this.el.nativeElement.setAttribute('data-component', this.fsComponent);
    }
    if (this.fsId) {
      this.el.nativeElement.setAttribute('data-id', this.fsId);
    }
    if (this.fsSection) {
      this.el.nativeElement.setAttribute('data-section', this.fsSection);
    }
    if (this.fsPosition) {
      this.el.nativeElement.setAttribute('data-position', this.fsPosition);
    }
    if (this.fsState) {
      this.el.nativeElement.setAttribute('data-state', this.fsState);
    }
  }
}

// Usage in template
<div fsSection="checkout">
  <button fsComponent="button" fsId="place-order">Place Order</button>
</div>
```

### Vue Framework Directive

```javascript
// main.js
app.directive('fs', {
  mounted(el, binding) {
    const { component, id, section, position, state } = binding.value;
    if (component) el.setAttribute('data-component', component);
    if (id) el.setAttribute('data-id', id);
    if (section) el.setAttribute('data-section', section);
    if (position) el.setAttribute('data-position', String(position));
    if (state) el.setAttribute('data-state', state);
  },
  updated(el, binding) {
    const { state } = binding.value;
    if (state !== undefined) el.setAttribute('data-state', state);
  }
});

// Usage in template
<div v-fs="{ section: 'checkout' }">
  <button v-fs="{ component: 'button', id: 'place-order' }">Place Order</button>
</div>
```

---

## Individual Element Decoration: Framework Examples

### React

```jsx
// ProductCard.jsx
function ProductCard({ product, position, onAddToCart }) {
  return (
    <article
      data-component="card"
      data-id={product.slug}
      data-position={String(position)}
      className={styles.card}
    >
      <img
        src={product.image}
        alt={product.name}
        data-id="product-image"
      />

      <h3 data-id="product-name">{product.name}</h3>

      <span data-id="price">${product.price}</span>

      <button
        data-component="button"
        data-id="add-to-cart"
        onClick={() => onAddToCart(product)}
      >
        Add to Cart
      </button>
    </article>
  );
}
```

#### React Helper Hook (Optional)

```jsx
// useStableSelector.js
export function useStableSelector(componentType) {
  return {
    root: (id, extras = {}) => ({
      'data-component': componentType,
      'data-id': id,
      ...extras,
    }),
    id: (name) => ({
      'data-id': name,
    }),
    section: (name) => ({
      'data-section': name,
    }),
  };
}

// Usage
function ProductCard({ product, position }) {
  const sel = useStableSelector('card');

  return (
    <article {...sel.root(product.slug, { 'data-position': String(position) })}>
      <button {...sel.id('add-to-cart')} data-component="button">
        Add to Cart
      </button>
    </article>
  );
}
```

---

### Angular

```html
<!-- product-card.component.html -->
<article
  data-component="card"
  [attr.data-id]="product.slug"
  [attr.data-position]="position"
  class="product-card"
>
  <img
    [src]="product.image"
    [alt]="product.name"
    data-id="product-image"
  />

  <h3 data-id="product-name">{{ product.name }}</h3>

  <span data-id="price">{{ product.price | currency }}</span>

  <button
    data-component="button"
    data-id="add-to-cart"
    (click)="addToCart()"
  >
    Add to Cart
  </button>
</article>
```

---

### Vue

```vue
<!-- ProductCard.vue -->
<template>
  <article
    data-component="card"
    :data-id="product.slug"
    :data-position="String(position)"
    class="product-card"
  >
    <img
      :src="product.image"
      :alt="product.name"
      data-id="product-image"
    />

    <h3 data-id="product-name">{{ product.name }}</h3>

    <span data-id="price">{{ formatPrice(product.price) }}</span>

    <button
      data-component="button"
      data-id="add-to-cart"
      @click="$emit('add-to-cart', product)"
    >
      Add to Cart
    </button>
  </article>
</template>

<script setup>
defineProps(['product', 'position']);
defineEmits(['add-to-cart']);
</script>
```

---

### Svelte

```svelte
<!-- ProductCard.svelte -->
<article
  data-component="card"
  data-id={product.slug}
  data-position={String(position)}
  class="product-card"
>
  <img
    src={product.image}
    alt={product.name}
    data-id="product-image"
  />

  <h3 data-id="product-name">{product.name}</h3>

  <span data-id="price">${product.price}</span>

  <button
    data-component="button"
    data-id="add-to-cart"
    on:click={() => dispatch('addToCart', product)}
  >
    Add to Cart
  </button>
</article>

<script>
  import { createEventDispatcher } from 'svelte';
  export let product;
  export let position;
  const dispatch = createEventDispatcher();
</script>
```

---

### Next.js (App Router / React Server Components)

Server components work identically—data attributes render to HTML:

```tsx
// app/products/[id]/page.tsx (Server Component)
export default async function ProductPage({ params }: { params: { id: string } }) {
  const product = await getProduct(params.id);

  return (
    <main data-section="product-detail">
      <ProductDetails product={product} />
      <AddToCartButton productId={product.id} />
    </main>
  );
}

// Client component with interactivity
'use client';
function AddToCartButton({ productId }: { productId: string }) {
  const [loading, setLoading] = useState(false);

  return (
    <button
      data-component="button"
      data-id="add-to-cart"
      data-state={loading ? 'loading' : 'idle'}
      onClick={handleClick}
    >
      {loading ? 'Adding...' : 'Add to Cart'}
    </button>
  );
}
```

---

### Astro (Islands Architecture)

```astro
---
// ProductCard.astro
const { product, position } = Astro.props;
---

<article
  data-component="card"
  data-id={product.slug}
  data-position={String(position)}
>
  <img src={product.image} data-id="product-image" />
  <h3 data-id="product-name">{product.name}</h3>

  <!-- Interactive island -->
  <AddToCartButton client:visible productId={product.id} />
</article>
```

---

### Solid.js

```tsx
// ProductCard.tsx
function ProductCard(props: { product: Product; position: number }) {
  return (
    <article
      data-component="card"
      data-id={props.product.slug}
      data-position={String(props.position)}
    >
      <img src={props.product.image} data-id="product-image" />
      <h3 data-id="product-name">{props.product.name}</h3>
      <button
        data-component="button"
        data-id="add-to-cart"
        onClick={() => addToCart(props.product)}
      >
        Add to Cart
      </button>
    </article>
  );
}
```

---

### TypeScript Type-Safe Selectors

Create compile-time safety for your selector values:

```typescript
// selectors.ts

// Define your component types
type ComponentType =
  | 'card'
  | 'button'
  | 'form'
  | 'accordion'
  | 'carousel'
  | 'link'
  | 'row'
  | 'modal';

// Define section names
type SectionName =
  | 'header'
  | 'footer'
  | 'navigation'
  | 'hero'
  | 'checkout'
  | 'product-grid';

// Type-safe selector builder
interface StableSelectors {
  'data-component'?: ComponentType;
  'data-id'?: string;
  'data-section'?: SectionName;
  'data-position'?: string;
  'data-state'?: string;
}

// Factory function
export function fsComponent(type: ComponentType, id: string, extras?: Partial<StableSelectors>): StableSelectors {
  return {
    'data-component': type,
    'data-id': id,
    ...extras,
  };
}

export function fsSection(name: SectionName): Pick<StableSelectors, 'data-section'> {
  return { 'data-section': name };
}

// Usage
function ProductCard({ product, position }: Props) {
  return (
    <article {...fsComponent('card', product.slug, { 'data-position': String(position) })}>
      <button {...fsComponent('button', 'add-to-cart')}>
        Add to Cart
      </button>
    </article>
  );
}
```

---

### Vanilla JavaScript / Web Components

```javascript
// product-card.js
class ProductCard extends HTMLElement {
  connectedCallback() {
    const product = JSON.parse(this.getAttribute('product'));
    const position = this.getAttribute('position');

    this.innerHTML = `
      <article
        data-component="card"
        data-id="${product.slug}"
        data-position="${position}"
      >
        <img
          src="${product.image}"
          alt="${product.name}"
          data-id="product-image"
        />
        <h3 data-id="product-name">${product.name}</h3>
        <span data-id="price">$${product.price}</span>
        <button
          data-component="button"
          data-id="add-to-cart"
        >
          Add to Cart
        </button>
      </article>
    `;

    this.querySelector('[data-id="add-to-cart"]')
      .addEventListener('click', () => this.handleAddToCart(product));
  }
}

customElements.define('product-card', ProductCard);
```

---

### Server-Side Templates (PHP, Django, Rails)

```html
<!-- PHP/Blade -->
<article data-component="card" data-id="{{ $product->slug }}" data-position="{{ $position }}">
  <img src="{{ $product->image }}" data-id="product-image" />
  <h3 data-id="product-name">{{ $product->name }}</h3>
  <button data-component="button" data-id="add-to-cart">Add to Cart</button>
</article>

<!-- Django -->
<article data-component="card" data-id="{{ product.slug }}" data-position="{{ forloop.counter }}">
  <img src="{{ product.image }}" data-id="product-image" />
  <h3 data-id="product-name">{{ product.name }}</h3>
  <button data-component="button" data-id="add-to-cart">Add to Cart</button>
</article>

<!-- Rails ERB -->
<article data-component="card" data-id="<%= product.slug %>" data-position="<%= position %>">
  <img src="<%= product.image %>" data-id="product-image" />
  <h3 data-id="product-name"><%= product.name %></h3>
  <button data-component="button" data-id="add-to-cart">Add to Cart</button>
</article>
```

---

## Using Stable Selectors in Fullstory

### Searching by CSS Selector

```
# Find all card components
css selector: [data-component="card"]

# Find a specific card by instance id
css selector: [data-id="wireless-headphones"]

# Find add-to-cart buttons within cards
css selector: [data-component="card"] [data-id="add-to-cart"]

# Find all elements in a specific section
css selector: [data-section="additional-resources"]

# Find cards in a specific section
css selector: [data-section="additional-resources"] [data-component="card"]

# Find cards in position 1
css selector: [data-position="1"]

# Find expanded accordions
css selector: [data-component="accordion"][data-state="expanded"]
```

### Creating Defined Elements

When creating defined elements in Fullstory, use stable selectors:

| Element Name | Selector |
|--------------|----------|
| Add to Cart Button | `[data-id="add-to-cart"]` |
| Product Card | `[data-component="card"][data-id="wireless-headphones"]` |
| Search Input | `[data-id="search-input"]` |
| Checkout Submit | `[data-section="checkout"] [data-id="place-order"]` |
| First Card Position | `[data-component="card"][data-position="1"]` |

### Combining with Element Properties

Stable selectors and Element Properties work together:

```html
<div
  data-component="card"
  data-id="wireless-headphones"
  data-position="1"
  data-fs-element="Product Card"
  data-fs-properties-schema='{"product_id":"string","price":"real"}'
  data-product-id="SKU-123"
  data-price="99.99"
>
  <!-- content -->
</div>
```

| Attribute | Purpose |
|-----------|---------|
| `data-component` | Stable selector for searching by component type |
| `data-id` | Stable selector for specific instance |
| `data-position` | Stable selector for position in list |
| `data-fs-element` | Fullstory defined element name |
| `data-fs-properties-schema` | Fullstory element properties schema |

### Aligning with Testing Tools

Many teams use `data-testid` for Cypress/Playwright. You can unify:

```html
<!-- Option 1: Use both (redundant but safe) -->
<button
  data-id="add-to-cart"
  data-testid="add-to-cart-button"
>Add</button>

<!-- Option 2: Configure test tools to use data-id -->
```

```javascript
// cypress.config.js
Cypress.SelectorPlayground.defaults({
  selectorPriority: ['data-id', 'data-component', 'data-section', 'data-testid', 'id']
});

// playwright.config.js
use: {
  testIdAttribute: 'data-id'
}
```

---

## ✅ GOOD Implementation Examples

### Example 1: E-commerce Product Grid

```html
<section data-section="featured-products">
  <h2 data-id="section-title">Featured Products</h2>

  <div data-id="product-list">
    <article
      data-component="card"
      data-id="wireless-headphones"
      data-position="1"
    >
      <img src="..." data-id="product-image" />
      <h3 data-id="product-name">Wireless Headphones</h3>
      <div data-id="pricing">
        <span data-id="current-price">$149.99</span>
        <span data-id="original-price">$199.99</span>
      </div>
      <div data-id="actions">
        <button data-component="button" data-id="add-to-cart">Add to Cart</button>
        <button data-component="button" data-id="wishlist">Save</button>
      </div>
    </article>

    <article
      data-component="card"
      data-id="noise-canceling-earbuds"
      data-position="2"
    >
      <!-- same structure, different instance -->
    </article>
  </div>

  <nav data-component="navigation" data-id="pagination">
    <button data-component="button" data-id="prev-page">Previous</button>
    <button data-component="button" data-id="next-page">Next</button>
  </nav>
</section>
```

### Example 2: Multi-Step Form

```html
<form data-section="checkout">
  <nav data-component="navigation" data-id="step-indicator">
    <span data-id="step-shipping" data-state="active">Shipping</span>
    <span data-id="step-payment" data-state="pending">Payment</span>
    <span data-id="step-review" data-state="pending">Review</span>
  </nav>

  <fieldset data-component="form" data-id="shipping">
    <div data-id="name-field">
      <label>Full Name</label>
      <input type="text" data-id="name-input" />
    </div>
    <div data-id="address-field">
      <label>Address</label>
      <input type="text" data-id="address-input" />
    </div>
  </fieldset>

  <!-- Payment step (with privacy) -->
  <fieldset data-component="form" data-id="payment" class="fs-exclude">
    <div data-id="card-field">
      <label>Card Number</label>
      <input type="text" data-id="card-input" />
    </div>
  </fieldset>

  <div data-id="form-actions">
    <button data-component="button" data-id="back" type="button">Back</button>
    <button data-component="button" data-id="continue" type="submit">Continue</button>
  </div>
</form>
```

### Example 3: Navigation with Sections

```html
<div data-section="site-header">
  <div data-component="notification-bar" data-id="promo-banner" />

  <div data-section="navigation">
    <a href="/" data-id="logo">
      <img src="logo.svg" alt="Company" />
    </a>

    <nav data-component="navigation" data-id="main-nav">
      <ul data-id="nav-list">
        <li>
          <a href="/products" data-component="link" data-id="Product" data-position="1">Products</a>
          <ul data-component="menu" data-id="products-dropdown" data-state="collapsed">
            <li><a href="/products/shoes" data-component="link" data-id="shoes">Shoes</a></li>
            <li><a href="/products/bags" data-component="link" data-id="bags">Bags</a></li>
          </ul>
        </li>
      </ul>
    </nav>

    <div data-id="header-actions">
      <button data-component="button" data-id="search-toggle">Search</button>
      <a href="/cart" data-component="link" data-id="cart-link">
        Cart (<span data-id="cart-count" data-state="3">3</span>)
      </a>
      <button data-component="button" data-id="Get Demo">Get Demo</button>
    </div>
  </div>
</div>
```

### Example 4: Nested Sections (from Data Attributes Guide)

```html
<div data-section="behavioral-data">
  <div data-component="stackable-elements" data-id="use case">
     <div data-component="row" data-position="1" data-id="user specific discounts">
     </div>
  </div>
  <div data-component="stackable-elements" data-id="business impact">
     <div data-component="row" data-position="1" data-id="increase conversion rates">
     </div>
  </div>
</div>
```

---

## ❌ BAD Implementation Examples

### Example 1: Generic Names

```html
<!-- ❌ BAD: Names are too generic -->
<div data-component="component">
  <img data-id="image" />
  <span data-id="text" />
  <button data-id="button">Click</button>
</div>
```

**Why it's bad:** Every component has "image", "text", "button" — searches return everything.

**✅ CORRECTED:**
```html
<div data-component="card" data-id="wireless-headphones">
  <img data-id="product-image" />
  <span data-id="product-name" />
  <button data-component="button" data-id="add-to-cart">Click</button>
</div>
```

### Example 2: Position-Based Names

```html
<!-- ❌ BAD: Position-based naming -->
<div data-section="product-list">
  <div data-id="item-0">First product</div>
  <div data-id="item-1">Second product</div>
  <div data-id="item-2">Third product</div>
</div>
```

**Why it's bad:** If sort order changes, "item-0" is now a different product.

**✅ CORRECTED:**
```html
<div data-section="product-list">
  <div data-component="card" data-id="SKU-A" data-position="1">First product</div>
  <div data-component="card" data-id="SKU-B" data-position="2">Second product</div>
  <div data-component="card" data-id="SKU-C" data-position="3">Third product</div>
</div>
```

### Example 3: Appearance-Based Names

```html
<!-- ❌ BAD: Named by appearance -->
<button data-id="blue-button">Primary Action</button>
<button data-id="gray-button">Secondary Action</button>
<div data-id="left-sidebar">Navigation</div>
```

**Why it's bad:** If design changes (blue → green, sidebar moves right), names become wrong.

**✅ CORRECTED:**
```html
<button data-component="button" data-id="primary-action">Primary Action</button>
<button data-component="button" data-id="secondary-action">Secondary Action</button>
<nav data-section="navigation">Navigation</nav>
```

### Example 4: Missing Component Type

```html
<!-- ❌ BAD: data-id without data-component context -->
<div data-id="wireless-headphones">
  <button data-id="add-to-cart">Add</button>
</div>
```

**Why it's bad:** No component type means you can't search for "all cards" or "all buttons."

**✅ CORRECTED:**
```html
<div data-component="card" data-id="wireless-headphones">
  <button data-component="button" data-id="add-to-cart">Add</button>
</div>
```

---

## Advanced Patterns

### Virtualized Lists / Infinite Scroll

For virtualized content where DOM elements are recycled:

```tsx
// React with react-window
function VirtualizedProductList({ products }) {
  return (
    <div data-section="product-list">
      <FixedSizeList height={600} itemCount={products.length} itemSize={120}>
        {({ index, style }) => (
          <div
            style={style}
            data-component="card"
            data-id={products[index].slug}      // Stable business ID, not position!
            data-position={String(index + 1)}    // Position for analytics
          >
            <ProductCard product={products[index]} />
          </div>
        )}
      </FixedSizeList>
    </div>
  );
}
```

**Key Principle**: Use `data-id` with a stable business identifier and `data-position` separately for analytics.

---

### Shadow DOM / Web Components

Shadow DOM encapsulates styles but data attributes still work:

```javascript
class ProductCard extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }

  connectedCallback() {
    // Set attributes on the host element (light DOM)
    this.setAttribute('data-component', 'card');
    this.setAttribute('data-id', this.getAttribute('product-slug'));

    // Shadow DOM content also gets attributes
    this.shadowRoot.innerHTML = `
      <style>/* encapsulated styles */</style>
      <article>
        <slot name="image"></slot>
        <button data-component="button" data-id="add-to-cart">
          <slot name="button-text">Add to Cart</slot>
        </button>
      </article>
    `;
  }
}
```

**Fullstory Note**: Contact Fullstory support about Shadow DOM capture configuration for your account.

---

### Micro-Frontends

When multiple teams own different parts of the UI, namespace your selectors:

```html
<!-- Team Checkout owns this -->
<div
  data-section="checkout"
  data-team="checkout"
>
  <div data-component="form" data-id="payment">
    <button data-component="button" data-id="submit-payment">Pay</button>
  </div>
</div>

<!-- Team Catalog owns this -->
<div
  data-section="catalog"
  data-team="catalog"
>
  <div data-component="card" data-id="wireless-headphones">
    <button data-component="button" data-id="add-to-cart">Add</button>
  </div>
</div>
```

**Namespace Convention**: Use `data-section` or a custom `data-team` attribute to prevent collisions across teams.

---

### A/B Tests and Feature Flags

Track variants for analysis using `data-state` or a custom `data-variant`:

```html
<!-- Variant A: Original -->
<button
  data-component="button"
  data-id="hero-cta"
  data-state="control"
>
  Get Started
</button>

<!-- Variant B: Test -->
<button
  data-component="button"
  data-id="hero-cta"
  data-state="treatment-green"
>
  Start Free Trial
</button>
```

**In Fullstory**: Search by `[data-id="hero-cta"][data-state="treatment-green"]` to analyze specific variants.

---

### Dynamic/Lazy-Loaded Content

Ensure selectors are present when content loads:

```tsx
// React with Suspense
function ProductDetails({ productId }) {
  return (
    <Suspense
      fallback={
        <div
          data-component="card"
          data-id="product-details"
          data-state="loading"
        >
          Loading...
        </div>
      }
    >
      <ProductDetailsContent productId={productId} />
    </Suspense>
  );
}

function ProductDetailsContent({ productId }) {
  const product = use(fetchProduct(productId));

  return (
    <div
      data-component="card"
      data-id="product-details"
      data-state="loaded"
    >
      {/* content */}
    </div>
  );
}
```

**Note**: The `data-state` attribute helps distinguish loading vs loaded states in Fullstory searches.

---

### Iframes (Cross-Origin Limitations)

For same-origin iframes, selectors work normally. For cross-origin:

```html
<!-- Parent page -->
<iframe
  src="https://checkout.example.com/embed"
  data-component="iframe"
  data-id="checkout-embed"
  title="Checkout"
></iframe>
```

**Limitation**: Fullstory cannot directly capture cross-origin iframe content. The iframe must have its own Fullstory snippet installed.

---

## Troubleshooting

### Selectors Not Working in Fullstory

**Check in browser DevTools:**
1. Inspect the element
2. Verify `data-component`, `data-id`, `data-section` attributes exist
3. Check for typos in attribute names

**Common issues:**
- Framework stripping data attributes in production
- SSR/hydration mismatch
- Conditional rendering removing the element

### Too Many Search Results

**Problem:** Searching `[data-component="button"]` returns hundreds of results

**Solution:** Be more specific:
```
[data-section="checkout"] [data-id="place-order"]
```

### Attributes Stripped in Production

Check your build tool configuration:

```javascript
// webpack.config.js - DON'T strip data-* attributes
optimization: {
  minimizer: [
    new HtmlWebpackPlugin({
      minify: {
        // Keep data-* attributes
        removeDataAttributes: false
      }
    })
  ]
}
```

---

## KEY TAKEAWAYS FOR AGENT

When helping web developers implement stable selectors:

### Web-Specific Guidance

1. **Use `data-*` attributes** — HTML standard, works everywhere
2. **Five core attributes**: `data-component` (type), `data-id` (instance), `data-section` (area), `data-position` (slot), `data-state` (state)
3. **Ask about approach**: Framework (shared components) vs Individual Element decoration
4. **Combine with Element Properties** — `data-fs-element` for Fullstory analytics
5. **Always pair with ARIA** — every `data-fs-element` on an interactive `<div>` needs a corresponding `role` and `aria-label`. See the ARIA Pairing Guide in [SKILL.md](./SKILL.md) for the full mapping. Without ARIA, the element is invisible to CUAs and screen readers regardless of its `data-*` decoration

### Framework-Specific Notes

| Framework | Notes |
|-----------|-------|
| React/Next.js | Works in Server Components; use hooks for DRY code; Framework approach via wrapper components |
| Angular | Use directives for consistency; Framework approach via shared directives |
| Vue | Use directives or simple attributes; Framework approach via shared components |
| Svelte | Direct attributes; simple approach |
| Astro | Works in both static and hydrated islands |

### Implementation Checklist (Web)

```markdown
□ Choose approach (Framework vs Individual vs Hybrid)
□ Add data-section to major page areas (header, footer, nav)
□ Add data-component + data-id to component instances
□ Add data-position to repeated/listed elements
□ Add data-state for stateful elements (accordions, toggles)
□ Verify attributes in production build
□ Configure E2E tools to use data-id selectors
□ Create Fullstory defined elements with CSS selectors
```

---

## REFERENCE LINKS

### Fullstory Documentation
- **Data Attributes Guide**: See `fullstory-stable-selectors/SKILL.md` for the full attribute reference
- **CSS Selectors in Search**: https://help.fullstory.com/hc/en-us/articles/360020623294
- **Defined Elements**: https://help.fullstory.com/hc/en-us/articles/360020828113
- **Element Properties**: ../core/fullstory-element-properties/SKILL.md

### Testing Tool Integration
- **Cypress Best Practices**: https://docs.cypress.io/guides/references/best-practices#Selecting-Elements
- **Playwright Locators**: https://playwright.dev/docs/locators
- **Testing Library Queries**: https://testing-library.com/docs/queries/about

### Web Standards
- **MDN: Using Data Attributes**: https://developer.mozilla.org/en-US/docs/Learn/HTML/Howto/Use_data_attributes
- **WAI-ARIA Authoring Practices**: https://www.w3.org/WAI/ARIA/apg/

### Historical Context
These skills consolidate and extend patterns from:
- `fullstorydev/eslint-plugin-annotate-react` (React-specific)
- `fullstorydev/fullstory-babel-plugin-annotate-react` (Build-time injection)

The manual approach in this skill is more flexible and works across all frameworks.

---

*This skill provides web-specific implementation guidance for stable selectors. See SKILL.md for core concepts and SKILL-MOBILE.md for mobile implementation.*
