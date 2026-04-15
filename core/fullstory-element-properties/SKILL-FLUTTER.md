---
name: fullstory-element-properties-flutter
version: v1
description: Flutter implementation guide for Fullstory's Element Properties API. Includes setup, API reference, and code examples for Dart.
parent_skill: fullstory-element-properties
platforms: [flutter]
related_skills:
  - fullstory-element-properties
  - fullstory-privacy-controls
  - fullstory-getting-started
---

# Fullstory Element Properties — Flutter

> **Core Concepts**: See [SKILL.md](./SKILL.md) for property types, inheritance, and best practices.

---

## Setup

For SDK installation and project setup, follow [fullstory-getting-started → SKILL-FLUTTER.md](../../meta/fullstory-getting-started/SKILL-FLUTTER.md).

**Import:**

```dart
import 'package:fullstory_flutter/fullstory_flutter.dart';
import 'dart:convert';
```

---

## Quick Reference

| API | Method |
|-----|--------|
| FSCustomAttributes | `FSCustomAttributes(attributes: {...}, classes: [...], child: ...)` |

---

## API Reference

```dart
FSCustomAttributes(
  classes: ['class1', 'class2'],
  attributes: {'field1': 'value1'},
  child: YourWidget(),
)
```

Use `FSCustomAttributes` to attach element properties declaratively. Wrap the widget and pass property values via `attributes` and class names via `classes`.

---

## ✅ GOOD Examples

### Product Card Widget

```dart
import 'package:fullstory_flutter/fullstory_flutter.dart';
import 'package:flutter/material.dart';
import 'dart:convert';

class ProductCard extends StatelessWidget {
  final Product product;
  
  const ProductCard({Key? key, required this.product}) : super(key: key);
  
  @override
  Widget build(BuildContext context) {
    return FSCustomAttributes(
      classes: _buildClasses(),
      attributes: {
        'data-product-id': product.id,
        'data-product-name': product.name,
        'data-category': product.category,
        'data-price': product.price.toString(),
        'data-on-sale': product.isOnSale.toString(),
        'data-fs-properties-schema': _buildSchema(),
        'data-fs-element': 'Product Card',
        'data-fs-classification': 'unrestricted', // who can view in FS
      },
      child: Container(
        child: Column(
          children: [
            Text(product.name),
            Text('\$${product.price}'),
            ElevatedButton(
              onPressed: () => CartManager.instance.add(product),
              child: const Text('Add to Cart'),
            ),
          ],
        ),
      ),
    );
  }
  
  List<String> _buildClasses() {
    if (product.isOnSale) {
      return ['product-card', 'onSale'];
    } else if (product.isFeatured) {
      return ['product-card', 'featured'];
    } else {
      return ['product-card'];
    }
  }
  
  String _buildSchema() {
    return jsonEncode({
      'data-product-id': {'type': 'str', 'name': 'productId'},
      'data-product-name': {'type': 'str', 'name': 'productName'},
      'data-category': {'type': 'str', 'name': 'category'},
      'data-price': {'type': 'real', 'name': 'price'},
      'data-on-sale': {'type': 'bool', 'name': 'isOnSale'},
    });
  }
}
```

### ListView with Items

```dart
class ProductListView extends StatelessWidget {
  final List<Product> products;
  
  const ProductListView({required this.products, Key? key}) : super(key: key);
  
  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: products.length,
      itemBuilder: (context, index) {
        final product = products[index];
        return FSCustomAttributes(
          classes: ['product-list-item'],
          attributes: {
            'data-product-id': product.id,
            'data-product-name': product.name,
            'data-price': product.price.toString(),
            'data-position': index.toString(),
            'data-fs-element': 'Product List Item',
          },
          child: ListTile(
            title: Text(product.name),
            subtitle: Text('\$${product.price}'),
          ),
        );
      },
    );
  }
}
```

---

## ❌ BAD Examples

```dart
// BAD: Including formatting in values
FSCustomAttributes(
  attributes: {
    'data-price': '\$${product.price}', // includes $
    'data-stock': '${product.stock} items', // includes text
  },
  child: widget,
)

// BAD: Not using FSCustomAttributes (won't capture properties)
Container(
  child: Text(product.name),
  // No Fullstory properties attached!
)
```

---

## Reference

- **API Docs**: https://developer.fullstory.com/mobile/flutter/fullcapture/set-element-properties/
- **Help Center**: https://help.fullstory.com/hc/en-us/articles/24236341468311-Extracted-Element-Properties
