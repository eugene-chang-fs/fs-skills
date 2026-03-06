---
name: fullstory-page-properties-react-native
version: v1
platforms:
  - react-native
sdks:
  - fullstory-react-native
description: React Native implementation guide for Fullstory's Page Properties API. Includes API reference and code examples for React Native.
parent_skill: fullstory-page-properties
related_skills:
  - fullstory-page-properties
  - fullstory-user-properties
  - fullstory-analytics-events
---

# Fullstory Page Properties — React Native Implementation

> **Core Concepts**: See [SKILL.md](./SKILL.md) for pageName limits, property scoping, and best practices.
>
> **Other Platforms**: [iOS](./SKILL-IOS.md) | [Android](./SKILL-ANDROID.md) | [Flutter](./SKILL-FLUTTER.md)

---

## Quick Reference

| API | Method |
|-----|--------|
| JavaScript | `FullStory.setPage(pageName: string, properties?: object)` |

---

## Page Lifecycle Model

### Understanding the Page Lifecycle

The Page Properties API follows a specific lifecycle model:

#### 1. **Define a Page**
A page is defined with `setPage()` call. At minimum, you must provide:
- **pageName** (string, required): A descriptive name for the page/screen
- **properties** (object, optional): Initial key-value attributes for the page

```javascript
// Example: Start a page with initial properties
FullStory.setPage('Product Detail', {
  productId: '12345',
  category: 'Electronics',
});
```

#### 2. **Tie to View Lifecycle**
Pages should be started when the screen gains focus. Use React Navigation hooks:

| Hook | When to Use | Notes |
|------|-------------|-------|
| `useFocusEffect` | Screen focus/blur | Recommended for React Navigation |
| `useEffect` | Component mount | Alternative for simple cases |

**Example:**

```jsx
import { useFocusEffect } from '@react-navigation/native';
import { useCallback } from 'react';

function ProductDetailScreen({ route }) {
  const { product } = route.params;

  useFocusEffect(
    useCallback(() => {
      FullStory.setPage('Product Detail', {
        productId: product.id,
        category: product.category,
      });
    }, [product])
  );

  return <ProductContent product={product} />;
}
```

#### 3. **Update Page Properties**
Once a page is started, you can update its properties by calling `setPage()` again with the **same pageName** but different properties:

```javascript
// Example: Update properties as user interacts with the page
FullStory.setPage('Product Detail', {
  productId: '12345',
  category: 'Electronics',
  selectedSize: 'Large',    // New property
  addedToCart: true,       // New property
});
```

**Important**: Calling `setPage()` with the same pageName **replaces** all properties, so include all properties you want to maintain.

#### 4. **End a Page**
Pages are ended in two ways:

**Implicit Ending (Recommended)**: A page automatically ends when you start a new page with a different pageName:
```javascript
// Current page: "Product Detail"
FullStory.setPage('Product Detail', { productId: '12345' });

// Starting a new page implicitly ends "Product Detail"
FullStory.setPage('Shopping Cart', { itemCount: 2 });
```

**Explicit Ending**: Not typically needed in React Native; rely on implicit ending through navigation.

#### **Single Active Page Constraint**
⚠️ **Critical**: Only **ONE** page can be active at any given time. When you start a new page, the previous page is automatically ended.

```javascript
// ✅ GOOD: One page at a time
FullStory.setPage('Home', {});
// ... user navigates ...
FullStory.setPage('Product Detail', { productId: '123' });  // "Home" ends

// ❌ BAD: Don't try to maintain multiple active pages
// Calling setPage() always ends the previous page
```

### Page Lifecycle Best Practices

1. **Start pages in focus hooks**: Use `useFocusEffect` from React Navigation
2. **Use consistent pageNames**: Keep pageName values static (e.g., "Product Detail", "Checkout") and put dynamic data in properties
3. **Update properties as needed**: Call `setPage()` with the same pageName to update properties when page state changes
4. **Let navigation handle endings**: Rely on implicit page endings when users navigate to new screens
5. **One page per screen**: Each distinct screen should have its own page

---

## API Reference

```javascript
import FullStory from '@fullstory/react-native';

// Set page properties
FullStory.setPage(pageName: string, properties?: object);
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pageName` | string | Yes | Static name for the page (e.g., "Product Detail") |
| `properties` | object | No | Key-value pairs describing the page context |

---

## Implementation Examples

### ✅ GOOD: Screen Focus Tracking

```jsx
// GOOD: Set page properties on screen focus
import { useFocusEffect } from '@react-navigation/native';
import { useCallback } from 'react';
import FullStory from '@fullstory/react-native';

function ProductDetailScreen({ route }) {
  const { product } = route.params;

  useFocusEffect(
    useCallback(() => {
      FullStory.setPage('Product Detail', {
        productId: product.id,
        productName: product.name,
        category: product.category,
        price: product.price,
        inStock: product.inStock,
        brand: product.brand,
      });
    }, [product])
  );

  return <ProductContent product={product} />;
}
```

### ✅ GOOD: Search Results Screen

```javascript
// GOOD: Comprehensive search context
function setSearchPageProperties(results) {
  FullStory.setPage('Search Results', {
    // Search context
    searchTerm: results.query,
    searchType: results.type,

    // Results info
    resultsCount: results.total,
    hasResults: results.total > 0,

    // Filters
    activeFilters: Object.keys(results.filters),
    filterCount: Object.keys(results.filters).length,

    // Sorting
    sortBy: results.sortBy,
    sortOrder: results.sortOrder,

    // Pagination
    currentPage: results.page,
    totalPages: results.totalPages,
  });
}
```

### ✅ GOOD: Checkout Flow

```javascript
// GOOD: Checkout with step tracking
class CheckoutPageProperties {
  setCartReviewStep(cart) {
    FullStory.setPage('Checkout', {
      checkoutStep: 1,
      checkoutStepName: 'Cart Review',
      cartId: cart.id,
      cartValue: cart.subtotal,
      cartItemCount: cart.items.length,
      hasCoupon: !!cart.coupon,
      estimatedTotal: cart.total,
    });
  }

  setShippingStep(cart, options) {
    FullStory.setPage('Checkout', {
      checkoutStep: 2,
      checkoutStepName: 'Shipping',
      cartValue: cart.subtotal,
      shippingOptionsCount: options.length,
    });
  }

  setPaymentStep(cart, shipping) {
    FullStory.setPage('Checkout', {
      checkoutStep: 3,
      checkoutStepName: 'Payment',
      cartValue: cart.subtotal,
      shippingMethod: shipping.name,
      shippingCost: shipping.price,
    });
  }

  setConfirmationStep(order) {
    FullStory.setPage('Order Confirmation', {
      orderId: order.id,
      orderTotal: order.total,
      paymentMethod: order.paymentMethod,
      shippingMethod: order.shippingMethod,
    });
  }
}
```

### ✅ GOOD: Custom Hook

```jsx
// GOOD: Reusable hook for page properties
import { useEffect } from 'react';
import { useFocusEffect } from '@react-navigation/native';
import FullStory from '@fullstory/react-native';

export function usePageProperties(pageName, properties = {}, deps = []) {
  useFocusEffect(
    useCallback(() => {
      FullStory.setPage(pageName, properties);
    }, [pageName, ...deps])
  );
}

// Usage
function CategoryScreen({ route }) {
  const { category } = route.params;

  usePageProperties('Category', {
    categoryId: category.id,
    categoryName: category.name,
    productCount: category.products.length,
  }, [category.id]);

  return <ProductGrid products={category.products} />;
}
```

### ✅ GOOD: React Navigation Integration

```jsx
// GOOD: Navigation state listener for automatic page tracking
import { NavigationContainer } from '@react-navigation/native';
import FullStory from '@fullstory/react-native';

const pageConfigs = {
  ProductDetail: (params) => ({
    pageName: 'Product Detail',
    properties: {
      productId: params?.productId,
      productName: params?.productName,
    },
  }),
  Category: (params) => ({
    pageName: 'Category',
    properties: {
      categoryId: params?.categoryId,
    },
  }),
  Search: () => ({
    pageName: 'Search Results',
    properties: {},
  }),
  Checkout: (params) => ({
    pageName: 'Checkout',
    properties: {
      step: params?.step,
    },
  }),
};

function App() {
  const onStateChange = (state) => {
    const currentRoute = getCurrentRoute(state);
    if (!currentRoute) return;

    const config = pageConfigs[currentRoute.name];
    if (config) {
      const { pageName, properties } = config(currentRoute.params);
      FullStory.setPage(pageName, properties);
    }
  };

  return (
    <NavigationContainer onStateChange={onStateChange}>
      <AppNavigator />
    </NavigationContainer>
  );
}

function getCurrentRoute(state) {
  if (!state) return null;
  const route = state.routes[state.index];
  if (route.state) return getCurrentRoute(route.state);
  return route;
}
```

### ✅ GOOD: Dashboard with Dynamic State

```jsx
// GOOD: Dashboard with state updates
function DashboardScreen() {
  const [dashboardState, setDashboardState] = useState(initialState);

  // Set page properties on focus
  useFocusEffect(
    useCallback(() => {
      updatePageProperties(dashboardState);
    }, [])
  );

  // Update page properties when state changes
  useEffect(() => {
    updatePageProperties(dashboardState);
  }, [dashboardState.activeView, dashboardState.dateRange]);

  const updatePageProperties = (state) => {
    FullStory.setPage('Dashboard', {
      dashboardView: state.activeView,
      dateRange: state.dateRange.label,
      segmentFilter: state.segment,
      widgetCount: state.widgets.length,
      hasData: state.hasData,
    });
  };

  return <DashboardContent state={dashboardState} />;
}
```

### ✅ GOOD: Updating Properties After Page Start

```jsx
// GOOD: Start page on focus, update on user interaction
function FilterableProductListScreen({ route }) {
  const { category } = route.params;
  const [activeFilters, setActiveFilters] = useState([]);

  // Start the page
  useFocusEffect(
    useCallback(() => {
      FullStory.setPage('Category', {
        categoryId: category.id,
        categoryName: category.name,
        filterCount: 0,
      });
    }, [category])
  );

  const onFiltersChanged = (filters) => {
    setActiveFilters(filters);

    // Update the same page with new filter information
    FullStory.setPage('Category', {
      categoryId: category.id,
      categoryName: category.name,
      filterCount: filters.length,
      activeFilters: filters,
    });
  };

  return (
    <ProductGrid
      products={category.products}
      onFiltersChanged={onFiltersChanged}
    />
  );
}
```

---

## ❌ BAD Implementation Examples

```javascript
// BAD: Dynamic pageName
FullStory.setPage(product.name, {});
// Will exhaust 1,000 pageName limit!

// BAD: User data in page properties
FullStory.setPage('Dashboard', {
  userId: user.id,      // Should be user property
  userPlan: user.plan,  // Should be user property
});

// BAD: Setting on every render
function BadComponent({ product }) {
  // This fires on EVERY render!
  FullStory.setPage('Product Detail', { productId: product.id });

  return <View>...</View>;
}

// BAD: Missing pageName context
FullStory.setPage('Screen', {
  category: 'Electronics',
});
// "Screen" is too generic

// BAD: Using useEffect without dependencies
function BadScreen({ product }) {
  useEffect(() => {
    FullStory.setPage('Product Detail', { productId: product.id });
  }); // Missing dependency array - will run on every render!

  return <ProductContent product={product} />;
}
```

---

## Common Patterns

### Page Property Manager

Create a centralized service to standardize page property management:

```javascript
// PagePropertiesManager.js
import FullStory from '@fullstory/react-native';

class PagePropertiesManager {
  setProductDetailPage(product) {
    FullStory.setPage('Product Detail', {
      productId: product.id,
      productName: product.name,
      category: product.category,
      price: product.price,
      inStock: product.inStock,
    });
  }

  setSearchPage(results) {
    FullStory.setPage('Search Results', {
      searchTerm: results.query,
      resultsCount: results.total,
      hasResults: results.total > 0,
    });
  }

  updateCheckoutStep(step, stepName, cart) {
    FullStory.setPage('Checkout', {
      checkoutStep: step,
      checkoutStepName: stepName,
      cartValue: cart.subtotal,
      itemCount: cart.items.length,
    });
  }
}

export default new PagePropertiesManager();

// Usage
import PagePropertiesManager from './PagePropertiesManager';

function ProductDetailScreen({ route }) {
  const { product } = route.params;

  useFocusEffect(
    useCallback(() => {
      PagePropertiesManager.setProductDetailPage(product);
    }, [product])
  );

  return <ProductContent product={product} />;
}
```

### Context-Based Page Properties

```jsx
// PagePropertiesContext.js
import React, { createContext, useContext } from 'react';
import FullStory from '@fullstory/react-native';

const PagePropertiesContext = createContext();

export function PagePropertiesProvider({ children }) {
  const setProductDetailPage = (product) => {
    FullStory.setPage('Product Detail', {
      productId: product.id,
      productName: product.name,
      category: product.category,
    });
  };

  const setSearchPage = (results) => {
    FullStory.setPage('Search Results', {
      searchTerm: results.query,
      resultsCount: results.total,
    });
  };

  return (
    <PagePropertiesContext.Provider value={{ setProductDetailPage, setSearchPage }}>
      {children}
    </PagePropertiesContext.Provider>
  );
}

export function usePagePropertiesManager() {
  return useContext(PagePropertiesContext);
}

// Usage
function ProductDetailScreen({ route }) {
  const { product } = route.params;
  const { setProductDetailPage } = usePagePropertiesManager();

  useFocusEffect(
    useCallback(() => {
      setProductDetailPage(product);
    }, [product, setProductDetailPage])
  );

  return <ProductContent product={product} />;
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

## Reference Links

- **React Native Documentation**: https://developer.fullstory.com/mobile/react-native/capture-data/set-page-properties/
- **API Reference**: https://developer.fullstory.com/mobile/react-native/api-reference/
