---
name: fullstory-page-properties-android
version: v1
platforms:
  - android
sdks:
  - fullstory-android
description: Android implementation guide for Fullstory's Page Properties API. Includes API reference and code examples for Android (Kotlin/Jetpack Compose).
parent_skill: fullstory-page-properties
related_skills:
  - fullstory-page-properties
  - fullstory-user-properties
  - fullstory-analytics-events
---

# Fullstory Page Properties — Android Implementation

> **Core Concepts**: See [SKILL.md](./SKILL.md) for pageName limits, property scoping, and best practices.
>
> **Other Platforms**: [iOS](./SKILL-IOS.md) | [Flutter](./SKILL-FLUTTER.md) | [React Native](./SKILL-REACT-NATIVE.md)

---

## Quick Reference

| Step | Method | Lifecycle Hook |
|------|--------|----------------|
| 1. Create | `FS.page(pageName)` → `FSPage` | `onCreate` |
| 2. Start view | `FSPage.start()` | `onResume` |
| 3. Update props | `FSPage.updateProperties(map)` | any time |
| 4. End view | `FSPage.end()` | `onPause` (optional) |

---

## Page Lifecycle Model

### Understanding the Page Lifecycle

#### 1. **Create a Page** — `onCreate`

Call `FS.page()` to create an `FSPage` instance. Do this once in `onCreate` so the object is available throughout the Activity/Fragment lifecycle. Optionally pass initial properties.

```kotlin
private var page: FSPage? = null

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    // Restore from saved state, or create fresh
    page = savedInstanceState?.getParcelable("com.myapp.PAGE")
        ?: FS.page("Product Detail", mapOf(
            "productId" to "12345",
            "category" to "Electronics"
        ))
}
```

> **Tip:** `FSPage` implements `Parcelable`. Persist it in `onSaveInstanceState` and restore it in `onCreate` to avoid losing properties across configuration changes.

#### 2. **Start a View** — `onResume`

Call `FSPage.start()` to signal the beginning of a page view. Each call to `start()` is recorded as a distinct view of the page.

```kotlin
override fun onResume() {
    super.onResume()
    page?.start()
}
```

You can also pass `propertyUpdates` to `start()` to merge additional properties atomically as the view begins:

```kotlin
override fun onResume() {
    super.onResume()
    page?.start(mapOf("cartSize" to cart.size))
}
```

#### 3. **Update Page Properties** — any time

Call `FSPage.updateProperties()` to **merge** new properties into the page. This is a recursive merge — it does not replace the entire properties map.

```kotlin
fun onFiltersChanged(filters: List<String>) {
    page?.updateProperties(mapOf(
        "filterCount" to filters.size,
        "activeFilters" to filters
    ))
}
```

> **Note:** Property updates are not applied retroactively to already-ended views, but will be included in the next `start()` call.

#### 4. **End a Page View** — `onPause` (optional)

Call `FSPage.end()` to explicitly mark the end of a page view. This is only necessary if you need to leave portions of your app without a defined page (e.g., ending a checkout flow so unrelated screens aren't attributed to it).

```kotlin
override fun onPause() {
    super.onPause()
    page?.end()
}
```

If another page's `start()` is called, the current page ends implicitly — you do not need to call `end()` for normal navigation.

#### **Single Active Page Constraint**

Only **one** page can be active at any time. Starting a new page implicitly ends the previous one.

---

## API Reference

```kotlin
import com.fullstory.FS
import com.fullstory.FSPage

// Create a page (returns FSPage)
fun FS.page(pageName: String): FSPage
fun FS.page(pageName: String, properties: Map<String, *>): FSPage

// FSPage methods
fun FSPage.start()
fun FSPage.start(propertyUpdates: Map<String, *>)
fun FSPage.updateProperties(properties: Map<String, *>)
fun FSPage.end()
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pageName` | String | Yes | Static name for the page (e.g., `"Product Detail"`) |
| `properties` | Map<String, *> | No | Initial key-value attributes for the page |
| `propertyUpdates` | Map<String, *> | No | Properties to merge before starting the view |

### Limits

| Limit | Value |
|-------|-------|
| Properties per page | 50 unique keys |
| Properties across all pages | 500 unique keys |
| Unique `pageName` values | 7,500 (shared with URL-defined pages) |

---

## Implementation Examples

### ✅ GOOD: Activity — Full Lifecycle

```kotlin
class ProductDetailActivity : AppCompatActivity() {
    private var page: FSPage? = null
    private lateinit var product: Product

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        page = savedInstanceState?.getParcelable("com.myapp.PAGE")
            ?: FS.page("Product Detail", mapOf(
                "productId" to product.id,
                "productName" to product.name,
                "category" to product.category,
                "price" to product.price,
                "inStock" to product.inStock
            ))
    }

    override fun onResume() {
        super.onResume()
        page?.start()
    }

    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putParcelable("com.myapp.PAGE", page)
    }
}
```

### ✅ GOOD: Fragment

```kotlin
class SearchFragment : Fragment() {
    private var page: FSPage? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        page = savedInstanceState?.getParcelable("com.myapp.PAGE")
            ?: FS.page("Search Results", mapOf(
                "searchTerm" to "",
                "resultsCount" to 0
            ))
    }

    override fun onResume() {
        super.onResume()
        page?.start()
    }

    fun onResultsLoaded(results: SearchResults) {
        page?.updateProperties(mapOf(
            "searchTerm" to results.query,
            "resultsCount" to results.total,
            "hasResults" to (results.total > 0)
        ))
    }

    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putParcelable("com.myapp.PAGE", page)
    }
}
```

### ✅ GOOD: Inline (no persistence needed)

If you don't need to call `updateProperties` or `end`, you can create and start in one call:

```kotlin
override fun onResume() {
    super.onResume()
    FS.page("Home").start()
}
```

### ✅ GOOD: Jetpack Compose

```kotlin
@Composable
fun ProductDetailScreen(product: Product) {
    DisposableEffect(product.id) {
        val page = FS.page("Product Detail", mapOf(
            "productId" to product.id,
            "productName" to product.name,
            "category" to product.category,
            "price" to product.price,
            "inStock" to product.inStock
        ))
        page.start()
        onDispose { page.end() }
    }

    ProductContent(product = product)
}
```

### ✅ GOOD: Checkout Flow with updateProperties

```kotlin
class CheckoutFragment : Fragment() {
    private var page: FSPage? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        page = FS.page("Checkout", mapOf(
            "checkoutStep" to 1,
            "checkoutStepName" to "Cart Review"
        ))
    }

    override fun onResume() {
        super.onResume()
        page?.start()
    }

    fun onProceedToShipping(cart: Cart) {
        page?.updateProperties(mapOf(
            "checkoutStep" to 2,
            "checkoutStepName" to "Shipping",
            "cartValue" to cart.subtotal
        ))
    }

    fun onProceedToPayment(shipping: ShippingOption) {
        page?.updateProperties(mapOf(
            "checkoutStep" to 3,
            "checkoutStepName" to "Payment",
            "shippingMethod" to shipping.name
        ))
    }

    // Explicit end when leaving checkout flow entirely
    fun onExitCheckout() {
        page?.end()
    }
}
```

### ✅ GOOD: Explicit end when leaving a flow

```kotlin
// Only needed if you want parts of your app to have NO active page
override fun onPause() {
    super.onPause()
    page?.end()
}
```

---

## ❌ BAD Implementation Examples

```kotlin
// BAD: Using FS.setPage() — this method does not exist
FS.setPage("Product Detail", mapOf("productId" to "123"))

// BAD: Dynamic pageName — exhausts the 7,500 pageName limit
val page = FS.page(product.name)

// BAD: Creating the page in onResume instead of onCreate
// (loses Parcelable persistence on config changes)
override fun onResume() {
    super.onResume()
    page = FS.page("Product Detail", mapOf(...))  // Too late
    page?.start()
}

// BAD: User identity data in page properties
val page = FS.page("Dashboard", mapOf(
    "userId" to user.id,      // Use FS.identify() instead
    "userEmail" to user.email // Use FS.identify() instead
))
```

---

## Reference Links

- **Create Pages**: https://developer.fullstory.com/mobile/android/pages/create-pages/
- **Start Page**: https://developer.fullstory.com/mobile/android/pages/start-page/
- **Update Page Properties**: https://developer.fullstory.com/mobile/android/pages/update-page-properties/
- **End Page**: https://developer.fullstory.com/mobile/android/pages/end-page/
- **API Reference**: https://developer.fullstory.com/mobile/android/api-reference/
