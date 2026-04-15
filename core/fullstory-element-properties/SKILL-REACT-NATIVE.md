---
name: fullstory-element-properties-react-native
version: v1
description: React Native implementation guide for Fullstory's Element Properties API. Includes setup, API reference, and code examples.
parent_skill: fullstory-element-properties
platforms: [react-native]
related_skills:
  - fullstory-element-properties
  - fullstory-privacy-controls
  - fullstory-getting-started
---

# Fullstory Element Properties — React Native

> **Core Concepts**: See [SKILL.md](./SKILL.md) for property types, inheritance, and best practices.

---

## Setup Guide

For SDK installation, see [fullstory-getting-started/SKILL-REACT-NATIVE.md](../../meta/fullstory-getting-started/SKILL-REACT-NATIVE.md).

**Import:**

```javascript
import FullStory from '@fullstory/react-native';
```

---

## Quick Reference

| API | Method |
|-----|--------|
| fsAttribute prop | `<View fsAttribute={{...}} />` |
| fsClass prop | `<View fsClass="class-name" />` |
| setAttribute (imperative) | `FullStory.setAttribute(ref, name, value)` |

---

## API Reference

**Declarative (recommended)** — use `fsAttribute` prop directly on components:

```jsx
<Button fsAttribute={{
  'data-product-id': product.id,
  'data-product-name': product.name,
  'data-price': String(product.price),
  'data-fs-element': 'Add to Cart Button',
}}>Add to Cart</Button>
```

**Classes via prop:**

```jsx
<View fsClass="fs-mask" />
<View fsClass="product-card" />
```

**Imperative** — use `setAttribute` when you need programmatic control:

```javascript
FullStory.setAttribute(ref.current, attributeName, attributeValue);
```

---

## ✅ GOOD Examples

### Add to Cart Button (Declarative)

```jsx
const schema = {
  'id': 'str',
  'data-product-name': { type: 'str', name: 'productName' },
  'data-price': 'real',
  'data-quantity': 'int',
};

<Button 
  fsClass="clearance"
  fsAttribute={{
    'id': 'add-to-cart',
    'data-product-name': 'Baseball Cap',
    'data-price': 23.99,
    'data-quantity': 1,
    'data-fs-properties-schema': JSON.stringify(schema),
    'data-fs-element': 'Add to Cart Button',
    'data-fs-classification': 'unrestricted', // who can view in FS
  }}
>Add to Cart</Button>
```

### Product Card (Declarative)

```jsx
function ProductCard({ product }) {
  const schema = {
    'data-product-id': 'str',
    'data-product-name': { type: 'str', name: 'productName' },
    'data-price': 'real',
    'data-on-sale': 'bool',
  };

  return (
    <View 
      fsClass="product-card"
      fsAttribute={{
        'data-product-id': product.id,
        'data-product-name': product.name,
        'data-price': product.price,
        'data-on-sale': product.isOnSale,
        'data-fs-properties-schema': JSON.stringify(schema),
        'data-fs-element': 'Product Card',
        'data-fs-classification': 'unrestricted', // who can view in FS
      }}
    >
      <Text>{product.name}</Text>
      <Text>${product.price}</Text>
    </View>
  );
}
```

### When to use Imperative (useEffect)

Use the imperative `setAttribute` approach when:
- Attributes depend on async data loaded after mount
- You need to update attributes based on user interactions without re-rendering
- Working with refs from third-party components that don't support `fsAttribute`

```jsx
function AsyncProductCard({ productId }) {
  const cardRef = useRef(null);
  const [product, setProduct] = useState(null);
  
  useEffect(() => {
    fetchProduct(productId).then(data => {
      setProduct(data);
      if (cardRef.current) {
        FullStory.setAttribute(cardRef.current, 'data-product-id', data.id);
        FullStory.setAttribute(cardRef.current, 'data-product-name', data.name);
        FullStory.setAttribute(cardRef.current, 'data-fs-element', 'Product Card');
        FullStory.setAttribute(cardRef.current, 'data-fs-classification', 'unrestricted'); // who can view in FS
      }
    });
  }, [productId]);
  
  return (
    <View ref={cardRef}>
      {product && <Text>{product.name}</Text>}
    </View>
  );
}
```

---

## ❌ BAD Examples

```jsx
// BAD: Including formatting/symbols in values
<Button fsAttribute={{
  'data-price': `$${price}`,  // BAD: includes $ symbol
  'data-stock': `${stock} items`,  // BAD: includes "items" text
  'data-available': inStock ? 'Yes' : 'No',  // BAD: use true/false
}}>Buy</Button>

// BAD: Passing real and int as string!
<View fsAttribute={{
  'data-price': "23.99",
  'data-quantity': "1",
  // No schema = all values treated as strings in Fullstory
}} />

// BAD: Schema type mismatch
const schema = {
  'data-price': 'int',  // BAD: 23.99 is a real, not int
};
<View fsAttribute={{
  'data-price': 23.99,
  'data-fs-properties-schema': JSON.stringify(schema),
}} />
```

---

## Reference

- **API Docs**: https://developer.fullstory.com/mobile/react-native/fullcapture/set-element-properties/
- **Help Center**: https://help.fullstory.com/hc/en-us/articles/24236341468311-Extracted-Element-Properties
