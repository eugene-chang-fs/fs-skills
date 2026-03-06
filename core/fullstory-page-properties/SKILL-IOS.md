---
name: fullstory-page-properties-ios
version: v1
platforms:
  - ios
sdks:
  - fullstory-swift
description: iOS implementation guide for Fullstory's Page Properties API. Includes API reference and code examples for iOS (Swift/SwiftUI).
parent_skill: fullstory-page-properties
related_skills:
  - fullstory-page-properties
  - fullstory-user-properties
  - fullstory-analytics-events
---

# Fullstory Page Properties — iOS Implementation

> **Core Concepts**: See [SKILL.md](./SKILL.md) for pageName limits, property scoping, and best practices.
>
> **Other Platforms**: [Android](./SKILL-ANDROID.md) | [Flutter](./SKILL-FLUTTER.md) | [React Native](./SKILL-REACT-NATIVE.md)

## ⚠️ CRITICAL AGENT CONSTRAINTS

**When implementing this SKILL, you MUST:**
- ✅ Add ONLY the exact lines shown in the examples
- ✅ Use the exact API calls and syntax demonstrated
- ✅ Follow the lifecycle patterns shown (viewDidAppear/onAppear only)

**You MUST NOT:**
- ❌ Add error handling, try-catch blocks, or guards beyond what's shown
- ❌ Add logging, print statements, or debug code
- ❌ Add comments or documentation beyond the examples
- ❌ Refactor existing code or "improve" surrounding code
- ❌ Add additional properties not requested by the user
- ❌ Create helper methods, utilities, or abstractions unless shown in examples
- ❌ Add type checking, validation, or nil checks beyond what's shown
- ❌ Add "defensive programming" patterns not in the examples
- ❌ Make the implementation "production-ready" with extras

**Scope**: Add ONLY what is explicitly requested. If asked to "add page properties to ProductDetailView", add only the page properties code shown in the examples — nothing else.

---

## Quick Reference

| API | Method |
|-----|--------|
| Swift | `FS.page(withName: String, properties: [String: Any]?) -> FSPage` |
| Objective-C | `[FS pageWithName:properties:]` |

### FSPage Methods
- `start()` - Signals the start of a page view
- `updateProperties(_:)` - Updates page properties
- `end()` - Signals the end of a page view

---

## Page Lifecycle Model

### Understanding the Page Lifecycle

The Page Properties API follows a specific lifecycle model:

#### 1. **Create and Start a Page**
A page is created with `FS.page(withName:properties:)` and started with `.start()`. At minimum, you must provide:
- **pageName** (String, required): A descriptive name for the page/screen
- **properties** (Dictionary, optional): Initial key-value attributes for the page

```swift
// Example: Create and start a page with initial properties
let page = FS.page(withName: "Product Detail", properties: [
    "productId": "12345",
    "category": "Electronics"
])
page.start()
```

#### 2. **Tie to View Lifecycle**
Pages should be started when the view becomes visible to the user:

| UI Framework | Lifecycle Hook | Notes |
|--------------|----------------|-------|
| UIKit | `viewDidAppear()` | Called when view is visible |
| SwiftUI | `.onAppear` | Called when view appears |

**Example:**

```swift
// UIKit
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    let page = FS.page(withName: "Product Detail", properties: [...])
    page.start()
}

// SwiftUI
.onAppear {
    let page = FS.page(withName: "Product Detail", properties: [...])
    page.start()
}
```

#### 3. **Update Page Properties**
Once a page is started, you can update its properties by calling `updateProperties(:)` on the page object:

```swift
// Example: Update properties as user interacts with the page
page.updateProperties([
    "selectedSize": "Large",     // New property
    "addedToCart": true          // New property
])
```

**Note**: Store a reference to the `FSPage` object if you need to update properties after the page starts.

#### 4. **End a Page**
Pages are ended in two ways:

**Implicit Ending (Recommended)**: A page automatically ends when you start a new page:
```swift
// Current page: "Product Detail"
let productPage = FS.page(withName: "Product Detail", properties: ["productId": "12345"])
productPage.start()

// Starting a new page implicitly ends "Product Detail"
let cartPage = FS.page(withName: "Shopping Cart", properties: ["itemCount": 2])
cartPage.start()
```

**Explicit Ending**: Call `.end()` on the page object when needed:
```swift
productPage.end()
```

#### **Single Active Page Constraint**
⚠️ **Critical**: Only **ONE** page can be active at any given time. When you start a new page, the previous page is automatically ended.

```swift
// ✅ GOOD: One page at a time
let homePage = FS.page(withName: "Home", properties: nil)
homePage.start()
// ... user navigates ...
let productPage = FS.page(withName: "Product Detail", properties: ["productId": "123"])
productPage.start()  // "Home" ends automatically

// ❌ BAD: Don't try to maintain multiple active pages
// Starting a new page always ends the previous page
```

### Page Lifecycle Best Practices

1. **Start pages in lifecycle methods**: Use `viewDidAppear()` (UIKit) or `.onAppear` (SwiftUI)
2. **Use consistent pageNames**: Keep pageName values static (e.g., "Product Detail", "Checkout") and put dynamic data in properties
3. **Store page references**: Keep a reference to the `FSPage` object if you need to update properties or explicitly end the page
4. **Update properties as needed**: Call `updateProperties(:)` on the page object when page state changes
5. **Let navigation handle endings**: Rely on implicit page endings when users navigate to new screens
6. **One page per screen**: Each distinct screen/view should have its own page

---

## API Reference

```swift
import FullStory

// Create a page object
class func page(withName pageName: String,
                properties: [String: Any]?) -> FSPage
```

```objc
// Objective-C
@import FullStory;

+ (id<FSPage>)pageWithName:(NSString *)pageName
                properties:(NSDictionary<NSString *, id> * _Nullable)properties;
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pageName` | String/NSString | Yes | Static name for the page (e.g., "Product Detail"). Limited to 1,000 unique values. |
| `properties` | [String: Any]?/NSDictionary? | No | Key-value pairs describing the page context. Max 50 unique properties per page, 500 unique properties across all pages. |

### FSPage Protocol Methods

| Method | Description |
|--------|-------------|
| `start()` | Signals the start of a page view. Only one page can be active at a time. |
| `updateProperties(_: [String: Any])` | Updates the properties of an active page. |
| `end()` | Explicitly ends the page view. Pages also end implicitly when a new page starts. |

---

## Implementation Examples

### ✅ GOOD: Screen Appearance Tracking

```swift
// GOOD: Set page properties on screen appearance
class ProductDetailViewController: UIViewController {
    var product: Product!
    var currentPage: FSPage?

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)

        currentPage = FS.page(withName: "Product Detail", properties: [
            "productId": product.id,
            "productName": product.name,
            "category": product.category,
            "price": product.price,
            "inStock": product.inStock,
            "brand": product.brand
        ])
        currentPage?.start()
    }
}
```

### ✅ GOOD: Search Results Screen

```swift
// GOOD: Comprehensive search context
class SearchResultsViewController: UIViewController {
    var currentPage: FSPage?

    func setSearchPageProperties(results: SearchResults) {
        currentPage = FS.page(withName: "Search Results", properties: [
            // Search context
            "searchTerm": results.query,
            "searchType": results.type,

            // Results info
            "resultsCount": results.total,
            "hasResults": results.total > 0,

            // Filters
            "activeFilters": results.filters.keys.map { $0 },
            "filterCount": results.filters.count,

            // Sorting
            "sortBy": results.sortBy,
            "sortOrder": results.sortOrder,

            // Pagination
            "currentPage": results.page,
            "totalPages": results.totalPages
        ])
        currentPage?.start()
    }
}
```

### ✅ GOOD: Checkout Flow

```swift
// GOOD: Checkout with step tracking
class CheckoutPageProperties {
    var currentPage: FSPage?

    func setCartReviewStep(cart: Cart) {
        currentPage = FS.page(withName: "Checkout", properties: [
            "checkoutStep": 1,
            "checkoutStepName": "Cart Review",
            "cartId": cart.id,
            "cartValue": cart.subtotal,
            "cartItemCount": cart.items.count,
            "hasCoupon": cart.coupon != nil,
            "estimatedTotal": cart.total
        ])
        currentPage?.start()
    }

    func setShippingStep(cart: Cart, options: [ShippingOption]) {
        currentPage = FS.page(withName: "Checkout", properties: [
            "checkoutStep": 2,
            "checkoutStepName": "Shipping",
            "cartValue": cart.subtotal,
            "shippingOptionsCount": options.count
        ])
        currentPage?.start()
    }

    func setPaymentStep(cart: Cart, shipping: ShippingOption) {
        currentPage = FS.page(withName: "Checkout", properties: [
            "checkoutStep": 3,
            "checkoutStepName": "Payment",
            "cartValue": cart.subtotal,
            "shippingMethod": shipping.name,
            "shippingCost": shipping.price
        ])
        currentPage?.start()
    }

    func setConfirmationStep(order: Order) {
        currentPage = FS.page(withName: "Order Confirmation", properties: [
            "orderId": order.id,
            "orderTotal": order.total,
            "paymentMethod": order.paymentMethod,
            "shippingMethod": order.shippingMethod
        ])
        currentPage?.start()
    }
}
```

### ✅ GOOD: SwiftUI Integration

```swift
// GOOD: SwiftUI view with page properties
struct ProductDetailView: View {
    let product: Product
    @State private var currentPage: FSPage?

    var body: some View {
        ScrollView {
            ProductContent(product: product)
        }
        .onAppear {
            setPageProperties()
        }
    }

    private func setPageProperties() {
        currentPage = FS.page(withName: "Product Detail", properties: [
            "productId": product.id,
            "productName": product.name,
            "category": product.category,
            "price": product.price,
            "inStock": product.inStock
        ])
        currentPage?.start()
    }
}

// GOOD: Reusable view modifier
struct PagePropertiesModifier: ViewModifier {
    let pageName: String
    let properties: [String: Any]
    @State private var currentPage: FSPage?

    func body(content: Content) -> some View {
        content.onAppear {
            currentPage = FS.page(withName: pageName, properties: properties)
            currentPage?.start()
        }
    }
}

extension View {
    func pageProperties(_ pageName: String, properties: [String: Any] = [:]) -> some View {
        modifier(PagePropertiesModifier(pageName: pageName, properties: properties))
    }
}

// Usage
struct CategoryView: View {
    let category: Category

    var body: some View {
        ProductGrid(products: category.products)
            .pageProperties("Category", properties: [
                "categoryId": category.id,
                "categoryName": category.name,
                "productCount": category.products.count
            ])
    }
}
```

### ✅ GOOD: Dashboard with Dynamic State

```swift
// GOOD: Dashboard with view state
class DashboardViewController: UIViewController {
    var dashboardState: DashboardState!
    var currentPage: FSPage?

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        startPage()
    }

    func startPage() {
        currentPage = FS.page(withName: "Dashboard", properties: [
            "dashboardView": dashboardState.activeView,
            "dateRange": dashboardState.dateRange.label,
            "segmentFilter": dashboardState.segment,
            "widgetCount": dashboardState.widgets.count,
            "hasData": dashboardState.hasData
        ])
        currentPage?.start()
    }

    // Call when state changes
    func onStateChanged() {
        currentPage?.updateProperties([
            "dashboardView": dashboardState.activeView,
            "dateRange": dashboardState.dateRange.label,
            "segmentFilter": dashboardState.segment,
            "widgetCount": dashboardState.widgets.count,
            "hasData": dashboardState.hasData
        ])
    }
}
```

### ✅ GOOD: Updating Properties After Page Start

```swift
// GOOD: Start page on appear, update on user interaction
class FilterableProductListViewController: UIViewController {
    var category: Category!
    var activeFilters: [String] = []
    var currentPage: FSPage?

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)

        // Start the page
        currentPage = FS.page(withName: "Category", properties: [
            "categoryId": category.id,
            "categoryName": category.name,
            "filterCount": 0
        ])
        currentPage?.start()
    }

    func onFiltersChanged(filters: [String]) {
        activeFilters = filters

        // Update the page with new filter information
        currentPage?.updateProperties([
            "filterCount": filters.count,
            "activeFilters": filters
        ])
    }
}
```

---

## ❌ BAD Implementation Examples

```swift
// BAD: Dynamic pageName
let page = FS.page(withName: product.name, properties: nil)
page.start()
// Will exhaust 1,000 pageName limit!

// BAD: User data in page properties
let page = FS.page(withName: "Dashboard", properties: [
    "userId": user.id,      // Should be user property
    "userPlan": user.plan   // Should be user property
])
page.start()

// BAD: Missing pageName context
let page = FS.page(withName: "Screen", properties: [
    "category": "Electronics"
])
page.start()
// "Screen" is too generic

// BAD: Starting page before view appears
override func viewDidLoad() {
    super.viewDidLoad()
    let page = FS.page(withName: "Product Detail", properties: [...])
    page.start()
    // Too early! Use viewDidAppear instead
}

// BAD: Not storing page reference when updates are needed
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    let page = FS.page(withName: "Product Detail", properties: [...])
    page.start()
    // Can't update properties later without the reference!
}
```

---

## Common Patterns

### Recommended Page Categories

| App Type | Suggested pageNames |
|----------|---------------------|
| E-commerce | Home, Category, Product Detail, Search Results, Cart, Checkout, Order Confirmation |
| SaaS | Dashboard, Reports, Settings, Team, Billing, Integrations, Profile |
| Content | Home, Article, Category, Author, Search, Bookmarks |

### Property Categories by Page Type

| Page Type | Recommended Properties |
|-----------|----------------------|
| Product Detail | productId, productName, category, price, inStock |
| Search Results | searchTerm, resultsCount, activeFilters, sortBy |
| Checkout | checkoutStep, cartValue, itemCount, hasCoupon |
| Category | categoryId, categoryName, productCount |
| Dashboard | activeView, dateRange, selectedFilters |

---

## Reference Links

- **iOS Pages Documentation**: https://developer.fullstory.com/mobile/ios/pages/create-pages/
- **API Reference**: https://developer.fullstory.com/mobile/ios/api-reference/
