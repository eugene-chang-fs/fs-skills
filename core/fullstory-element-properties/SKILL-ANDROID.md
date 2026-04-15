---
name: fullstory-element-properties-android
version: v1
description: Android implementation guide for Fullstory's Element Properties API. Includes setup, API reference, and code examples for Kotlin/Java.
parent_skill: fullstory-element-properties
platforms: [android]
related_skills:
  - fullstory-element-properties
  - fullstory-privacy-controls
  - fullstory-getting-started
---

# Fullstory Element Properties — Android

> **Core Concepts**: See [SKILL.md](./SKILL.md) for property types, inheritance, and best practices.

---

## Setup Guide

For SDK installation, see [fullstory-getting-started/SKILL-ANDROID.md](../../meta/fullstory-getting-started/SKILL-ANDROID.md).

**Import:**

```kotlin
import com.fullstory.FS
```

---

## Quick Reference

| API | Method |
|-----|--------|
| setAttribute | `FS.setAttribute(view, attributeName, attributeValue)` |

---

## API Reference

```kotlin
FS.setAttribute(view: View, attributeName: String, attributeValue: String)
```

All values must be strings — use `.toString()` or `String.valueOf()` for numbers/booleans.

---

## ✅ GOOD Examples

### Product Card ViewHolder (Kotlin)

```kotlin
class ProductCardViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
    private val cardView: View = itemView.findViewById(R.id.product_card)
    private val trackedAttributes = mutableListOf<String>()
    
    fun bind(product: Product) {
        // Clear previous attributes (important for recycled views)
        clearAttributes()
        
        // Set attribute values
        setAndTrack("data-product-id", product.id)
        setAndTrack("data-product-name", product.name)
        setAndTrack("data-category", product.category)
        setAndTrack("data-price", product.price.toString())
        setAndTrack("data-on-sale", product.isOnSale.toString())
        
        // Build and set schema
        val schema = JSONObject().apply {
            put("data-product-id", JSONObject().put("type", "str").put("name", "productId"))
            put("data-product-name", JSONObject().put("type", "str").put("name", "productName"))
            put("data-category", JSONObject().put("type", "str").put("name", "category"))
            put("data-price", JSONObject().put("type", "real").put("name", "price"))
            put("data-on-sale", JSONObject().put("type", "bool").put("name", "isOnSale"))
        }.toString()
        
        setAndTrack("data-fs-properties-schema", schema)
        setAndTrack("data-fs-element", "Product Card")
        setAndTrack("data-fs-classification", "unrestricted") // who can view in FS
    }
    
    private fun setAndTrack(name: String, value: String) {
        FS.setAttribute(cardView, name, value)
        trackedAttributes.add(name)
    }
    
    private fun clearAttributes() {
        trackedAttributes.forEach { FS.setAttribute(cardView, it, "") }
        trackedAttributes.clear()
    }
}
```

### Add to Cart Button (Kotlin)

```kotlin
val schema = JSONObject().apply {
    put("id", "str")
    put("data-product-name", JSONObject().put("type", "str").put("name", "productName"))
    put("data-price", "real")
    put("data-quantity", "int")
}.toString()

val view = findViewById<View>(R.id.btn_add_to_cart)
FS.setAttribute(view, "id", "add-to-cart")
FS.setAttribute(view, "data-product-name", "Baseball Cap")
FS.setAttribute(view, "data-price", "23.99")
FS.setAttribute(view, "data-quantity", "1")
FS.setAttribute(view, "data-fs-properties-schema", schema)
FS.setAttribute(view, "data-fs-element", "Add to Cart Button")
FS.setAttribute(view, "data-fs-classification", "unrestricted") // who can view in FS
```

### Add to Cart Button (Java)

```java
JSONObject schema = new JSONObject();
schema.put("id", "str");
schema.put("data-product-name", new JSONObject().put("type", "str").put("name", "productName"));
schema.put("data-price", "real");
schema.put("data-quantity", "int");

View view = findViewById(R.id.btn_add_to_cart);
FS.setAttribute(view, "id", "add-to-cart");
FS.setAttribute(view, "data-product-name", "Baseball Cap");
FS.setAttribute(view, "data-price", "23.99");
FS.setAttribute(view, "data-quantity", "1");
FS.setAttribute(view, "data-fs-properties-schema", schema.toString());
FS.setAttribute(view, "data-fs-element", "Add to Cart Button");
FS.setAttribute(view, "data-fs-classification", "unrestricted"); // who can view in FS
```

---

## ❌ BAD Examples

```java
// BAD: Including formatting in values
FS.setAttribute(view, "data-price", "$" + price); // includes $
FS.setAttribute(view, "data-stock", stock + " items"); // includes text

// BAD: Not handling view recycling
override fun onBindViewHolder(holder: ViewHolder, position: Int) {
    val product = products[position]
    // Setting without clearing — old attributes remain!
    FS.setAttribute(holder.itemView, "data-product-id", product.id)
}

// BAD: Not converting primitives
FS.setAttribute(view, "data-quantity", quantity); // ERROR: expects String
```

---

## Reference

- **API Docs**: https://developer.fullstory.com/mobile/android/fullcapture/set-element-properties/
- **Help Center**: https://help.fullstory.com/hc/en-us/articles/24236341468311-Extracted-Element-Properties
