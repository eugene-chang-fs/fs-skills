---
name: fullstory-page-properties-flutter
version: v1
platforms:
  - flutter
sdks:
  - fullstory-flutter
description: Flutter implementation guide for Fullstory's Page Properties API. Includes API reference and code examples for Flutter (Dart).
parent_skill: fullstory-page-properties
related_skills:
  - fullstory-page-properties
  - fullstory-user-properties
  - fullstory-analytics-events
---

# Fullstory Page Properties — Flutter Implementation

> **Core Concepts**: See [SKILL.md](./SKILL.md) for pageName limits, property scoping, and best practices.
>
> **Other Platforms**: [iOS](./SKILL-IOS.md) | [Android](./SKILL-ANDROID.md) | [React Native](./SKILL-REACT-NATIVE.md)

---

## Quick Reference

| API | Method |
|-----|--------|
| Create Page | `FS.page(String pageName, {Map<String, Object?>? properties})` → `FSPage` |
| Start Page View | `FSPage.start({Map<String, Object?>? propertyUpdates})` |
| Update Properties | `FSPage.updateProperties(Map<String, Object?>)` |
| End Page View | `FSPage.end()` |
| Dispose Page | `FSPage.dispose()` |
| Navigator Observer | `FSNavigatorObserver({namePage?, initialProperties?, updateProperties?})` |

---

## Page Lifecycle Model

### Understanding the Page Lifecycle

The Page Properties API follows a specific lifecycle model:

#### 1. **Create a Page**
A page is created with `FS.page()` which returns an `FSPage` object. At minimum, you must provide:
- **pageName** (String, required): A descriptive name for the page/screen
- **properties** (Map, optional): Initial key-value attributes for the page

```dart
// Example: Create a page with initial properties
final page = FS.page('Product Detail', properties: {
  'productId': '12345',
  'category': 'Electronics',
});
```

**Note**: Creating a page does NOT start tracking the page view. You must call `start()` on the page object.

#### 2. **Start a Page View**
After creating a page, call `start()` to begin tracking the page view. This should typically happen in your widget's lifecycle:

| Pattern | Lifecycle Hook | Notes |
|---------|----------------|-------|
| StatefulWidget | `initState()` | Create page and call `start()` when widget initializes |
| Navigator Observer | `FSNavigatorObserver` | Automatic page tracking with Navigator routes |

**Example:**

```dart
// StatefulWidget
late FSPage _page;

@override
void initState() {
  super.initState();
  _page = FS.page('Product Detail', properties: {
    'productId': '12345',
    'category': 'Electronics',
  });
  _page.start();
}
```

**With property updates at start:**

```dart
// You can merge additional properties when starting
_page.start({'inStock': true, 'onSale': false});
```

**⚠️ Important**: Subsequent calls to `start()` on the same page object are treated as distinct page views. If you need to update properties during a page view, use `updateProperties()` instead.

#### 3. **Update Page Properties**
Once a page view is started, you can update its properties using `updateProperties()`:

```dart
// Example: Update properties as user interacts with the page
_page.updateProperties({
  'selectedSize': 'Large',
  'addedToCart': true,
});
```

**Important**: Unlike `start()` which merges properties, `updateProperties()` merges the new properties with existing ones. You don't need to resend all properties—only the ones that changed.

#### 4. **End a Page View**
You should explicitly end page views when appropriate:

```dart
// Explicitly end the page view
_page.end();
```

**When to end pages:**
- When navigating away from a screen (in `dispose()`)
- Before starting a new page view on the same page object
- When the user logs out or identity changes

**Example in StatefulWidget:**
```dart
@override
void dispose() {
  _page.end();
  _page.dispose();  // Release the page object
  super.dispose();
}
```

**⚠️ Session Identity Changes**: When user identity changes via `FS.anonymize()` or `FS.identify()`, a new session begins and the current page becomes undefined. You must call `start()` again to capture page data in the new session.

#### 5. **Dispose Page Objects**
When you're done with a page object (typically in `dispose()`), release it:

```dart
@override
void dispose() {
  _page.end();
  _page.dispose();  // Release the FSPage instance
  super.dispose();
}
```

#### **Page View Nesting and Constraints**
⚠️ **Critical**: Nested page views are **not supported**. Only one page view should be active per screen at any time.

```dart
// ✅ GOOD: One page view per screen
late FSPage _page;

@override
void initState() {
  super.initState();
  _page = FS.page('Product Detail', properties: {'productId': '123'});
  _page.start();
}

@override
void dispose() {
  _page.end();
  _page.dispose();
  super.dispose();
}

// ❌ BAD: Don't call start() multiple times without end() in between
_page.start();
// ... later, without calling end() ...
_page.start();  // This creates a new page view - previous one should be ended first
```

### Page Lifecycle Best Practices

1. **Create and start pages in lifecycle methods**: Use `initState()` to create the page and call `start()`
2. **End and dispose pages in cleanup**: Call `end()` and `dispose()` in the widget's `dispose()` method
3. **Use consistent pageNames**: Keep pageName values static (e.g., "Product Detail", "Checkout") and put dynamic data in properties
4. **Update properties during page view**: Use `updateProperties()` to modify properties while the page view is active
5. **Don't call start() multiple times**: Subsequent `start()` calls create new page views—use `updateProperties()` instead
6. **Handle session changes**: After `FS.anonymize()` or `FS.identify()`, call `start()` again to capture page data in the new session
7. **One page per screen**: Each distinct screen/view should have its own FSPage object
8. **Consider FSNavigatorObserver**: For Navigator-based routing, use the built-in observer for automatic page tracking

---

## API Reference

```dart
import 'package:fullstory_flutter/fs.dart';

// Create a page
FSPage FS.page(String pageName, {Map<String, Object?>? properties});

// FSPage methods
class FSPage {
  // Start a page view (optionally merge additional properties)
  void start({Map<String, Object?>? propertyUpdates});

  // Update properties during the page view
  void updateProperties(Map<String, Object?>);

  // End the page view
  void end();

  // Release the page object
  void dispose();
}
```

### FS.page() Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pageName` | String | Yes | Static name for the page (e.g., "Product Detail"). Max 1,000 unique values. |
| `properties` | Map<String, Object?>? | No | Initial key-value pairs describing the page context. Max 50 per page, 500 total. |

### FSPage Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `start()` | `propertyUpdates` (optional Map) | Starts the page view. Property updates merge with existing properties. |
| `updateProperties()` | `properties` (required Map) | Updates page properties during the active page view. Merges with existing. |
| `end()` | None | Ends the current page view. |
| `dispose()` | None | Releases the FSPage instance. Call in widget's `dispose()`. |

---

## Implementation Examples

### ✅ GOOD: Screen Appearance Tracking

```dart
// GOOD: Create page and start tracking on screen init
class ProductDetailScreen extends StatefulWidget {
  final Product product;

  const ProductDetailScreen({required this.product});

  @override
  State<ProductDetailScreen> createState() => _ProductDetailScreenState();
}

class _ProductDetailScreenState extends State<ProductDetailScreen> {
  late FSPage _page;

  @override
  void initState() {
    super.initState();
    _page = FS.page('Product Detail', properties: {
      'productId': widget.product.id,
      'productName': widget.product.name,
      'category': widget.product.category,
      'price': widget.product.price,
      'inStock': widget.product.inStock,
      'brand': widget.product.brand,
    });
    _page.start();
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: ProductContent(product: widget.product),
    );
  }
}
```

### ✅ GOOD: Search Results Screen

```dart
// GOOD: Comprehensive search context
class SearchResultsScreen extends StatefulWidget {
  final SearchResults results;

  const SearchResultsScreen({required this.results});

  @override
  State<SearchResultsScreen> createState() => _SearchResultsScreenState();
}

class _SearchResultsScreenState extends State<SearchResultsScreen> {
  late FSPage _page;

  @override
  void initState() {
    super.initState();
    _page = FS.page('Search Results', properties: {
      // Search context
      'searchTerm': widget.results.query,
      'searchType': widget.results.type,

      // Results info
      'resultsCount': widget.results.total,
      'hasResults': widget.results.total > 0,

      // Filters
      'activeFilters': widget.results.filters.keys.toList(),
      'filterCount': widget.results.filters.length,

      // Sorting
      'sortBy': widget.results.sortBy,
      'sortOrder': widget.results.sortOrder,

      // Pagination
      'currentPage': widget.results.page,
      'totalPages': widget.results.totalPages,
    });
    _page.start();
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SearchResultsList(results: widget.results),
    );
  }
}
```

### ✅ GOOD: Checkout Flow with Multi-Step Updates

```dart
// GOOD: Checkout with step tracking using updateProperties
class CheckoutScreen extends StatefulWidget {
  final Cart cart;

  const CheckoutScreen({required this.cart});

  @override
  State<CheckoutScreen> createState() => _CheckoutScreenState();
}

class _CheckoutScreenState extends State<CheckoutScreen> {
  late FSPage _page;
  int _currentStep = 1;

  @override
  void initState() {
    super.initState();
    _page = FS.page('Checkout', properties: {
      'checkoutStep': 1,
      'checkoutStepName': 'Cart Review',
      'cartId': widget.cart.id,
      'cartValue': widget.cart.subtotal,
      'cartItemCount': widget.cart.items.length,
      'hasCoupon': widget.cart.coupon != null,
      'estimatedTotal': widget.cart.total,
    });
    _page.start();
  }

  void _moveToShippingStep(List<ShippingOption> options) {
    setState(() => _currentStep = 2);
    _page.updateProperties({
      'checkoutStep': 2,
      'checkoutStepName': 'Shipping',
      'shippingOptionsCount': options.length,
    });
  }

  void _moveToPaymentStep(ShippingOption shipping) {
    setState(() => _currentStep = 3);
    _page.updateProperties({
      'checkoutStep': 3,
      'checkoutStepName': 'Payment',
      'shippingMethod': shipping.name,
      'shippingCost': shipping.price,
    });
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: CheckoutStepper(
        currentStep: _currentStep,
        onShippingStep: _moveToShippingStep,
        onPaymentStep: _moveToPaymentStep,
      ),
    );
  }
}

// GOOD: Order Confirmation as separate page
class OrderConfirmationScreen extends StatefulWidget {
  final Order order;

  const OrderConfirmationScreen({required this.order});

  @override
  State<OrderConfirmationScreen> createState() => _OrderConfirmationScreenState();
}

class _OrderConfirmationScreenState extends State<OrderConfirmationScreen> {
  late FSPage _page;

  @override
  void initState() {
    super.initState();
    _page = FS.page('Order Confirmation', properties: {
      'orderId': widget.order.id,
      'orderTotal': widget.order.total,
      'paymentMethod': widget.order.paymentMethod,
      'shippingMethod': widget.order.shippingMethod,
    });
    _page.start();
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: OrderDetails(order: widget.order),
    );
  }
}
```

### ✅ GOOD: FSNavigatorObserver Integration

```dart
// GOOD: Using built-in FSNavigatorObserver for automatic page tracking
import 'package:fullstory_flutter/fs_navigator_observer.dart';

// Basic usage with named routes (no configuration needed)
MaterialApp(
  navigatorObservers: [FSNavigatorObserver()],
  routes: {
    '/home': (context) => HomeScreen(),
    '/product': (context) => ProductDetailScreen(),
    '/checkout': (context) => CheckoutScreen(),
  },
);
```

**Why this is good:**
- ✅ Automatically tracks page views for named routes
- ✅ No manual page creation/disposal needed
- ✅ Works seamlessly with Flutter's Navigator

### ✅ GOOD: FSNavigatorObserver with Custom Configuration

```dart
// GOOD: Custom page names and properties extraction
MaterialApp(
  navigatorObservers: [
    FSNavigatorObserver(
      // Custom page name from route
      namePage: (route) {
        final name = route.settings.name;
        if (name == '/product') return 'Product Detail';
        if (name == '/category') return 'Category';
        return name ?? 'Unknown';
      },

      // Initial properties when page first loads
      initialProperties: (route) {
        if (route.settings.name == '/product') {
          final product = route.settings.arguments as Product?;
          return {
            'productId': product?.id,
            'productName': product?.name,
            'category': product?.category,
          };
        }
        return null;
      },

      // Property updates on subsequent visits
      updateProperties: (route) {
        if (route.settings.name == '/product') {
          final product = route.settings.arguments as Product?;
          return {'lastViewed': DateTime.now().toIso8601String()};
        }
        return null;
      },
    ),
  ],
  routes: {
    '/product': (context) => ProductDetailScreen(),
    '/category': (context) => CategoryScreen(),
  },
);
```

**Why this is good:**
- ✅ Customizes page names for better clarity
- ✅ Extracts properties from route arguments
- ✅ Handles both initial properties and updates
- ✅ Keeps page tracking logic centralized

### ✅ GOOD: Riverpod Integration (Manual Tracking)

```dart
// GOOD: Using Riverpod for centralized page management
// Note: For most cases, FSNavigatorObserver is simpler. Use this pattern
// when you need fine-grained control over page lifecycle.

class ProductDetailScreen extends ConsumerStatefulWidget {
  final Product product;
  const ProductDetailScreen({required this.product});

  @override
  ConsumerState<ProductDetailScreen> createState() => _ProductDetailScreenState();
}

class _ProductDetailScreenState extends ConsumerState<ProductDetailScreen> {
  late FSPage _page;

  @override
  void initState() {
    super.initState();
    _page = FS.page('Product Detail', properties: {
      'productId': widget.product.id,
      'productName': widget.product.name,
      'category': widget.product.category,
      'price': widget.product.price,
    });
    _page.start();
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: ProductContent(product: widget.product),
    );
  }
}
```

**Why this is good:**
- ✅ Manages page lifecycle properly
- ✅ Creates page in `initState()`
- ✅ Cleans up in `dispose()`
- ✅ Works with Riverpod's widget lifecycle

### ✅ GOOD: Updating Properties After Page Start

```dart
// GOOD: Start page on init, update on user interaction
class FilterableProductListScreen extends StatefulWidget {
  final Category category;
  const FilterableProductListScreen({required this.category});

  @override
  State<FilterableProductListScreen> createState() => _FilterableProductListScreenState();
}

class _FilterableProductListScreenState extends State<FilterableProductListScreen> {
  late FSPage _page;
  List<String> activeFilters = [];

  @override
  void initState() {
    super.initState();

    // Create and start the page
    _page = FS.page('Category', properties: {
      'categoryId': widget.category.id,
      'categoryName': widget.category.name,
      'filterCount': 0,
    });
    _page.start();
  }

  void onFiltersChanged(List<String> filters) {
    setState(() {
      activeFilters = filters;
    });

    // Update properties without restarting the page view
    _page.updateProperties({
      'filterCount': filters.length,
      'activeFilters': filters,
    });
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: ProductGrid(
        products: widget.category.products,
        onFiltersChanged: onFiltersChanged,
      ),
    );
  }
}
```

**Why this is good:**
- ✅ Uses `updateProperties()` instead of recreating the page
- ✅ Only updates changed properties (filterCount, activeFilters)
- ✅ Properly disposes of the page
- ✅ Maintains page view continuity

---

## ❌ BAD Implementation Examples

### ❌ BAD: Dynamic pageName

```dart
// BAD: Using dynamic values as pageName
final page = FS.page(product.name);  // DON'T DO THIS!
page.start();
// Will exhaust 1,000 pageName limit!
```

**CORRECTED VERSION:**
```dart
// GOOD: Static pageName, dynamic values in properties
final page = FS.page('Product Detail', properties: {
  'productName': product.name,
  'productId': product.id,
});
page.start();
```

---

### ❌ BAD: User Data in Page Properties

```dart
// BAD: User identity data belongs in user properties, not page properties
final page = FS.page('Dashboard', properties: {
  'userId': user.id,      // Should be user property
  'userPlan': user.plan,  // Should be user property
});
page.start();
```

**CORRECTED VERSION:**
```dart
// GOOD: Separate user properties from page properties
FS.setUserVars({
  'userId': user.id,
  'plan': user.plan,
});

final page = FS.page('Dashboard', properties: {
  'dashboardView': 'analytics',
  'dateRange': 'last_30_days',
});
page.start();
```

---

### ❌ BAD: Generic pageName

```dart
// BAD: Too generic, not descriptive
final page = FS.page('Screen', properties: {
  'category': 'Electronics',
});
page.start();
```

**CORRECTED VERSION:**
```dart
// GOOD: Descriptive pageName
final page = FS.page('Category', properties: {
  'categoryName': 'Electronics',
  'categoryId': 'elec-001',
});
page.start();
```

---

### ❌ BAD: Creating Page in build()

```dart
// BAD: Creating/starting page in build method
@override
Widget build(BuildContext context) {
  final page = FS.page('Product Detail', properties: {...});
  page.start();  // This fires on EVERY rebuild!
  return Scaffold(...);
}
```

**CORRECTED VERSION:**
```dart
// GOOD: Create and start page in initState()
late FSPage _page;

@override
void initState() {
  super.initState();
  _page = FS.page('Product Detail', properties: {...});
  _page.start();
}

@override
void dispose() {
  _page.end();
  _page.dispose();
  super.dispose();
}

@override
Widget build(BuildContext context) {
  return Scaffold(...);
}
```

---

### ❌ BAD: Not Disposing Page

```dart
// BAD: Creating page but never disposing
class MyScreen extends StatefulWidget {
  @override
  State<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends State<MyScreen> {
  late FSPage _page;

  @override
  void initState() {
    super.initState();
    _page = FS.page('My Screen');
    _page.start();
  }
  // Missing dispose()!
}
```

**CORRECTED VERSION:**
```dart
// GOOD: Always dispose pages
class MyScreen extends StatefulWidget {
  @override
  State<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends State<MyScreen> {
  late FSPage _page;

  @override
  void initState() {
    super.initState();
    _page = FS.page('My Screen');
    _page.start();
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();  // Always dispose!
    super.dispose();
  }
}
```

---

### ❌ BAD: Calling start() Multiple Times Without end()

```dart
// BAD: Multiple start() calls without end() in between
late FSPage _page;

@override
void initState() {
  super.initState();
  _page = FS.page('My Screen');
  _page.start();
}

void onDataRefresh() {
  _page.start();  // BAD: Creates new page view without ending previous one!
}
```

**CORRECTED VERSION:**
```dart
// GOOD: Use updateProperties() to modify existing page view
late FSPage _page;

@override
void initState() {
  super.initState();
  _page = FS.page('My Screen');
  _page.start();
}

void onDataRefresh() {
  _page.updateProperties({  // GOOD: Update properties instead
    'lastRefreshed': DateTime.now().toIso8601String(),
  });
}
```

---

## Common Patterns

### Recommended Approach: Use FSNavigatorObserver

For most Flutter apps, **FSNavigatorObserver is the recommended approach** for automatic page tracking:

```dart
// RECOMMENDED: Automatic page tracking with Navigator
MaterialApp(
  navigatorObservers: [
    FSNavigatorObserver(
      namePage: (route) {
        // Map route names to page names
        final name = route.settings.name;
        if (name == '/product') return 'Product Detail';
        if (name == '/search') return 'Search Results';
        if (name == '/checkout') return 'Checkout';
        return name ?? 'Unknown';
      },
      initialProperties: (route) {
        // Extract initial properties from route arguments
        if (route.settings.name == '/product') {
          final product = route.settings.arguments as Product?;
          return {
            'productId': product?.id,
            'productName': product?.name,
            'category': product?.category,
          };
        }
        return null;
      },
    ),
  ],
  routes: {
    '/home': (context) => HomeScreen(),
    '/product': (context) => ProductDetailScreen(),
    '/search': (context) => SearchResultsScreen(),
    '/checkout': (context) => CheckoutScreen(),
  },
);
```

**Why this is recommended:**
- ✅ No manual page lifecycle management needed
- ✅ Automatically handles page creation, start, end, and disposal
- ✅ Works seamlessly with Navigator-based routing
- ✅ Centralized configuration for all pages
- ✅ Less error-prone than manual tracking

### Manual Tracking (When FSNavigatorObserver Doesn't Fit)

Use manual page tracking when:
- Not using Navigator (e.g., custom routing, state management routing)
- Need fine-grained control over page lifecycle
- Need to update properties based on widget state changes

```dart
// Manual page tracking pattern
class MyScreen extends StatefulWidget {
  @override
  State<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends State<MyScreen> {
  late FSPage _page;

  @override
  void initState() {
    super.initState();
    _page = FS.page('My Screen', properties: {...});
    _page.start();
  }

  void onUserAction() {
    _page.updateProperties({...});
  }

  @override
  void dispose() {
    _page.end();
    _page.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(...);
}
```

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

---

## FSNavigatorObserver Best Practices

### Use Consistent Page Names

```dart
// GOOD: Static page names
FSNavigatorObserver(
  namePage: (route) {
    if (route.settings.name == '/product') return 'Product Detail';
    if (route.settings.name == '/merchant/123') return 'Merchant';  // Static!
    return route.settings.name ?? 'Unknown';
  },
)
```

### Extract Dynamic Data to Properties

```dart
// GOOD: Put variable data in properties, not page names
FSNavigatorObserver(
  namePage: (route) => 'Merchant',  // Static name
  initialProperties: (route) {
    // Extract merchant ID from route
    final merchantId = _extractMerchantId(route);
    return {'merchantId': merchantId, 'merchantName': 'Acme Corp'};
  },
)
```

### Respect Property Limits

- **Max 50 unique properties per page** (excluding pageName)
- **Max 500 unique properties across all pages**
- **Max 1,000 unique pageName values**

### Handle Null Route Names

```dart
// GOOD: Handle routes without names
FSNavigatorObserver(
  namePage: (route) {
    final name = route.settings.name;
    if (name == null) return 'Unknown Screen';
    // ... your mapping logic
    return name;
  },
)
```

---

## Reference Links

- **Create Pages**: https://developer.fullstory.com/mobile/flutter/pages/create-pages/
- **Start Page**: https://developer.fullstory.com/mobile/flutter/pages/start-page/
- **FSNavigatorObserver**: https://developer.fullstory.com/mobile/flutter/pages/observer/
- **API Reference**: https://pub.dev/documentation/fullstory_flutter/latest/
