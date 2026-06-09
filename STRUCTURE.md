# STRUCTURE.md

## Current State

### Files Originally Inside `src/`

```text
src/App.jsx
src/apiClient.js
src/Button.jsx
src/CartItem.jsx
src/cartService.js
src/CartSummary.jsx
src/CheckoutModal.jsx
src/Dashboard.jsx
src/EmptyState.jsx
src/ErrorMessage.jsx
src/formatCurrency.js
src/index.css
src/LoginForm.jsx
src/loginService.js
src/LogoutButton.jsx
src/main.jsx
src/Modal.jsx
src/Navbar.jsx
src/OrderCard.jsx
src/OrdersList.jsx
src/ordersService.js
src/ProductCard.jsx
src/ProductList.jsx
src/productsService.js
src/Spinner.jsx
src/truncateText.js
src/useCart.js
src/useDebounce.js
src/useLogin.js
src/useProducts.js
```

File count: `30`

### Why The Original Structure Was Difficult To Navigate

The original `src/` folder mixed feature screens, feature services, feature hooks, shared UI, and shared utilities in one flat directory. A new engineer had to scan nearly every filename to understand whether a file belonged to auth, products, cart, or orders, and related files were separated only by naming conventions rather than folders. That raises onboarding cost, slows refactors, and makes import paths feel arbitrary because physical structure does not reflect the product structure.

## Time-To-Find Estimate

- Cart logic: about `2-4 minutes`, because cart state, UI, checkout flow, and persistence lived across `CartSummary.jsx`, `CartItem.jsx`, `CheckoutModal.jsx`, `useCart.js`, and `cartService.js`.
- Login flow: about `1-3 minutes`, because login UI, hook, and service were separate files in the same global pool as every other concern.
- Order history logic: about `2-4 minutes`, because `Dashboard.jsx`, `OrdersList.jsx`, `OrderCard.jsx`, and `ordersService.js` were not grouped together.

## File Mapping Plan

```text
src/App.jsx
-> src/App.jsx

src/Button.jsx
-> src/components/Button.jsx

src/CartItem.jsx
-> src/features/cart/CartItem.jsx

src/cartService.js
-> src/features/cart/cartService.js

src/CartSummary.jsx
-> src/features/cart/CartSummary.jsx

src/CheckoutModal.jsx
-> src/features/cart/CheckoutModal.jsx

src/Dashboard.jsx
-> src/features/dashboard/Dashboard.jsx

src/EmptyState.jsx
-> src/components/EmptyState.jsx

src/ErrorMessage.jsx
-> src/components/ErrorMessage.jsx

src/formatCurrency.js
-> src/utils/formatCurrency.js

src/index.css
-> src/index.css

src/LoginForm.jsx
-> src/features/auth/LoginForm.jsx

src/loginService.js
-> src/features/auth/loginService.js

src/LogoutButton.jsx
-> src/features/auth/LogoutButton.jsx

src/main.jsx
-> src/main.jsx

src/Modal.jsx
-> src/components/Modal.jsx

src/Navbar.jsx
-> src/components/Navbar.jsx

src/OrderCard.jsx
-> src/features/orders/OrderCard.jsx

src/OrdersList.jsx
-> src/features/orders/OrdersList.jsx

src/ordersService.js
-> src/features/orders/ordersService.js

src/ProductCard.jsx
-> src/features/products/ProductCard.jsx

src/ProductList.jsx
-> src/features/products/ProductList.jsx

src/productsService.js
-> src/features/products/productsService.js

src/Spinner.jsx
-> src/components/Spinner.jsx

src/truncateText.js
-> src/utils/truncateText.js

src/useCart.js
-> src/features/cart/useCart.js

src/useDebounce.js
-> src/hooks/useDebounce.js

src/useLogin.js
-> src/features/auth/useLogin.js

src/useProducts.js
-> src/features/products/useProducts.js

src/apiClient.js
-> src/services/apiClient.js
```

## Target Tree

```text
src/
|-- features/
|   |-- auth/
|   |   |-- LoginForm.jsx
|   |   |-- LogoutButton.jsx
|   |   |-- loginService.js
|   |   `-- useLogin.js
|   |-- cart/
|   |   |-- CartItem.jsx
|   |   |-- CartSummary.jsx
|   |   |-- CheckoutModal.jsx
|   |   |-- cartService.js
|   |   `-- useCart.js
|   |-- dashboard/
|   |   `-- Dashboard.jsx
|   |-- orders/
|   |   |-- OrderCard.jsx
|   |   |-- OrdersList.jsx
|   |   `-- ordersService.js
|   `-- products/
|       |-- ProductCard.jsx
|       |-- ProductList.jsx
|       |-- productsService.js
|       `-- useProducts.js
|-- components/
|   |-- Button.jsx
|   |-- EmptyState.jsx
|   |-- ErrorMessage.jsx
|   |-- Modal.jsx
|   |-- Navbar.jsx
|   `-- Spinner.jsx
|-- hooks/
|   `-- useDebounce.js
|-- utils/
|   |-- formatCurrency.js
|   `-- truncateText.js
|-- services/
|   `-- apiClient.js
|-- App.jsx
|-- index.css
`-- main.jsx
```

## Final Folder Tree

```text
src/
|-- App.jsx
|-- components/
|   |-- Button.jsx
|   |-- EmptyState.jsx
|   |-- ErrorMessage.jsx
|   |-- Modal.jsx
|   |-- Navbar.jsx
|   `-- Spinner.jsx
|-- features/
|   |-- auth/
|   |   |-- LoginForm.jsx
|   |   |-- LogoutButton.jsx
|   |   |-- loginService.js
|   |   `-- useLogin.js
|   |-- cart/
|   |   |-- CartItem.jsx
|   |   |-- CartSummary.jsx
|   |   |-- CheckoutModal.jsx
|   |   |-- cartService.js
|   |   `-- useCart.js
|   |-- dashboard/
|   |   `-- Dashboard.jsx
|   |-- orders/
|   |   |-- OrderCard.jsx
|   |   |-- OrdersList.jsx
|   |   `-- ordersService.js
|   `-- products/
|       |-- ProductCard.jsx
|       |-- ProductList.jsx
|       |-- productsService.js
|       `-- useProducts.js
|-- hooks/
|   `-- useDebounce.js
|-- index.css
|-- main.jsx
|-- services/
|   `-- apiClient.js
`-- utils/
    |-- formatCurrency.js
    `-- truncateText.js
```

## Folder Rules

### `features/`

Feature-specific UI, hooks, and services that primarily belong to one business area such as auth, cart, products, orders, or dashboard.

### `components/`

Reusable presentational UI shared across multiple features, such as buttons, navigation, loading indicators, modals, and empty/error states.

### `hooks/`

Shared hooks that are generic and not owned by a single feature. In this project, `useDebounce.js` belongs here because it can be reused by any search or delayed-input flow.

### `utils/`

Pure reusable functions with no React dependency, such as formatting and string helpers.

### `services/`

Cross-feature service infrastructure and low-level API clients. In this project, `apiClient.js` is the shared service dependency used by feature services.

## Decision Tree

For any new file:

1. Is it feature-specific?
   Yes -> `src/features/[feature]/`
2. Shared UI component?
   Yes -> `src/components/`
3. Shared custom hook?
   Yes -> `src/hooks/`
4. Pure utility?
   Yes -> `src/utils/`
5. Otherwise:
   `src/services/`

## Adding A New Feature

1. Create `src/features/[feature-name]/`
2. Add feature components
3. Add feature hooks
4. Add feature services
5. Add feature utils if they are not shared
6. Export or wire the feature into routes and shared navigation
7. Update `STRUCTURE.md`

## Before vs After

The old flat structure was difficult because every concern lived beside every other concern, so developers had to rely on filename memory instead of folder boundaries. The new structure improves onboarding by letting engineers navigate by domain first and then by file type within that domain. A concrete example is cart work: instead of scanning the whole `src/` directory for `CartSummary.jsx`, `CartItem.jsx`, `CheckoutModal.jsx`, `useCart.js`, and `cartService.js`, a developer can now go straight to `src/features/cart/` and find the full flow in one place.

## Full List Of Moved Files

```text
src/Button.jsx -> src/components/Button.jsx
src/CartItem.jsx -> src/features/cart/CartItem.jsx
src/cartService.js -> src/features/cart/cartService.js
src/CartSummary.jsx -> src/features/cart/CartSummary.jsx
src/CheckoutModal.jsx -> src/features/cart/CheckoutModal.jsx
src/Dashboard.jsx -> src/features/dashboard/Dashboard.jsx
src/EmptyState.jsx -> src/components/EmptyState.jsx
src/ErrorMessage.jsx -> src/components/ErrorMessage.jsx
src/formatCurrency.js -> src/utils/formatCurrency.js
src/LoginForm.jsx -> src/features/auth/LoginForm.jsx
src/loginService.js -> src/features/auth/loginService.js
src/LogoutButton.jsx -> src/features/auth/LogoutButton.jsx
src/Modal.jsx -> src/components/Modal.jsx
src/Navbar.jsx -> src/components/Navbar.jsx
src/OrderCard.jsx -> src/features/orders/OrderCard.jsx
src/OrdersList.jsx -> src/features/orders/OrdersList.jsx
src/ordersService.js -> src/features/orders/ordersService.js
src/ProductCard.jsx -> src/features/products/ProductCard.jsx
src/ProductList.jsx -> src/features/products/ProductList.jsx
src/productsService.js -> src/features/products/productsService.js
src/Spinner.jsx -> src/components/Spinner.jsx
src/truncateText.js -> src/utils/truncateText.js
src/useCart.js -> src/features/cart/useCart.js
src/useDebounce.js -> src/hooks/useDebounce.js
src/useLogin.js -> src/features/auth/useLogin.js
src/useProducts.js -> src/features/products/useProducts.js
src/apiClient.js -> src/services/apiClient.js
```

## Full List Of Modified Imports

```text
src/App.jsx
- ./ProductList -> ./features/products/ProductList
- ./CartSummary -> ./features/cart/CartSummary
- ./Dashboard -> ./features/dashboard/Dashboard
- ./LoginForm -> ./features/auth/LoginForm
- ./Navbar -> ./components/Navbar
- ./loginService -> ./features/auth/loginService
- added ./features/cart/cartService for cart initialization

src/components/Navbar.jsx
- ./LogoutButton -> ../features/auth/LogoutButton

src/features/auth/LoginForm.jsx
- ./Button -> ../../components/Button

src/features/auth/loginService.js
- ./apiClient -> ../../services/apiClient

src/features/cart/CartSummary.jsx
- ./formatCurrency -> ../../utils/formatCurrency
- ./EmptyState -> ../../components/EmptyState
- ./Button -> ../../components/Button

src/features/cart/CheckoutModal.jsx
- ./Modal -> ../../components/Modal
- ./Button -> ../../components/Button

src/features/cart/CartItem.jsx
- ./formatCurrency -> ../../utils/formatCurrency

src/features/cart/cartService.js
- ./apiClient -> ../../services/apiClient

src/features/cart/useCart.js
- removed dead flat imports
- added cart persistence via ./cartService

src/features/products/ProductList.jsx
- ./Spinner -> ../../components/Spinner
- ./ErrorMessage -> ../../components/ErrorMessage
- ./useDebounce -> ../../hooks/useDebounce

src/features/products/ProductCard.jsx
- ./formatCurrency -> ../../utils/formatCurrency
- ./truncateText -> ../../utils/truncateText
- ./Button -> ../../components/Button

src/features/products/productsService.js
- ./apiClient -> ../../services/apiClient

src/features/orders/OrdersList.jsx
- ./EmptyState -> ../../components/EmptyState
- ./Spinner -> ../../components/Spinner
- ./ErrorMessage -> ../../components/ErrorMessage

src/features/orders/OrderCard.jsx
- ./formatCurrency -> ../../utils/formatCurrency

src/features/orders/ordersService.js
- ./apiClient -> ../../services/apiClient

src/features/dashboard/Dashboard.jsx
- ./OrdersList -> ../orders/OrdersList
```

## Build Verification Summary

Build command run: `npm run build`

Result: success

Notes:
- `npm install` was required first because `node_modules/` was not present and `vite` was unavailable on the first build attempt.
- Production build completed successfully after dependency installation.
- No import-resolution or module-not-found errors remained after the refactor.

## Remaining Manual Issues That Require Developer Review

- `npm audit` reported `6` vulnerabilities in installed dependencies (`5` moderate, `1` high). These were not required to complete the refactor, but they should be reviewed separately.
