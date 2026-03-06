---
name: fullstory-stable-selectors-mobile
version: v4
platforms: [ios, android, flutter, react-native]
sdks: [fullstory-swift, fullstory-android, fullstory-flutter, fullstory-react-native]
description: Mobile implementation guide for stable selectors across iOS (accessibilityIdentifier), Android (testTag, contentDescription), Flutter (Key, Semantics), and React Native (testID). Uses the Fullstory Data Attributes Guide convention with component.id dot notation. Includes FS.setAttribute for setting data attributes programmatically and mobile best practices for Pages API integration.
parent_skill: fullstory-stable-selectors
related_skills:
  - fullstory-element-properties
  - fullstory-privacy-controls
  - fullstory-test-automation
  - mobile-instrumentation-orchestrator
---

# Fullstory Stable Selectors — Mobile Implementation

> **Core Concepts**: See [SKILL.md](./SKILL.md) for naming conventions, taxonomy, the Two Approaches, and platform-agnostic principles.
> **Web Implementation**: See [SKILL-WEB.md](./SKILL-WEB.md) for JavaScript/TypeScript with data-* attributes.

---

## Overview

This guide covers implementing stable selectors in **mobile applications** across all major platforms. Each platform has its own mechanism for adding stable identifiers, but the naming conventions from the Fullstory Data Attributes Guide apply universally.

On mobile, the five web attributes (`data-component`, `data-id`, `data-section`, `data-position`, `data-state`) are encoded using **dot notation** in a single string for platform-native identifiers, and can also be set individually using `FS.setAttribute` calls.

---

## Quick Reference

| Platform | Primary Mechanism | Secondary | Example |
|----------|------------------|-----------|---------|
| **iOS (Swift)** | `accessibilityIdentifier` | — | `button.accessibilityIdentifier = "button.add-to-cart"` |
| **iOS (SwiftUI)** | `.accessibilityIdentifier()` | — | `.accessibilityIdentifier("button.add-to-cart")` |
| **Android (Kotlin)** | `contentDescription` | `android:tag` | `android:contentDescription="button.add-to-cart"` |
| **Android (Compose)** | `Modifier.testTag()` | `semantics {}` | `Modifier.testTag("button.add-to-cart")` |
| **React Native** | `testID` | `accessibilityLabel` | `testID="button.add-to-cart"` |
| **Flutter** | `Key` | `Semantics` | `Key('button.add-to-cart')` |

### Dot Notation Convention

On mobile, the web's separate `data-component` and `data-id` are combined into a single string:

```
Web:    data-component="card" data-id="wireless-headphones"
Mobile: "card.wireless-headphones"
        ────   ───────────────────
        type   instance identifier
```

For additional attributes like position, append to the identifier or use `FS.setAttribute`:

```
Mobile identifier: "card.wireless-headphones"
FS.setAttribute:   ("data-position", "1")
FS.setAttribute:   ("data-state", "expanded")
```

---

## Mobile-Specific Problem

### Dynamic View IDs

Unlike web where CSS classes are the problem, mobile has different sources of instability:

```
iOS View Hierarchy (Unstable):
UIButton (0x7f8b4c0123a0)         ← Memory address, changes every launch
  └── UIButtonLabel

Android View Tree (Unstable):
Button
  android:id="@+id/button1"        ← Often auto-generated or non-descriptive

React Native Bridge (Unstable):
RCTButton (nativeID: rn_42)       ← Bridge-generated, changes on re-render
```

**Sources of instability:**
- ❌ Memory addresses (change every launch)
- ❌ Auto-generated view IDs
- ❌ Framework-internal identifiers
- ❌ Position in view hierarchy (changes with layout)
- ❌ Index-based identification (changes with list order)

---

## The Solution: Platform-Specific Stable Identifiers

Add semantic identifiers using each platform's native mechanism:

```
iOS:        accessibilityIdentifier = "button.add-to-cart"
Android:    testTag("button.add-to-cart")
Flutter:    Key('button.add-to-cart')
RN:         testID="button.add-to-cart"
```

**Convention**: Use dot notation `component-type.instance-id` combining the component type and instance identifier into a single string.

---

## Using FS.setAttribute for Data Attributes on Mobile

In addition to platform-native identifiers, you can set the same data attributes used on web by calling `FS.setAttribute`. This is especially useful for analytics attributes like `data-section`, `data-position`, and `data-state` that don't map naturally to a single identifier string.

### iOS (Swift)

```swift
import FullStory

// Set data attributes on a view
FS.setAttribute(view, ["data-component": "card",
                        "data-id": "wireless-headphones",
                        "data-position": "1"])
```

### Android (Kotlin)

```kotlin
import com.fullstory.FS

// Set data attributes on a view
FS.setAttribute(view, mapOf(
    "data-component" to "card",
    "data-id" to "wireless-headphones",
    "data-position" to "1"
))
```

### React Native

```tsx
import FullStory from '@fullstory/react-native';

// Set data attributes on a component ref
FullStory.setAttribute(viewRef, {
  'data-component': 'card',
  'data-id': 'wireless-headphones',
  'data-position': '1',
});
```

### Flutter

```dart
import 'package:fullstory_flutter/fullstory_flutter.dart';

// Set data attributes on a widget
FS.setAttribute(key, {
  'data-component': 'card',
  'data-id': 'wireless-headphones',
  'data-position': '1',
});
```

> **When to use FS.setAttribute vs native identifiers**: Use platform-native identifiers (`accessibilityIdentifier`, `testTag`, `testID`, `Key`) for the primary `component.id` identification. Use `FS.setAttribute` for additional analytics attributes like `data-section`, `data-position`, and `data-state` that you want Fullstory to capture.

---

## iOS

### UIKit

```swift
// ProductCardView.swift
class ProductCardView: UIView {

    private let productImageView: UIImageView = {
        let imageView = UIImageView()
        imageView.accessibilityIdentifier = "card.product-image"
        return imageView
    }()

    private let productNameLabel: UILabel = {
        let label = UILabel()
        label.accessibilityIdentifier = "card.product-name"
        return label
    }()

    private let priceLabel: UILabel = {
        let label = UILabel()
        label.accessibilityIdentifier = "card.price"
        return label
    }()

    private let addToCartButton: UIButton = {
        let button = UIButton(type: .system)
        button.accessibilityIdentifier = "button.add-to-cart"
        button.accessibilityLabel = "Add to Cart"  // For screen readers
        return button
    }()

    override init(frame: CGRect) {
        super.init(frame: frame)
        accessibilityIdentifier = "card.wireless-headphones"
        setupViews()
    }

    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
}
```

#### UIKit Helper Extension

```swift
// StableIdentifier.swift
extension UIView {
    /// Sets a stable identifier following component-type.instance-id convention
    func setStableIdentifier(component: String, id: String? = nil) {
        if let id = id {
            accessibilityIdentifier = "\(component).\(id)"
        } else {
            accessibilityIdentifier = component
        }
    }
}

// Usage
addToCartButton.setStableIdentifier(component: "button", id: "add-to-cart")
productCard.setStableIdentifier(component: "card", id: product.slug)
```

---

### SwiftUI

```swift
// ProductCard.swift
struct ProductCard: View {
    let product: Product
    let onAddToCart: () -> Void

    var body: some View {
        VStack {
            AsyncImage(url: product.imageURL)
                .accessibilityIdentifier("card.product-image")

            Text(product.name)
                .accessibilityIdentifier("card.product-name")

            Text(product.formattedPrice)
                .accessibilityIdentifier("card.price")

            Button("Add to Cart") {
                onAddToCart()
            }
            .accessibilityIdentifier("button.add-to-cart")
            .accessibilityLabel("Add \(product.name) to cart")
        }
        .accessibilityIdentifier("card.\(product.slug)")
    }
}
```

#### SwiftUI ViewModifier Helper

```swift
// StableIdentifier.swift
extension View {
    /// Adds stable identifier for Fullstory/testing/CUA
    func stableIdentifier(_ component: String, id: String? = nil) -> some View {
        let identifier = id != nil ? "\(component).\(id!)" : component
        return self.accessibilityIdentifier(identifier)
    }
}

// Usage
Button("Add to Cart") { }
    .stableIdentifier("button", id: "add-to-cart")
```

---

### iOS Good/Bad Examples

```swift
// ✅ GOOD: Descriptive identifiers with component types
class CheckoutViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        view.accessibilityIdentifier = "checkout"  // Section/screen

        shippingSection.accessibilityIdentifier = "form.shipping"
        addressField.accessibilityIdentifier = "form.address-input"
        paymentSection.accessibilityIdentifier = "form.payment"
        submitButton.accessibilityIdentifier = "button.place-order"
    }
}
```

```swift
// ❌ BAD: Generic or position-based identifiers
button1.accessibilityIdentifier = "button"          // Too generic
button2.accessibilityIdentifier = "button2"         // Position-based
cell.accessibilityIdentifier = "cell_\(indexPath.row)"  // Index changes

// ✅ CORRECTED
addToCartButton.accessibilityIdentifier = "button.add-to-cart"
submitButton.accessibilityIdentifier = "button.place-order"
cell.accessibilityIdentifier = "card.product.\(product.id)"  // Business ID
```

---

## Android

### Views (XML + Kotlin/Java)

```xml
<!-- product_card.xml -->
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:tag="card.wireless-headphones">

    <ImageView
        android:id="@+id/productImage"
        android:contentDescription="card.product-image"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <TextView
        android:id="@+id/productName"
        android:contentDescription="card.product-name"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <TextView
        android:id="@+id/price"
        android:contentDescription="card.price"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <Button
        android:id="@+id/addToCartButton"
        android:contentDescription="button.add-to-cart"
        android:text="Add to Cart"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

</LinearLayout>
```

---

### Jetpack Compose

```kotlin
// ProductCard.kt
@Composable
fun ProductCard(
    product: Product,
    onAddToCart: () -> Unit
) {
    Column(
        modifier = Modifier.testTag("card.${product.slug}")
    ) {
        AsyncImage(
            model = product.imageUrl,
            contentDescription = "Product image",
            modifier = Modifier.testTag("card.product-image")
        )

        Text(
            text = product.name,
            modifier = Modifier.testTag("card.product-name")
        )

        Text(
            text = product.formattedPrice,
            modifier = Modifier.testTag("card.price")
        )

        Button(
            onClick = onAddToCart,
            modifier = Modifier
                .testTag("button.add-to-cart")
                .semantics {
                    contentDescription = "Add ${product.name} to cart"
                }
        ) {
            Text("Add to Cart")
        }
    }
}
```

#### Compose Helper Extensions

```kotlin
// StableIdentifiers.kt
fun Modifier.stableIdentifier(component: String, id: String? = null): Modifier {
    val tag = if (id != null) "$component.$id" else component
    return this.testTag(tag)
}

// Usage
Button(
    onClick = onAddToCart,
    modifier = Modifier.stableIdentifier("button", "add-to-cart")
) {
    Text("Add to Cart")
}
```

---

### Android Good/Bad Examples

```kotlin
// ✅ GOOD: Compose with descriptive identifiers
@Composable
fun CheckoutScreen() {
    Column(modifier = Modifier.testTag("checkout")) {
        ShippingSection(
            modifier = Modifier.testTag("form.shipping")
        )
        PaymentSection(
            modifier = Modifier.testTag("form.payment")
        )
        Button(
            modifier = Modifier.testTag("button.place-order")
        ) {
            Text("Place Order")
        }
    }
}
```

```kotlin
// ❌ BAD: Generic or index-based
Modifier.testTag("button")                    // Too generic
Modifier.testTag("item_$index")               // Position-based
Modifier.testTag("view1")                     // Non-descriptive

// ✅ CORRECTED
Modifier.testTag("button.add-to-cart")
Modifier.testTag("card.product.${product.id}")
Modifier.testTag("button.place-order")
```

---

## React Native

### Basic Implementation

```tsx
// ProductCard.tsx
import React from 'react';
import { View, Text, Image, TouchableOpacity } from 'react-native';

interface ProductCardProps {
  product: Product;
  onAddToCart: () => void;
}

export const ProductCard: React.FC<ProductCardProps> = ({
  product,
  onAddToCart
}) => {
  return (
    <View testID={`card.${product.slug}`}>
      <Image
        source={{ uri: product.imageUrl }}
        testID="card.product-image"
        accessibilityLabel={`Image of ${product.name}`}
      />

      <Text testID="card.product-name">
        {product.name}
      </Text>

      <Text testID="card.price">
        {product.formattedPrice}
      </Text>

      <TouchableOpacity
        testID="button.add-to-cart"
        accessibilityLabel={`Add ${product.name} to cart`}
        accessibilityRole="button"
        onPress={onAddToCart}
      >
        <Text>Add to Cart</Text>
      </TouchableOpacity>
    </View>
  );
};
```

### React Native Helper Hook

```tsx
// useStableIdentifier.ts
export function useStableIdentifier(component: string) {
  return {
    root: (id?: string) => ({
      testID: id ? `${component}.${id}` : component
    }),
    child: (name: string) => ({
      testID: `${component}.${name}`
    }),
  };
}

// Usage
export const ProductCard: React.FC<Props> = ({ product, onAddToCart }) => {
  const sel = useStableIdentifier('card');

  return (
    <View {...sel.root(product.slug)}>
      <Image {...sel.child('product-image')} source={{ uri: product.imageUrl }} />
      <Text {...sel.child('product-name')}>{product.name}</Text>
      <TouchableOpacity testID="button.add-to-cart" onPress={onAddToCart}>
        <Text>Add to Cart</Text>
      </TouchableOpacity>
    </View>
  );
};
```

---

### React Native Good/Bad Examples

```tsx
// ✅ GOOD: Clear hierarchy and purpose
const CheckoutScreen: React.FC = () => {
  return (
    <ScrollView testID="checkout">
      <View testID="form.shipping">
        <TextInput testID="form.address-input" />
        <TextInput testID="form.city-input" />
      </View>

      <View testID="form.payment">
        <TextInput testID="form.card-input" />
      </View>

      <TouchableOpacity
        testID="button.place-order"
        accessibilityLabel="Place order"
      >
        <Text>Place Order</Text>
      </TouchableOpacity>
    </ScrollView>
  );
};
```

```tsx
// ❌ BAD: Generic or position-based
<View testID="view" />                         // Too generic
<TouchableOpacity testID="button1" />          // Non-descriptive
<FlatList
  renderItem={({ item, index }) => (
    <View testID={`item-${index}`} />          // Position-based
  )}
/>

// ✅ CORRECTED
<View testID="checkout" />
<TouchableOpacity testID="button.add-to-cart" />
<FlatList
  renderItem={({ item }) => (
    <View testID={`card.product.${item.id}`} />  // Business ID
  )}
/>
```

---

## Flutter

### Basic Implementation

```dart
// product_card.dart
import 'package:flutter/material.dart';

class ProductCard extends StatelessWidget {
  final Product product;
  final VoidCallback onAddToCart;

  const ProductCard({
    Key? key,
    required this.product,
    required this.onAddToCart,
  }) : super(key: Key('card.${product.slug}'));

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Image.network(
          product.imageUrl,
          key: const Key('card.product-image'),
          semanticsLabel: 'Image of ${product.name}',
        ),

        Text(
          product.name,
          key: const Key('card.product-name'),
        ),

        Text(
          product.formattedPrice,
          key: const Key('card.price'),
        ),

        Semantics(
          label: 'Add ${product.name} to cart',
          button: true,
          child: ElevatedButton(
            key: const Key('button.add-to-cart'),
            onPressed: onAddToCart,
            child: const Text('Add to Cart'),
          ),
        ),
      ],
    );
  }
}
```

### Flutter Helper Extension

```dart
// stable_identifier.dart
extension StableIdentifier on String {
  /// Creates a Key from a stable identifier string
  Key toKey() => Key(this);
}

extension StableIdentifierWidget on Widget {
  /// Wraps widget with a stable identifier Key
  Widget withStableId(String component, [String? id]) {
    final identifier = id != null ? '$component.$id' : component;
    return KeyedSubtree(
      key: Key(identifier),
      child: this,
    );
  }
}

// Usage
ElevatedButton(
  onPressed: onAddToCart,
  child: const Text('Add to Cart'),
).withStableId('button', 'add-to-cart')
```

---

### Flutter Good/Bad Examples

```dart
// ✅ GOOD: Clear hierarchy with Keys
class CheckoutScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      key: const Key('checkout'),
      body: Column(
        children: [
          _ShippingSection(
            key: const Key('form.shipping'),
          ),
          _PaymentSection(
            key: const Key('form.payment'),
          ),
          ElevatedButton(
            key: const Key('button.place-order'),
            onPressed: _placeOrder,
            child: const Text('Place Order'),
          ),
        ],
      ),
    );
  }
}
```

```dart
// ❌ BAD: Auto-generated or index-based keys
ListView.builder(
  itemBuilder: (context, index) => ProductTile(
    key: Key('$index'),           // Index-based, unstable
  ),
)

Container(key: UniqueKey())       // Changes every rebuild!

ElevatedButton(
  key: const Key('button'),       // Too generic
)

// ✅ CORRECTED
ListView.builder(
  itemBuilder: (context, index) => ProductTile(
    key: Key('card.product.${products[index].id}'),  // Business ID
    product: products[index],
  ),
)

ElevatedButton(
  key: const Key('button.add-to-cart'),
)
```

---

## Common Patterns (All Platforms)

### List Items with Business IDs

**Don't use index-based identifiers.** Use business identifiers:

| Platform | Bad | Good |
|----------|-----|------|
| iOS | `cell_\(indexPath.row)` | `card.product.\(product.id)` |
| Android | `item_$index` | `card.product.${product.id}` |
| React Native | `item-${index}` | `card.product.${product.id}` |
| Flutter | `Key('$index')` | `Key('card.product.${product.id}')` |

### Screen/Component Hierarchy

```
Screen (root):         "checkout"                    ← Section/screen name
  Form:                "form.shipping"               ← Component type + instance
    Input:             "form.address-input"           ← Component type + instance
    Input:             "form.city-input"
  Form:                "form.payment"
    Input:             "form.card-input"
  Button:              "button.place-order"           ← Component type + instance
```

### Mobile Pages API Integration

When implementing stable selectors alongside the Fullstory Pages API, use your screen identifiers consistently:

```swift
// iOS — Screen lifecycle with stable selectors + Pages API
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)

    // Pages API: establish page context
    let page = FS.page(withName: "Checkout")
    page.start()
    page.set(["step": "shipping", "cartValue": cartTotal])

    // Stable selectors already set on views
    // "button.place-order", "form.shipping", etc.
}
```

```kotlin
// Android Compose — Screen lifecycle with stable selectors + Pages API
@Composable
fun CheckoutScreen() {
    // Pages API: establish page context
    LaunchedEffect(Unit) {
        val page = FS.page("Checkout")
        page.start()
        page.set(mapOf("step" to "shipping"))
    }

    Column(modifier = Modifier.testTag("checkout")) {
        // Stable selectors on interactive elements
        Button(modifier = Modifier.testTag("button.place-order")) {
            Text("Place Order")
        }
    }
}
```

### Privacy Integration

Combine stable identifiers with Fullstory privacy controls:

```swift
// iOS - Stable identifier + privacy masking
sensitiveField.accessibilityIdentifier = "form.ssn-input"
sensitiveField.fsClass = ["fs-exclude"]  // Privacy control
```

```kotlin
// Android Compose - Stable identifier + privacy
TextField(
    modifier = Modifier
        .testTag("form.ssn-input")
        .fsClass("fs-exclude")  // Privacy control
)
```

```tsx
// React Native - Stable identifier + privacy
<TextInput
  testID="form.ssn-input"
  fsClass="fs-exclude"  // Privacy control
/>
```

---

## Troubleshooting

### Identifiers Not Visible in Fullstory

**iOS:**
- Ensure `accessibilityIdentifier` is set (not just `accessibilityLabel`)
- Check that view is in the visible hierarchy
- Verify identifier survives view lifecycle

**Android:**
- For Compose, use `testTag` modifier
- For Views, check `contentDescription` or `tag`
- Ensure ProGuard/R8 isn't stripping identifiers

**React Native:**
- Use `testID` prop (not just `accessibilityLabel`)
- Verify native view receives the prop
- Check for conditional rendering issues

**Flutter:**
- Use `Key` on the widget (not just Semantics)
- Ensure key persists across rebuilds
- Avoid `UniqueKey()` - it changes every rebuild

### Identifiers in Production

**Problem**: Identifiers stripped in release builds

**Solutions by platform:**

| Platform | Solution |
|----------|----------|
| iOS | `accessibilityIdentifier` is NOT stripped in release |
| Android | Keep `testTag` in release; don't use test-only configurations |
| React Native | `testID` is preserved; don't strip in babel config |
| Flutter | `Key` is preserved; don't use debug-only code |

### Too Many Results / Duplicates

**Problem**: Same identifier on multiple elements

**Solution**: Use the component type + instance id pattern:

```
❌ Bad:  "add-to-cart" (appears on every product card's button)
✅ Good: "button.add-to-cart" (component type + instance)
✅ Best: "card.product.SKU123" + "button.add-to-cart" (hierarchy)
```

---

## KEY TAKEAWAYS FOR AGENT

When helping mobile developers implement stable selectors:

### Platform Detection

First, identify the platform:
1. **iOS (Swift)** → `accessibilityIdentifier`
2. **iOS SwiftUI** → `.accessibilityIdentifier()`
3. **Android (Kotlin)** → `contentDescription` or `tag`
4. **Android Compose** → `Modifier.testTag()`
5. **React Native** → `testID`
6. **Flutter** → `Key()`

### Approach Selection

Ask the developer: **"Do you have a shared component library?"**
- **Yes** → Framework approach: build identifiers into shared components
- **No** → Individual approach: add identifiers to each element manually

### Universal Principles (All Platforms)

1. **Dot notation**: `component-type.instance-id` pattern (e.g., `"button.add-to-cart"`)
2. **Business IDs for lists**: `card.product.SKU123` not `item-0`
3. **Purpose over appearance**: `button.add-to-cart` not `blue-button`
4. **Combine with accessibility**: Stable ID + accessibility label
5. **Use FS.setAttribute for analytics attributes**: `data-section`, `data-position`, `data-state`

### Platform-Specific Notes

| Platform | Key Point |
|----------|-----------|
| iOS | `accessibilityIdentifier` ≠ `accessibilityLabel` — use both |
| Android | Compose uses `testTag`; Views use `contentDescription` |
| React Native | `testID` for testing/Fullstory; `accessibilityLabel` for screen readers |
| Flutter | `Key` persists identity; avoid `UniqueKey()` |

### Questions to Ask Developers

1. "What platform/framework are you using?"
2. "Do you have a shared component library or design system?"
3. "Are your view identifiers stable across app launches?"
4. "How do you identify list items—by index or business ID?"
5. "Are you using the Fullstory Pages API for screen tracking?"
6. "Are you using any E2E testing frameworks?"

### Implementation Checklist (Mobile)

```markdown
□ Choose approach (Framework vs Individual vs Hybrid)
□ Set stable identifiers on screen roots (e.g., "checkout")
□ Set component type + id on interactive elements (e.g., "button.add-to-cart")
□ Use business IDs for list items (not indices)
□ Use FS.setAttribute for additional analytics attributes (section, position, state)
□ Implement Pages API for screen lifecycle (see mobile-instrumentation-orchestrator)
□ Combine with accessibility labels for screen readers
□ Verify identifiers in debug tools (Xcode/Android Studio)
□ Test identifiers survive app lifecycle
□ Configure E2E tests to use stable identifiers
```

---

## REFERENCE LINKS

### Fullstory Mobile SDKs
- **iOS SDK**: https://developer.fullstory.com/mobile/ios/
- **Android SDK**: https://developer.fullstory.com/mobile/android/
- **React Native SDK**: https://developer.fullstory.com/mobile/react-native/
- **Flutter SDK**: https://developer.fullstory.com/mobile/flutter/

### Fullstory Data Attributes
- **Data Attributes Guide**: See `fullstory-stable-selectors/SKILL.md` for the full attribute reference
- **iOS setAttribute**: https://developer.fullstory.com/mobile/ios/
- **Android setAttribute**: https://developer.fullstory.com/mobile/android/

### Platform Documentation
- **iOS Accessibility**: https://developer.apple.com/accessibility/
- **Android Testing**: https://developer.android.com/training/testing
- **React Native Testing**: https://reactnative.dev/docs/testing-overview
- **Flutter Testing**: https://docs.flutter.dev/testing

### Testing Frameworks
- **Detox (React Native)**: https://wix.github.io/Detox/
- **Espresso (Android)**: https://developer.android.com/training/testing/espresso
- **XCUITest (iOS)**: https://developer.apple.com/documentation/xctest
- **Flutter integration_test**: https://docs.flutter.dev/testing/integration-tests
- **Maestro (Cross-platform)**: https://maestro.mobile.dev/

---

*This skill provides mobile-specific implementation guidance for stable selectors. See SKILL.md for core concepts and SKILL-WEB.md for web implementation.*
