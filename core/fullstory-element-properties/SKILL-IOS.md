---
name: fullstory-element-properties-ios
version: v1
description: iOS implementation guide for Fullstory's Element Properties API. Includes setup, API reference, and code examples for Swift/SwiftUI.
parent_skill: fullstory-element-properties
platforms: [ios]
related_skills:
  - fullstory-element-properties
  - fullstory-privacy-controls
  - fullstory-getting-started
---

# Fullstory Element Properties — iOS

> **Core Concepts**: See [SKILL.md](./SKILL.md) for property types, inheritance, and best practices.

---

## Setup Guide

For SDK installation, see [fullstory-getting-started/SKILL-IOS.md](../../meta/fullstory-getting-started/SKILL-IOS.md).

**Import:**

```swift
import FullStory
```

---

## Quick Reference

| API | Method |
|-----|--------|
| setAttribute | `FS.setAttribute(view:attributeName:attributeValue:)`, `view.fsSetAttribute(_:value:)` |
| addClass | `FS.addClass(view, className:)`, `view.fsAddClass()` |
| addClasses | `FS.addClasses(view, classNames:)`, `view.fsAddClasses()` |

---

## API Reference

**Attributes** — attach key-value data to views (primary use case):

```swift
// Function call
FS.setAttribute(view: UIView, attributeName: String, attributeValue: String)

// UIView extension
view.fsSetAttribute("data-key", value: "value")
```

All values must be strings — use `String()` for numbers/booleans.

**Classes** — add CSS-like class names for identification or privacy:

```swift
// UIKit
FS.addClass(view, className: "product-card")
FS.addClasses(view, classNames: ["featured", "on-sale"])
view.fsAddClass("my-class")
view.fsAddClasses([.mask, "custom"])

// SwiftUI
Text("Label").fsAddClass("price")
Button("Buy") { }.fsAddClasses(["cta", "primary"])
```

For privacy classes (`.mask`, `.unmask`, `.exclude`, etc.), see [fullstory-privacy-controls](../fullstory-privacy-controls/SKILL-IOS.md).

---

## ✅ GOOD Examples

### Product Card with Properties

```swift
class ProductCardView: UIView {
    private var addToCartButton: UIButton!
    
    func configure(with product: Product) {
        // Set attribute values
        FS.setAttribute(self, attributeName: "data-product-id", attributeValue: product.id)
        FS.setAttribute(self, attributeName: "data-product-name", attributeValue: product.name)
        FS.setAttribute(self, attributeName: "data-category", attributeValue: product.category)
        FS.setAttribute(self, attributeName: "data-price", attributeValue: String(product.price))
        FS.setAttribute(self, attributeName: "data-on-sale", attributeValue: String(product.isOnSale))
        
        // Build properties schema
        let schema: [String: Any] = [
            "data-product-id": ["type": "str", "name": "productId"],
            "data-product-name": ["type": "str", "name": "productName"],
            "data-category": ["type": "str", "name": "category"],
            "data-price": ["type": "real", "name": "price"],
            "data-on-sale": ["type": "bool", "name": "isOnSale"]
        ]
        
        if let schemaData = try? JSONSerialization.data(withJSONObject: schema),
           let schemaString = String(data: schemaData, encoding: .utf8) {
            FS.setAttribute(self, attributeName: "data-fs-properties-schema", attributeValue: schemaString)
        }
        
        // Name the element
        FS.setAttribute(self, attributeName: "data-fs-element", attributeValue: "Product Card")
        FS.setAttribute(self, attributeName: "data-fs-classification", attributeValue: "unrestricted") // who can view in FS
        
        // Add class for identification/filtering
        if product.isOnSale {
            self.fsAddClasses(["product-card", "onSale"])
        } else if product.isFeatured {
            self.fsAddClasses(["product-card", "featured"])
        } else {
            self.fsAddClass("product-card")
        }
        
        // Child button inherits parent properties
        addToCartButton.fsSetAttribute("data-fs-element", value: "Add to Cart Button")
    }
}
```

### Table View Cell with Reuse Handling

```swift
class ProductTableViewCell: UITableViewCell {
    private var currentAttributes: [String] = []
    
    override func prepareForReuse() {
        super.prepareForReuse()
        clearFullstoryAttributes()
    }
    
    func configure(with product: Product) {
        clearFullstoryAttributes()
        
        setAndTrack("data-product-id", product.id)
        setAndTrack("data-product-name", product.name)
        setAndTrack("data-price", String(product.price))
        setAndTrack("data-fs-element", "Product Cell")
    }
    
    private func setAndTrack(_ attribute: String, _ value: String) {
        FS.setAttribute(self, attributeName: attribute, attributeValue: value)
        currentAttributes.append(attribute)
    }
    
    private func clearFullstoryAttributes() {
        currentAttributes.forEach { FS.setAttribute(self, attributeName: $0, attributeValue: "") }
        currentAttributes.removeAll()
    }
}
```

---

## ❌ BAD Examples

```swift
// BAD: Including formatting in values
FS.setAttribute(view, attributeName: "data-price", attributeValue: "$\(price)") // includes $
FS.setAttribute(view, attributeName: "data-stock", attributeValue: "\(stock) items") // includes text

// BAD: Not handling cell reuse
class ProductCell: UITableViewCell {
    func configure(with product: Product) {
        // Setting without clearing — old attributes remain on reuse!
        FS.setAttribute(self, attributeName: "data-product-id", attributeValue: product.id)
    }
}

// BAD: Setting schema before values
FS.setAttribute(view, attributeName: "data-fs-properties-schema", attributeValue: schema)
FS.setAttribute(view, attributeName: "data-product-id", attributeValue: id) // TOO LATE
```

---

## Reference

- **API Docs**: https://developer.fullstory.com/mobile/ios/fullcapture/set-element-properties/
- **Help Center**: https://help.fullstory.com/hc/en-us/articles/24236341468311-Extracted-Element-Properties
