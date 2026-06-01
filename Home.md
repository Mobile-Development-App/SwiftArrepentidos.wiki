# InventarIA — Sprint 4 

### Optimización A — NumberFormatter cacheado

| Métrica                                          | Antes      | Después | Mejora |
|--------------------------------------------------|------------|---------|--------|
| Tiempo en `currencyFormatted` y formatters       | ~28 ms     | 2 ms    | −93 %  |
| Tiempo en `Date.dayMonth.getter`                 | 114 ms     | 0 ms    | −100 % |
| Funciones formatter-related en call tree         | 40+        | 2       | −95 %  |
| Allocations de `CFNumberFormatter`               | 499        | <10     | −98 %  |
| Allocations de `NSNumberFormatter`               | 250        | <10     | −96 %  |
| **Total allocations de NumberFormatter (1 min)** | **749**    | **<20** | **−97 %** |

Medido con Instruments Time Profiler + Allocations en iPhone físico,
mismas duraciones, mismos flujos (scroll catálogo + search + dashboard).


# InventarIA — Sprint 2 / Architecture, Analytics & Features

## Members
- Juan Felipe Ledesma
- Santiago Orduz
- Ángel Peñaranda

## Index
1. Business Questions (BQs)
2. Analytics Pipeline (AP)
3. Architectural Design (AD)
4. Implemented Features (IF)
5. Design Patterns Summary
6. Quality Attribute Tactics
7. File / Module Mapping
8. Demo / Evidence Notes
9. Ethics / Limitations / Future Work

---

## 1. Business Questions (BQs)

InventarIA is a native iOS inventory application for small Colombian stores (*tiendas de barrio*, minimarkets, specialty retailers). The business questions below were derived from the Sprint 1 product vision and are answered by concrete views and endpoints in the current build. Each BQ is typed following the course's Type 1–4 taxonomy (descriptive, diagnostic, predictive, prescriptive).

| ID   | Business Question                                                                 | Type | Rationale                                                                                                             | Implemented View / Module / Endpoint |
|------|-----------------------------------------------------------------------------------|------|-----------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| BQ1  | What is the current state of my inventory right now?                              | T1   | Owners need an at-a-glance read of total SKUs, stock value, and critical states before opening the store.             | `HomeView` → `statsGrid` · `GET /analytics/dashboard` |
| BQ2  | Which products are running out and need to be restocked this week?                | T1 + T4 | Out-of-stock and low-stock events are the main driver of lost sales in small retail.                              | `RestockView` · `InventoryViewModel.restockNeeded` · `GET /products/low-stock` |
| BQ3  | How is my sales revenue evolving over the last 7 / 30 / 90 / 365 days?            | T1   | Used to confirm that marketing or pricing changes translate into actual revenue movement.                             | `AnalyticsView.salesTrendChart` · `GET /analytics/sales-trend?days=N` |
| BQ4  | Which product categories concentrate most of my stock value and volume?           | T2   | Drives category-level decisions (space allocation, supplier negotiation).                                              | `AnalyticsView.categoryDistributionChart` · derived in `AnalyticsViewModel.recomputeFromLocalProducts()` |
| BQ5  | Which categories have the worst stock health (low-stock / out-of-stock ratio)?    | T2   | Identifies structural supply chain problems, not just one-off stockouts.                                               | `AnalyticsView.stockLevelsChart` · `GET /analytics/stock-by-category` |
| BQ6  | Which products are close to expiration and must be sold or discounted first?      | T1 + T4 | Perishable stock (dairy, bakery, produce) represents direct financial loss if missed.                               | `RestockView.expiringSection` · `Product.isExpiringSoon` · `GET /products/expiring-soon` |
| BQ7  | Can I register a new product in seconds, without typing, while on the shop floor? | T1   | The target user does not sit in front of a desktop — product entry must be fast and mobile-native.                    | `ScanView` + `AIRecognitionService` + `OpenFoodFactsRepository` |
| BQ8  | What inventory incidents require my attention today?                              | T1   | Owners delegate operations and need a prioritized, read-once feed of critical events.                                  | `NotificationsView` · `AlertRepository` · `GET /alerts` |
| BQ9  | Can I export a ready-to-send report of my inventory and sales?                    | T1   | Accountants, suppliers and franchise HQs frequently request CSV/PDF reports on short notice.                           | `AnalyticsViewModel.exportReport` · `ReportExporter` (CSV + PDF) |
| BQ10 | Can I keep working if my connection drops mid-shift?                              | Mixed | Colombian neighborhood retail has unreliable mobile connectivity; operations cannot stop on network failure.          | `PersistenceService` + `NetworkMonitor` + optimistic updates in `InventoryViewModel` |

Each BQ is grounded in concrete code:
- **BQ1** is answered by `DashboardStats`, hydrated either from `/analytics/dashboard` (`DashboardDTO.toDomain()`) or recomputed locally by `InventoryViewModel.updateStats()` when offline. The user sees it as the 4-card stats grid on Home.
- **BQ2 / BQ6** are answered by derived properties `restockNeeded` and `expiringProducts` in `InventoryViewModel`. Both filter the in-memory `products` array against `minStock` and `expirationDate` rather than requesting separate endpoints, so they respond instantly to optimistic updates.
- **BQ3** is answered by a time-series fetched via `AnalyticsRepository.fetchSalesTrend(days:)` and rendered in Swift Charts.
- **BQ4 / BQ5** are answered by two transformations over the same source: `recomputeFromLocalProducts()` for instant local accuracy, and `StockByCategoryDTO` + `canonicalCategoryName(_:)` for backend-wide aggregations with language/casing deduplication.
- **BQ7** is answered by the three-engine AI router (`analyzeWithClaude` → `analyzeWithOpenAI` → `analyzeWithVision`) plus the `OpenFoodFactsRepository.lookup(barcode:)` fallback for global product metadata.
- **BQ8** is answered by `AlertRepository.fetchAlerts` paired with the `generateAlerts(for:)` local fallback, which guarantees an alert feed even with zero backend connectivity.
- **BQ9** is answered by `ReportExporter.generateCSV` / `generatePDF` presented via `UIActivityViewController`.
- **BQ10** is answered by the offline-first contract implemented across all repositories: read-paths return cached data on `!isConnected`, and write-paths apply the mutation locally and only afterwards attempt backend reconciliation.

---

## 2. Analytics Pipeline (AP)

### 2.1 Overview

The analytics pipeline of InventarIA is a hybrid client–server pipeline in which the **in-device inventory is treated as the source of truth for the active user session**, while the **backend is the source of truth for time-series data that the client cannot compute on its own (sales trends, margins, waste)**. This asymmetric split is deliberate: the user must always see the inventory they just modified, even before the backend has confirmed the write, but they must not see fake revenue numbers that do not correspond to real sales recorded in Firestore.

The end-to-end flow is:

1. Transactional events (create / update / delete / sale / restock) are produced by `InventoryViewModel` on the device.
2. Each event is applied **optimistically** to the local cache (`PersistenceService`), then pushed to Firebase Cloud Functions via `APIClient`.
3. An internal `NotificationCenter` signal (`.inventoryDidChange`) is posted on every event, and `AnalyticsViewModel` subscribes to it to recompute category / stock charts immediately from local products.
4. The sales-trend chart is fetched from `/analytics/sales-trend?days=N`, decoded through `SalesTrendItemDTO`, mapped to domain `SalesDataPoint`, and rendered by Swift Charts.
5. Reports consolidate local inventory + fetched trend + derived distributions into CSV/PDF artifacts, written to the iOS temporary directory and handed off to `UIActivityViewController`.

### 2.2 Stage Descriptions

**Stage 1 — Data Sources.** Three sources feed analytics: (a) the local Firestore-mirrored product cache under `products.json` in the app's Documents directory, (b) the Firebase Cloud Functions REST API (`/analytics/dashboard`, `/analytics/sales-trend`, `/analytics/stock-by-category`, `/analytics/margins`), and (c) sale/restock events recorded via `/sales` and `/inventory/movements` that the backend aggregates into daily time-series.

**Stage 2 — Backend Aggregation / Processing.** The Cloud Functions backend owns time-aware aggregations — specifically the daily rollup that produces `sales-trend` datapoints `{date, sales, revenue}`. Category-level aggregations (`/analytics/stock-by-category`) are also provided but are **not** relied on by the iOS charts in the main path; the client recomputes them locally for instant consistency.

**Stage 3 — Network Layer.** All HTTP I/O is centralized in `APIClient`. It attaches the Firebase ID token as `Authorization: Bearer …`, sets the `X-Store-Id` multi-tenant header from `APIConfig.storeId`, applies a 30 s request / 60 s resource timeout, and intercepts `401` responses by posting `.authTokenExpired`, which `AuthViewModel` converts into a forced logout + session-expired message. Response envelopes are handled with a two-strategy decoder: first `DataWrapper<T>` (the `{ data, hasMore, nextCursor }` shape used by list endpoints) and, on failure, a direct `T` decode (used by `/auth/login` and `/analytics/dashboard`).

**Stage 4 — DTO / Domain Mapping.** Every JSON payload is decoded into a DTO under `Models/DTOs/` and then mapped into a domain type through a `toDomain()` method. Crucially, field names diverge between backend and client — `currentStock → quantity`, `sellingPrice → salePrice`, `isDeleted (boolean) → isActive (inverted boolean)`, `categoryId (backend slug) → ProductCategory (Swift enum)`. The mapping layer also handles Firestore's custom timestamp format (`{_seconds, _nanoseconds}`) via `FirestoreTimestamp`, and converts string document IDs into Swift `UUID`s via a `UUID(deterministicFrom:)` initializer that preserves identity across restarts without requiring the UI to know it is talking to string-keyed documents.

**Stage 5 — State Management / Fallback.** `AnalyticsViewModel` is an `@MainActor ObservableObject` holding `salesData`, `stockLevelData`, `categoryDistribution`, plus UI-state flags (`isLoading`, `error`, `isExporting`). It waits up to 5 s for the Firebase ID token to be restored before fetching, then calls `AnalyticsRepository.fetchSalesTrend(days:)`. If the backend is unreachable, the token is missing, or the response is empty, it falls back to a **synthetic trend** (`generateFallbackSalesData`) using a smooth sinusoidal curve over a `40K → 70K` pesos linear trend — but **only** if the user actually has active products locally, so that brand-new accounts don't see fake revenue.

**Stage 6 — Computed Properties / Derived Analytics.** Several analytics are never persisted; they are computed reactively:
- `totalSales`, `averageDailySales`, `totalOrders`, `salesTrend` (percentage change between the two halves of the range) in `AnalyticsViewModel`.
- `stockValue`, `profitMargin`, `stockStatus`, `isExpiringSoon`, `isExpired` on `Product`.
- `restockNeeded`, `expiringProducts`, `filteredProducts`, `filterCounts`, `unreadAlertCount` in `InventoryViewModel`.
- Stock-level and pie distributions in `AnalyticsViewModel.recomputeFromLocalProducts()`, which groups the local `Product` list by category and counts `inStock / lowStock / outOfStock` per bucket.

**Stage 7 — Visualization.** The UI layer uses Apple's Swift Charts for the sales line, the stacked stock-level bars, and the category donut. Empty-state handling is explicit: when `salesData.isEmpty`, the chart section shows an empty-state message; when `stockLevelData.isEmpty`, an inline empty card is rendered rather than an empty axis.

### 2.3 Offline / Fallback Behaviour

Offline behaviour is implemented as a layered contract rather than a single "offline switch":

1. **NetworkMonitor** (`NWPathMonitor` wrapped in an `ObservableObject`) exposes `isConnected` on the main queue. All repositories check it before attempting a request.
2. **Read paths** in `ProductRepository`, `AlertRepository`, `AnalyticsRepository` return cached values on `!isConnected` (e.g., `ProductRepository.fetchProducts` returns `cache.loadProducts()` directly; `AnalyticsRepository.fetchDashboard` reconstructs `DashboardStats` from cached products).
3. **Write paths** follow an optimistic, no-rollback policy: the local mutation is applied and persisted immediately; the network call is fired in a child `Task`; on failure, the local change is preserved and `error` is set to a user-facing string such as *"Guardado localmente. No se pudo sincronizar con el servidor."*. This is explicit in `addProduct`, `updateProduct`, `deleteProduct`, `recordSale`, `restockProduct`.
4. **Alert generation** has a local fallback: when the backend returns no alerts or cannot be reached, `InventoryViewModel.generateAlerts(for:)` synthesizes `lowStock`, `outOfStock`, and `expiringSoon` alerts locally, with deduplication by `(productId, type, !isRead)`.
5. **Session restore** uses the cached `User` via `PersistenceService.loadUser()` before the Firebase ID token is refreshed, so the UI can immediately jump past the login screen on cold start.
6. **Analytics fallback** uses `generateFallbackSalesData` only for the sales line — never for stock or category distributions, which are always real.

### 2.4 BQ-to-Data-Source Mapping

| BQ   | Primary Data Source                        | Secondary / Fallback Data Source       | Processing Logic                                                                 | Output Module / View                 |
|------|--------------------------------------------|----------------------------------------|---------------------------------------------------------------------------------|--------------------------------------|
| BQ1  | `GET /analytics/dashboard` → `DashboardDTO`| Local `products` + `alerts` cache      | `DashboardDTO.toDomain()` or `InventoryViewModel.updateStats()`                  | `HomeView.statsGrid`                 |
| BQ2  | Local `products` in memory                 | `GET /products/low-stock`              | `products.filter { $0.quantity < $0.minStock }` sorted ascending                 | `RestockView`                        |
| BQ3  | `GET /analytics/sales-trend?days=N`        | `generateFallbackSalesData` (synthetic)| `SalesTrendItemDTO.toDomain()`                                                   | `AnalyticsView.salesTrendChart`      |
| BQ4  | Local `products`                           | `GET /analytics/stock-by-category`     | `recomputeFromLocalProducts()` groups by `ProductCategory` and computes percentages | `AnalyticsView.categoryDistributionChart` |
| BQ5  | `GET /analytics/stock-by-category`         | Local `products`                       | `StockByCategoryDTO.toDomain()` + `canonicalCategoryName()` dedupe               | `AnalyticsView.stockLevelsChart`     |
| BQ6  | Local `products`                           | `GET /products/expiring-soon`          | Filter by `isExpiringSoon` / `isExpired` using `expirationDate`                  | `RestockView.expiringSection`        |
| BQ7  | Camera frames (AVFoundation)               | Barcode → OpenFoodFacts → manual entry | `CameraService` → `AIRecognitionService` → `OpenFoodFactsRepository`             | `ScanView` → `AddProductView`        |
| BQ8  | `GET /alerts`                              | Locally generated alerts               | `AlertDTO.toDomain()` or `generateAlerts(for:)`                                  | `NotificationsView`                  |
| BQ9  | Local `products` + fetched trend           | n/a                                    | `ReportExporter.generateCSV` / `generatePDF` → `UIActivityViewController`        | `AnalyticsView.exportSheet`          |
| BQ10 | `NetworkMonitor.isConnected`               | `PersistenceService` JSON files        | Optimistic updates + cached-first reads                                           | All views (implicit)                 |

---

## 3. Architectural Design (AD)

### 3.1 Overview

InventarIA is a **native SwiftUI iOS 17 application** built around an **MVVM** core, a **Repository** layer for data access, **DTO isolation** between backend and domain, and an **offline-first, cache-layered, optimistic-write** strategy. Cross-cutting concerns are handled through a set of singletons — `APIClient`, `NetworkMonitor`, `PersistenceService`, `AIRecognitionService` — and inter-ViewModel communication is achieved via `NotificationCenter` rather than direct references, keeping ViewModels decoupled from each other.

The backend is a Firebase Cloud Functions monolith exposing a versionless REST API at `https://us-central1-inventaria-app-ae5ce.cloudfunctions.net/api`. Authentication is delegated to Firebase Auth (email/password and Google OAuth), and persistence is Firestore, which explains the `FirestoreTimestamp` DTO shape used throughout.

### 3.2 System Context

- **Client:** iOS app (iOS 17+, Swift 5.9, bundle `com.inventaria.app`, portrait-only), built with XcodeGen from `project.yml`. The only third-party SDK shipped is Firebase (`FirebaseAuth`, `FirebaseCore`) pinned to `11.0.0`.
- **Backend:** Firebase Cloud Functions in region `us-central1`, project `inventaria-app-ae5ce`. The functions expose the REST surface described in §3.9.
- **Data store:** Firestore (multi-tenant per `storeId`).
- **External services:**
  - **Anthropic Messages API** (`claude-sonnet-4-5` with vision) — primary AI recognition.
  - **OpenAI Chat Completions** (`gpt-4o-mini` vision) — secondary AI recognition.
  - **Apple Vision framework** — on-device OCR + barcode detection, always available.
  - **Open Food Facts** (`world.openfoodfacts.org/api/v0/product/<barcode>.json`) — barcode metadata fallback.
- **Actors:** store owner (`OWNER`), store manager (`MANAGER`), employee (`EMPLOYEE`), all authenticated via Firebase Auth.

### 3.3 Layered Architecture

The app enforces a one-way dependency chain:

- **Views** only read from `@EnvironmentObject` ViewModels and bind to `@Published` properties. They never instantiate repositories, call `URLSession`, or touch disk.
- **ViewModels** own state (`@Published`), orchestrate async work via `Task { @MainActor in … }`, and call repository methods. They never format URLs or decode JSON.
- **Repositories** are the only layer allowed to construct `APIEndpoint` values and call `APIClient` / `PersistenceService`. They always return domain types, never DTOs.
- **APIClient** is the only layer that constructs `URLRequest` and interprets HTTP status codes.
- **PersistenceService** is the only layer that touches the filesystem.

This structure lowers coupling, raises cohesion per layer, and — critically for a course project — makes the failure surface easy to reason about: any bug about "wrong data on screen" is localized to ≤ 2 files (a repository and a DTO), and any bug about "broken UI binding" is localized to a single ViewModel.

### 3.4 State Management / ViewModel / Provider Flow

The app uses SwiftUI's `@StateObject` / `@EnvironmentObject` model. Five ViewModels are created once in `InventarIAApp` and injected into the environment: `AuthViewModel`, `InventoryViewModel`, `StoreViewModel`, `SettingsViewModel`, `AnalyticsViewModel`. All are `@MainActor` to guarantee UI-thread mutations.

Reactive rebuild flow for the most complex case (recording a sale from the scanner):

1. `ScanView` → `AddProductView` dismisses and triggers `InventoryViewModel.recordSale(productId:quantity:)`.
2. `InventoryViewModel` validates the quantity, mutates `products[index].quantity` locally, saves to disk, regenerates local alerts, recomputes `dashboardStats` via `updateStats()`, and posts `.inventoryDidChange`.
3. `HomeView`, bound to `inventoryViewModel.dashboardStats`, re-renders the stats grid automatically.
4. `AnalyticsViewModel` is subscribed to `.inventoryDidChange` and calls `recomputeFromLocalProducts()`, updating `stockLevelData` and `categoryDistribution`.
5. `AnalyticsView` re-renders its charts in the next runloop.
6. In parallel, a child `Task` calls `SalesRepository.recordSale(…)`. On success another `.inventoryDidChange` is posted (triggering a second recompute with the server-confirmed values). On failure, the local state is preserved and `error` is set — the user never sees a sale "vanish".

Optimistic updates are used for: create, update, delete, record sale, restock, mark-alert-read, mark-all-alerts-read. None of them roll back on backend failure; the philosophy is that a physical sale cannot be "un-done" by a failed HTTP call.

### 3.5 Data Model Isolation

`Models/DTOs/` mirrors the backend's raw JSON exactly, while `Models/` defines idiomatic Swift value types used by the UI. The mapping layer absorbs every schema difference between the two:

- **Renamed fields:** `currentStock → quantity`, `sellingPrice → salePrice`, `imageUrl → imageURL`, `createdAt (FirestoreTimestamp) → joinDate (Date)`.
- **Inverted flags:** backend `isDeleted: Bool` is stored on the client as `isActive: Bool = !isDeleted`, so the UI never has to remember a double negative.
- **Transformed identifiers:** backend string IDs are mapped to `UUID` via `UUID(deterministicFrom:)`, a stable 16-byte fold of the UTF-8 bytes. The reverse direction uses `UUID.apiString` (`uuidString.lowercased()`) because Node.js's `uuidv4()` produces lowercase and Firestore is case-sensitive on document paths — a subtle bug that would cause `NOT_FOUND` on every PATCH/DELETE otherwise.
- **Computed runtime properties:** `stockStatus`, `profitMargin`, `stockValue`, `isExpiringSoon`, `isExpired`, `relativeTime` live on the domain model, not the DTO, so renaming a backend field never forces a UI rewrite.
- **Timestamp normalization:** `FirestoreTimestamp { _seconds, _nanoseconds }` is converted to Swift `Date` at the DTO boundary.
- **Enum canonicalization:** `ProductCategory.fromBackendId(_:)` tolerates both Spanish and English slugs (`"dairy" | "lacteos" | "lácteos"` all map to `.dairy`), and `AnalyticsRepository.canonicalCategoryName(_:)` deduplicates capitalization variants that leak through the `/analytics/stock-by-category` endpoint.

The net effect is that the backend can rename a field, change a casing convention, or introduce a new category slug without forcing a View-layer change: the blast radius of any schema change is bounded to the DTO file and its `toDomain()` method.

### 3.6 Authentication Flow

Authentication is a hybrid Firebase-Auth + backend-REST flow managed by `AuthRepository`:

1. **Login (email/password).** `Auth.auth().signIn(withEmail:password:)` → `getIDToken()` → `APIClient.setAuthToken(idToken)` → `POST /auth/login { uid }`. The backend response carries `storeId`, which is persisted in `UserDefaults` and re-applied as `X-Store-Id` on every subsequent call via `APIConfig.storeId`.
2. **Sign up.** `POST /auth/register` (which creates both the Firebase user and the tenant store), followed by `Auth.auth().signIn(withEmail:password:)` to obtain the ID token. The just-created store's `storeId` is written to `UserDefaults` and `APIConfig`.
3. **OAuth sign-in (Google).** Firebase's `OAuthProvider(providerID: "google.com")` opens an `ASWebAuthenticationSession` under the hood (iOS 13+ autowires it when `uiDelegate` is `nil`). On success, `/auth/login` is tried; if the user is new and has no store yet, `/auth/oauth-register` auto-provisions a default store "Tienda de \(name)".
4. **Session restore.** On app launch, `AuthViewModel.init` loads a cached `User` from `PersistenceService` and sets `isAuthenticated = true` **immediately**, then kicks off `AuthRepository.restoreSession()` which calls `Auth.auth().currentUser?.getIDToken()` and rewires the `storeId` header from `UserDefaults`. The UI never blocks on the network for this.
5. **Token expiry.** Any `401` response from `APIClient` posts `.authTokenExpired`. `AuthViewModel.handleTokenExpired()` calls `refreshToken()` (forcing a fresh Firebase ID token); if refresh also fails, the session is torn down with the message *"Sesión expirada. Inicia sesión de nuevo."*
6. **Logout.** `Auth.auth().signOut()` + clear `APIClient.authToken` + clear `APIConfig.storeId` + remove cached `User` + `PersistenceService.clearAllData()`, and post `.userDidLogout`. Every ViewModel listens to this notification and calls its own `clearData()` so no products/alerts/analytics from a previous account can leak into a new one.

Defensive details worth noting:
- Email validation uses a full regex, not a naïve `contains("@")`.
- Passwords must be 8–128 ASCII chars, no whitespace, no emoji.
- `sendPasswordReset` is rate-limited to once every 60 seconds and always shows "sent" regardless of whether the account exists, to avoid account-enumeration leaks.
- `login` / `signUp` collapse "user-not-found" and "wrong-password" into the same generic message.

### 3.7 External Service Integration

The app calls four external services; each has an explicit failure strategy.

**Anthropic Claude Vision** — selected because the `claude-sonnet-4-5` model offers strong multilingual OCR for small-text Colombian product packaging at a fraction of gpt-4o-mini's cost per image. Invoked directly via `https://api.anthropic.com/v1/messages` with `x-api-key` and `anthropic-version: 2023-06-01` headers. Image is resized to `1568 px` max dimension, compressed at `0.9`, base64-encoded, and sent alongside a few-shot prompt that forces a strict JSON response with fields `{nombre, marca, categoria, precio_sugerido, descripcion, confianza}`. On any error (non-200, decode failure, timeout after 30 s) the service downgrades to Apple Vision.

**OpenAI Vision** — secondary path, used when `claudeApiKey` is absent. Smaller resize (`512 px`, quality `0.7`) and `detail: "low"` to minimize cost.

**Apple Vision** — always available, no key required, no network required. Combines `VNRecognizeTextRequest` (OCR) with `VNDetectBarcodesRequest` and a lightweight keyword classifier to assign a category. Confidence is reported honestly as `0` when nothing was detected.

**Open Food Facts** — invoked by `OpenFoodFactsRepository.lookup(barcode:)` after a barcode is detected but not found in the tenant's own backend. The URL is constructed with `URLComponents` (no direct string interpolation), the barcode is sanitized to digits-only with a max length of 32, responses larger than 1 MB are rejected, and the request carries a `User-Agent: InventarIA-iOS/1.0` header as required by OFF's terms. Decoding maps the snake-cased fields (`product_name`, `image_front_url`) to a `OpenFoodFactsProduct` domain type used to pre-fill `AddProductView`.

### 3.8 Feature-specific Architectures

**3.8.1 Barcode scanning architecture.**
The scanner is an `AVCaptureSession` (`.high` preset, back wide-angle camera) running on a dedicated dispatch queue `com.inventaria.camera` at QoS `.userInitiated`. The video output is tapped twice: (a) a `VNDetectBarcodesRequest` for real-time codes, (b) a `VNRecognizeTextRequest` for OCR previews. Detections are throttled to one per `1.5 s` via `lastBarcodeDetectionTime` to avoid burst callbacks on the same label. When a code is emitted, `ScanView.handleBarcodeDetected(_:)` transitions the finite state machine `ready → scanning → analyzing → complete`; during `analyzing` the captured frame is fed to `AIRecognitionService.analyze(image:barcode:)`. Camera permission is requested lazily and `ScanView` stops the session in `.onDisappear` to avoid keeping the camera hot in the background.

**3.8.2 AI recognition architecture (3-tier fallback).**
`AIRecognitionService.analyze(image:barcode:)` is a small router:

<img width="681" height="561" alt="analyze_flow drawio" src="https://github.com/user-attachments/assets/559e83b0-9c26-4d8d-afba-e7ed981ed604" />

Every tier, on failure, **does not throw** — it gracefully degrades to the next one. The final fallback (Apple Vision) is guaranteed to succeed at least with an honest `confidence: 0` result. The returned `source` enum (`.claude` / `.openAI` / `.onDevice`) is surfaced in `ScanView` so the user understands where the suggestion came from.

**3.8.3 Alert generation architecture.**
Alerts have two independent generators. The **backend generator** runs in Cloud Functions and emits alerts into Firestore, which are pulled via `GET /alerts` and hydrated into `InventoryAlert` through `AlertDTO.toDomain()`. The **client generator** `InventoryViewModel.generateAlerts(for:)` runs whenever a product is created or updated and emits the same alert types (`lowStock`, `outOfStock`, `expiringSoon`) locally. Duplicate prevention is done by `(productId, type, !isRead)` key lookup, so an offline user never accumulates 50 copies of the same "Leche 1L está por agotarse" message. When the backend syncs later, backend alerts replace the list in `loadData()` and the local ones are overwritten cleanly.

**3.8.4 Restock / purchase-list architecture.**
`RestockView` reads `InventoryViewModel.restockNeeded` (strict `quantity < minStock`, active products only, sorted ascending) and `expiringProducts`. When the user taps "Generar lista", the view composes a `[PurchaseListItem]` with estimated cost `= costPrice × suggestedQty`. The purchase list stays local in Sprint 2; the endpoint `POST /restock/purchase-lists` is wired in `APIConfig` and the repository stub exists, ready for Sprint 3 persistence.

**3.8.5 Export architecture.**
The export pipeline is fully client-side to avoid a second round-trip for a report the user already has the data for. `AnalyticsViewModel.exportReport(format:)` reads `PersistenceService.loadProducts().filter { $0.isActive }`, pairs it with the currently-loaded `salesData`, `categoryDistribution`, and `stockLevelData`, and delegates to `ReportExporter`. The exporter writes a UTF-8 CSV (`es_CO` locale, `%.2f` currency, `escape(_:)` on every string field) or renders a PDF via `PDFKit`, to the iOS temporary directory, and returns a `URL`. The ViewModel then presents a `UIActivityViewController` by walking the key-window view-controller chain to the topmost presented VC (so the share sheet works even when analytics is inside a sheet). A `completionWithItemsHandler` resumes an async continuation so the ViewModel can show a success checkmark for 2 s after the user closes the sheet.

**3.8.6 Multi-tenant scoping.**
Every authenticated request carries `X-Store-Id`, persisted in `UserDefaults` under `currentStoreId` and re-attached by `APIClient.rawRequest(…)`. On logout this key is removed; on login it is overwritten. Because the header is set globally on `APIClient`, no repository has to thread `storeId` through its signatures, which means adding a new endpoint cannot forget to scope it.

### 3.9 Backend API Architecture

The backend is a single Firebase Cloud Functions service exposing one HTTPS function (`api`) that routes under `/auth`, `/products`, `/sales`, `/inventory`, `/alerts`, `/batches`, `/reservations`, `/restock`, `/cycle-count`, `/analytics`, `/exports`, `/audit`, `/telemetry`, `/pricing`, and `/health`. From the iOS client's perspective — which is the authoritative view for this wiki — the route grouping, declared in `APIEndpoint`, separates concerns as follows:

| Group            | Endpoints                                                                                     | HTTP Methods            | Notes |
|------------------|------------------------------------------------------------------------------------------------|-------------------------|-------|
| Auth             | `/auth/register`, `/auth/login`, `/auth/oauth-register`                                        | POST                    | The only routes that don't require the Bearer token. |
| Products         | `/products`, `/products/{id}`, `/products/low-stock`, `/products/out-of-stock`, `/products/expiring-soon`, `/products/dead-stock`, `/products/{id}/variants`, `/products/{id}/merge`, `/products/{id}/batches` | GET / POST / PATCH / DELETE | List endpoints use `{ data, hasMore, nextCursor }`. |
| Sales            | `/sales`, `/sales/summary`                                                                     | GET / POST              | Transactional write path for `recordSale`. |
| Inventory        | `/inventory/movements`, `/inventory/adjust`, `/inventory/history/{productId}`                  | GET / POST              | `RESTOCK`, `ADJUSTMENT`, `TRANSFER` movement types. |
| Alerts           | `/alerts`, `/alerts/summary`, `/alerts/{id}/read`, `/alerts/mark-all-read`                     | GET / POST / PATCH      | Read state is idempotent (PATCH). |
| Analytics        | `/analytics/dashboard`, `/analytics/sales-trend`, `/analytics/stock-by-category`, `/analytics/rotation`, `/analytics/margins`, `/analytics/waste` | GET | Separated from transactional routes on purpose. |
| Exports / Audit  | `/exports`, `/audit/logs`, `/telemetry/events`                                                 | GET / POST              | |
| Misc             | `/pricing/recalculate`, `/health`                                                              | POST / GET              | |

Every non-auth request is expected to carry both `Authorization: Bearer <Firebase ID token>` and `X-Store-Id: <uuid>`. Resource scoping is enforced backend-side by the `storeId` header: a request for `/products` returns only the caller's store. Role validation (`OWNER` / `MANAGER` / `EMPLOYEE`) is enforced per-endpoint and surfaces to the client as `403 Forbidden`, which `APIError.from(statusCode:message:)` maps either to `.forbidden` or to `.approvalRequired` if the error body contains the word `"approval"`.

Transactional endpoints (`/products`, `/sales`, `/inventory/movements`) and analytics endpoints (`/analytics/*`) live under the same prefix but are handled differently by the client: the former invalidate the local `products.json` cache on success, the latter never write to disk and are always re-fetched on view appearance. This separation is why a failed sales-trend fetch can never corrupt the user's inventory view.

---

## 4. Implemented Features (IF)

| ID   | Feature                                    | Author                 | Course Requirement / Engineering Objective | Main Files / Modules |
|------|--------------------------------------------|------------------------|---------------------------------------------|----------------------|
| IF1  | Firebase + backend hybrid authentication   | Juan Felipe Ledesma    | Secure login, session restore, token refresh | `AuthViewModel`, `AuthRepository`, `APIClient` |
| IF2  | Google OAuth sign-in with auto-provisioning| Juan Felipe Ledesma    | OAuth 2.0 integration, account bootstrap    | `AuthRepository.signInWithOAuth`, `/auth/oauth-register` |
| IF3  | Offline-first product CRUD                 | Santiago Orduz         | Graceful degradation under poor connectivity| `InventoryViewModel`, `ProductRepository`, `PersistenceService` |
| IF4  | Barcode scanning with AVFoundation + Vision| Ángel Peñaranda        | Native camera pipeline, on-device OCR       | `CameraService`, `ScanView` |
| IF5  | 3-tier AI product recognition              | Juan Felipe Ledesma    | Multi-provider fallback, graceful degradation | `AIRecognitionService` |
| IF6  | Open Food Facts barcode fallback           | Ángel Peñaranda        | External-API integration with input sanitization | `OpenFoodFactsRepository` |
| IF7  | Sales trend + analytics dashboard          | Santiago Orduz         | Time-series visualization, derived stats    | `AnalyticsViewModel`, `AnalyticsView`, `AnalyticsRepository` |
| IF8  | Reactive cross-ViewModel recompute         | Juan Felipe Ledesma    | Decoupled inter-VM communication            | `NotificationCenter` extensions + observers |
| IF9  | Local alert generation with dedupe         | Santiago Orduz         | Fault tolerance, user-facing continuity     | `InventoryViewModel.generateAlerts` |
| IF10 | CSV + PDF report export                    | Ángel Peñaranda        | Client-side document generation             | `ReportExporter`, `AnalyticsViewModel.exportReport` |
| IF11 | Optimistic sales / restock with no rollback| Santiago Orduz         | UX resilience under backend failures        | `recordSale`, `restockProduct` in `InventoryViewModel` |
| IF12 | Multi-store scoping                        | Ángel Peñaranda        | Multi-tenant architecture on the client     | `APIConfig.storeId`, `X-Store-Id` header |
| IF13 | Local audit trail                          | Santiago Orduz         | Traceability of inventory operations        | `PersistenceService.logAuditEvent`, `AuditEvent` |
| IF14 | Category canonicalization                  | Juan Felipe Ledesma    | Data cleanliness for analytics charts       | `AnalyticsRepository.canonicalCategoryName` |
| IF15 | Rate-limited password reset                | Juan Felipe Ledesma    | Security hardening                          | `AuthViewModel.sendPasswordReset` |

### IF1 — Firebase + backend hybrid authentication
**Author:** Juan Felipe Ledesma
**Summary.** Users authenticate with Firebase Auth to obtain an ID token, which is then exchanged with the InventarIA backend for a `storeId` scope. The client never holds a raw password after the initial call; subsequent requests carry only the ID token.
**Flow.** `login()` → validate inputs → `Auth.auth().signIn` → `getIDToken` → `APIClient.setAuthToken` → `POST /auth/login { uid }` → persist `storeId` + `User` → set `isAuthenticated = true`.
**Decisions.** Using Firebase Auth plus a thin backend login endpoint gives us password hashing + email verification + OAuth "for free" while still letting the backend own tenant metadata. `401`s post a notification instead of throwing, so a failed background refresh can log the user out cleanly from anywhere in the app.
**Requirement satisfied.** MS7 (secure authentication) and MS8 (session continuity).

### IF2 — Google OAuth sign-in with auto-provisioning
**Author:** Juan Felipe Ledesma
**Summary.** Users can sign in with Google via Firebase's `OAuthProvider`, which wires `ASWebAuthenticationSession` automatically on iOS 13+. If the signed-in user does not yet exist in the backend, `/auth/oauth-register` auto-creates a default store named *"Tienda de {displayName}"*.
**Flow.** `signInWithGoogle()` → `OAuthProvider(providerID: "google.com")` → `getCredentialWith(nil)` via `CheckedContinuation` → `Auth.auth().signIn(with: credential)` → try `/auth/login`; on failure, call `/auth/oauth-register`.
**Decisions.** We avoided shipping the native Google Sign-In SDK to reduce binary size and keep the OAuth flow uniform with future Microsoft/Apple providers. User-cancellation error codes (`17995`, `17200`) are suppressed silently.
**Requirement satisfied.** MS7 (third-party auth).

### IF3 — Offline-first product CRUD
**Author:** Santiago Orduz
**Summary.** Products can be created, read, updated, and deleted regardless of network state. Reads serve cached values first and then refresh from the backend; writes apply locally, persist to disk, and fire the backend call asynchronously.
**Flow.** See §3.4 and §3.8. `loadData()` performs a cached read followed by `fetchFromAPI()`; writes are optimistic with no rollback.
**Decisions.** Rollback on backend failure would make the app feel brittle on weak connections. Instead, the error banner tells the user the change is saved locally and will sync, preserving their intent.
**Requirement satisfied.** MS5 (resilience) and MS9 (offline mode).

### IF4 — Barcode scanning with AVFoundation + Vision
**Author:** Ángel Peñaranda
**Summary.** Real-time barcode detection from the camera feed with throttled emission and an explicit finite state machine in the view layer.
**Flow.** `AVCaptureSession` → `VNDetectBarcodesRequest` on the video buffer → throttle `1.5 s` → `ScanView.handleBarcodeDetected`.
**Decisions.** The throttle prevents the classic "100 callbacks per second while the user hovers the barcode" problem. A background dispatch queue keeps the main thread free for SwiftUI.
**Requirement satisfied.** MS2 (native device capabilities).

### IF5 — 3-tier AI product recognition
**Author:** Juan Felipe Ledesma
**Summary.** A single entry point `AIRecognitionService.analyze(image:barcode:)` routes between Claude Sonnet 4.5 Vision, OpenAI gpt-4o-mini Vision, and Apple Vision, each with a well-defined failure contract.
**Flow.** See §3.8.2.
**Decisions.** Claude was placed first because Sonnet 4.5 handles small-text Colombian packaging better than gpt-4o-mini at a lower cost per image. The on-device Apple Vision path guarantees the user always gets *some* result — confidence is honestly reported as `0` when detection fails.
**Requirement satisfied.** MS10 (intelligent feature), MS11 (graceful degradation).

### IF6 — Open Food Facts barcode fallback
**Author:** Ángel Peñaranda
**Summary.** When a scanned barcode isn't found in the tenant's own backend, the app queries Open Food Facts to pre-fill the `AddProductView` with a real product name, brand, image, and category.
**Flow.** `ScanView` → `OpenFoodFactsRepository.lookup(barcode:)` → JSON decode → `OpenFoodFactsProduct.toDomain()` → `AddProductView` pre-filled.
**Decisions.** The repository hard-validates the barcode (digits only, ≤ 32 chars) before building the URL with `URLComponents`, rejects responses > 1 MB, and sends a descriptive `User-Agent`, all per OFF's community guidelines. Bundling this feature with the barcode scanner keeps the scan-to-save flow owned end-to-end by a single author.
**Requirement satisfied.** MS10 (external API integration).

### IF7 — Sales trend + analytics dashboard
**Author:** Santiago Orduz
**Summary.** Interactive dashboard with a line chart (sales over time), stacked bars (stock status by category), and a donut (category distribution), supporting 7d / 30d / 90d / 1y ranges.
**Flow.** See §2. Time-range pills trigger `AnalyticsViewModel.loadData(for:)`; on tab appearance the VM always reloads.
**Decisions.** Stock and category charts are computed **locally** so the user sees the effects of their own edits instantly; sales trend is fetched from the backend because the client cannot fabricate historical revenue. This feature naturally pairs with the offline-first inventory layer (IF3) since both share the local `Product` array as the single source of truth.
**Requirement satisfied.** MS12 (data visualization), MS13 (derived analytics).

### IF8 — Reactive cross-ViewModel recompute
**Author:** Juan Felipe Ledesma
**Summary.** `InventoryViewModel` posts `.inventoryDidChange` on every mutation; `AnalyticsViewModel` subscribes and triggers `recomputeFromLocalProducts()` immediately, keeping all charts in sync without coupling the two VMs.
**Decisions.** Using `NotificationCenter` instead of direct references means each ViewModel can be instantiated and tested in isolation. Observers are stored as `Any?` and removed in `deinit` to avoid leaks.
**Requirement satisfied.** Engineering objective: low coupling, high cohesion.

### IF9 — Local alert generation with dedupe
**Author:** Santiago Orduz
**Summary.** When backend alerts are unavailable, `InventoryViewModel.generateAlerts(for:)` synthesizes `lowStock`, `outOfStock`, and `expiringSoon` alerts locally, deduplicating by `(productId, type, !isRead)`.
**Decisions.** Duplicate prevention is critical in offline mode where a single product might be edited several times per minute.
**Requirement satisfied.** MS11 (fault tolerance).

### IF10 — CSV + PDF report export
**Author:** Ángel Peñaranda
**Summary.** Generates a `es_CO`-locale CSV or a PDFKit-rendered PDF of the full inventory + KPIs + category distribution, presented via `UIActivityViewController`.
**Flow.** See §3.8.5.
**Decisions.** The report is generated client-side from `PersistenceService.loadProducts()` (filtered to `isActive`) so it always reflects what the user just saw on screen, even if the backend is lagging. Ownership lives with the same author responsible for the multi-tenant header plumbing (IF12), since both are cross-cutting concerns that touch every other module.
**Requirement satisfied.** MS14 (document export).

### IF11 — Optimistic sales / restock with no rollback
**Author:** Santiago Orduz
**Summary.** Sales and restock operations update local state immediately, persist to disk, and fire the backend call asynchronously. A backend failure never rolls back the UI — the user's action reflects a physical reality (goods sold, stock arrived) that cannot be undone by a failed network call.
**Decisions.** Explicit error messages make the semantic clear ("Venta guardada localmente. Sincronizará cuando haya conexión.") instead of silently hiding the partial-failure state.
**Requirement satisfied.** MS5 (UX resilience).

### IF12 — Multi-store scoping
**Author:** Ángel Peñaranda
**Summary.** `X-Store-Id` is attached globally by `APIClient` from `APIConfig.storeId` (backed by `UserDefaults`), so every request is automatically scoped to the user's active tenant.
**Decisions.** Centralizing the header avoids the recurring bug class where a new endpoint forgets to scope itself.
**Requirement satisfied.** MS8 (multi-tenant safety).

### IF13 — Local audit trail
**Author:** Santiago Orduz
**Summary.** Every inventory mutation is recorded as an `AuditEvent { userId, userName, action, entityType, entityId, entityName, details, timestamp }` in `audit_log.json`, capped at the most recent 1000 events.
**Decisions.** The cap prevents unbounded disk usage; the structure is intentionally similar to the backend's audit log so a future feature can flush it upward. Sits naturally alongside the optimistic-write path (IF11), since every audited action is a local mutation emitted from the same ViewModel.
**Requirement satisfied.** MS15 (traceability).

### IF14 — Category canonicalization
**Author:** Juan Felipe Ledesma
**Summary.** `AnalyticsRepository.canonicalCategoryName(_:)` maps variants like `"snacks"`, `"Snacks"`, `"SNACKS"`, `"dairy"`, `"lacteos"`, `"lácteos"` onto a single canonical Spanish label before they reach the chart.
**Decisions.** Without this, the pie chart could show two slices for "Lácteos" and "dairy" caused by mixed data from different ingestion paths. Co-owned with the DTO mapping layer, which also belongs to the same author, to keep all backend-to-domain normalization in one head.
**Requirement satisfied.** MS13 (data cleanliness).

### IF15 — Rate-limited password reset
**Author:** Juan Felipe Ledesma
**Summary.** `sendPasswordReset` is limited to one request per 60 s and always reports success to the UI — the app never tells the attacker whether an email exists.
**Decisions.** Both controls (rate limit + uniform response) are standard against account enumeration.
**Requirement satisfied.** MS7 (security hardening).

---

## Pipelines APIs

### Pipeline 1
<img width="780" height="870" alt="pipeline1 drawio" src="https://github.com/user-attachments/assets/4248a58d-42c4-4496-9ea6-a3898a77377a" />

### Pipeline 2
<img width="1020" height="760" alt="pipeline2 drawio" src="https://github.com/user-attachments/assets/24fc4809-02b6-4292-9019-7542fb2a23d8" />

### Pipeline 3
<img width="780" height="650" alt="Pipeline3 drawio" src="https://github.com/user-attachments/assets/ec521105-eecd-403e-a395-2ba423227db3" />

## 5. Design Patterns Summary

| Pattern                | Implementation                                                                                    | Rationale |
|------------------------|----------------------------------------------------------------------------------------------------|-----------|
| MVVM                   | `@MainActor ObservableObject` ViewModels; SwiftUI Views bind to `@Published`                        | Clean separation of UI rendering from business logic; testable ViewModels. |
| Repository             | `ProductRepository`, `AlertRepository`, `AnalyticsRepository`, `AuthRepository`, `SalesRepository`, `StoreRepository`, `OpenFoodFactsRepository` | Abstracts the data source so ViewModels don't know whether a Product came from Firestore, the cache, or OFF. |
| DTO                    | `Models/DTOs/` mirrors backend JSON; `toDomain()` maps to Swift types                               | Insulates the UI from backend schema changes. |
| Singleton              | `APIClient.shared`, `PersistenceService.shared`, `NetworkMonitor.shared`, `AIRecognitionService.shared` | Shared resources (auth token, filesystem, network path monitor) that must be consistent across the app. |
| Observer               | `NotificationCenter` notifications `.inventoryDidChange`, `.authTokenExpired`, `.userDidLogout`     | Decouples publishers from subscribers. |
| Strategy               | `AIRecognitionService` routes between Claude / OpenAI / Apple Vision engines                       | Swappable algorithm families behind a single entry point. |
| Optimistic Update      | `addProduct`, `updateProduct`, `deleteProduct`, `recordSale`, `restockProduct`                      | Responsive UX under flaky networks. |
| Offline-First          | Repositories return cache on `!isConnected`; ViewModels load cache before hitting the network       | Continuous operation on weak connectivity. |
| Chain of Responsibility| AI recognition tiers + APIClient decode strategies (`DataWrapper<T>` → direct `T`)                  | Clean graceful-degradation semantics. |
| Facade                 | `APIClient` hides URLSession, headers, timeouts, envelope decoding, 401 interception                | ViewModels and repositories call one method and get a typed domain result. |
| Adapter                | `UUID(deterministicFrom:)` / `UUID.apiString` map between backend strings and Swift `UUID`s         | Bridges two identifier conventions without leaking either into the rest of the code. |
| Dependency Injection   | ViewModels injected via `@EnvironmentObject` from `InventarIAApp`                                   | Enables previewing and future test doubles. |

---

## 6. Quality Attribute Tactics

| Quality Attribute | Tactic                                                     | Implementation |
|-------------------|------------------------------------------------------------|----------------|
| **Performance**   | Cache-first reads, throttled detection, async concurrency  | `loadData()` returns cached data synchronously then `fetchFromAPI()` runs in a Task; `async let` fan-out for products + alerts + dashboard in parallel; barcode detection throttled to 1.5 s. |
| **Reliability**   | Offline-first + optimistic writes with no rollback         | Repositories check `NetworkMonitor.isConnected` before network calls; writes persist locally before firing HTTP; failures set `error` but keep the user's intent visible. |
| **Security**      | Token-based auth, generic error messages, rate limits      | Bearer ID token on every request; `X-Store-Id` for tenant isolation; `sendPasswordReset` rate-limited to 60 s; login/signup errors collapse to a single generic string; regex-based email validation; ASCII-only passwords; OFF barcodes validated digits-only and capped at 32 chars. |
| **Accuracy**      | Local recompute from source of truth + canonicalization    | `recomputeFromLocalProducts()` drives stock/category charts from the user's current products, not a potentially stale server snapshot; `canonicalCategoryName(_:)` prevents duplicated categories in charts. |
| **Scalability**   | Cursor-based pagination, stateless repositories            | `requestPaginated<T>` returns `nextCursor`; list endpoints accept `startAfter` query param; repositories hold no mutable state. |
| **Fault Tolerance** | 3-tier AI fallback, local alert fallback, graceful 401     | `AIRecognitionService` always returns a result; `generateAlerts(for:)` backs up backend alerts; `401` triggers a refresh-or-logout path that never crashes. |
| **Usability**     | Optimistic UI, haptic feedback, Spanish (`es_CO`) formatting | `HapticManager.notification(.success/.error)` on every meaningful action; currency formatted for Colombian pesos; relative date formatter in Spanish; empty states with explicit iconography. |
| **Modifiability** | DTO boundary + one-way layer dependencies                  | A backend field rename affects exactly one file (the DTO + its `toDomain`); adding an endpoint only requires a new `APIEndpoint` case and a repository method. |
| **Testability**   | `@MainActor` ViewModels, protocol-conformant repositories  | Each repository conforms to its own `*Protocol` (`ProductRepositoryProtocol`, `AuthRepositoryProtocol`, etc.), making it trivial to substitute with a mock for unit tests. |
| **Portability**   | Swift Package Manager + minimal dependencies                | Only Firebase is an external dependency; XcodeGen regenerates the project from `project.yml` so the repo is diff-friendly and CI-friendly. |

---

## 7. File / Module Mapping

---
# InventarIA

```text
InventarIA/
├── InventarIAApp.swift              ── Composition root; @StateObject VMs; Firebase init
├── ContentView.swift                ── Top-level router (Onboarding / Login / MainTab)
├── Models/
│   ├── Product.swift, Alert.swift, User.swift, Store.swift, Order.swift,
│   │   Employee.swift, Supplier.swift, AnalyticsData.swift,
│   │   OpenFoodFactsProduct.swift
│   └── DTOs/
│       ├── ProductDTO.swift         ── Backend→domain product mapping + UUID(deterministicFrom:)
│       ├── AnalyticsDTO.swift       ── DashboardDTO, SalesTrendItemDTO, StockByCategoryDTO
│       ├── AlertDTO.swift           ── Backend alert type/priority translation
│       ├── UserDTO.swift            ── AuthResponseDTO, AuthRegisterRequest, UserRole mapping
│       └── StoreDTO.swift
├── Services/
│   ├── Networking/
│   │   ├── APIClient.swift          ── Envelope decode, 401 interception, X-Store-Id
│   │   ├── APIConfig.swift          ── baseURL, storeId, APIEndpoint enum (all routes)
│   │   ├── APIError.swift           ── HTTP status → typed error mapping
│   │   └── NetworkMonitor.swift     ── NWPathMonitor wrapper
│   ├── Repositories/
│   │   ├── AuthRepository.swift     ── Firebase Auth + /auth/{login,register,oauth-register}
│   │   ├── ProductRepository.swift  ── /products CRUD + offline cache
│   │   ├── AnalyticsRepository.swift── /analytics/* + canonicalCategoryName
│   │   ├── AlertRepository.swift    ── /alerts + local fallback delegation
│   │   ├── SalesRepository.swift    ── /sales, /sales/summary
│   │   ├── StoreRepository.swift    ── /stores
│   │   └── OpenFoodFactsRepository.swift
│   ├── AIRecognitionService.swift   ── 3-tier Claude/OpenAI/Apple Vision router
│   ├── CameraService.swift          ── AVCaptureSession + Vision requests
│   ├── PersistenceService.swift     ── JSON file-system cache + audit log
│   └── ReportExporter.swift         ── CSV + PDFKit export
├── ViewModels/
│   ├── AuthViewModel.swift          ── Login/signup/OAuth/session-restore
│   ├── InventoryViewModel.swift     ── Products, alerts, optimistic writes, filters
│   ├── AnalyticsViewModel.swift     ── Time range, charts, export, fallback series
│   ├── StoreViewModel.swift         ── Stores + employees
│   └── SettingsViewModel.swift      ── Dark mode, notifications toggle, logout flag
├── Views/
│   ├── Components/Main/MainTabView.swift
│   ├── Components/Auth/{Login,SignUp,ForgotPassword}View.swift
│   ├── Home/HomeView.swift
│   ├── Products/{Products,ProductDetail,AddProduct}View.swift
│   ├── Scan/ScanView.swift
│   ├── Restock/RestockView.swift
│   ├── Analytics/AnalyticsView.swift
│   ├── Notifications/NotificationsView.swift
│   ├── Stores/{StoreManagement,StoreDetail,AddStore,TeamMembers}View.swift
│   ├── Settings/{Settings,Security,LanguageSettings,HelpCenter}View.swift
│   └── Onboarding/OnboardingView.swift
├── Theme/Theme.swift                ── AppColors, AppTypography
├── Utils/Extensions.swift           ── UUID.apiString, Double.currencyFormatted, HapticManager
└── project.yml                      ── XcodeGen spec: iOS 17, Swift 5.9, Firebase 11.0.0
---

## 8. Demo / Evidence Notes

**What to show in a live demo.**
1. **Cold start + session restore.** Open the app with the device in airplane mode; land directly on `HomeView` with cached products. Turn WiFi on; watch the silent refresh and the sales chart hydrate.
2. **Optimistic sale.** Record a sale in `ProductDetailView`. Home stats grid and Analytics donut update instantly even before the network round-trip finishes. Kill WiFi and repeat; the error banner says "Venta guardada localmente".
3. **AI scan.** Open `ScanView`, point at a Colombian product with visible label (e.g., Colombiana 400 ml). Show the `analyzing` state, then the pre-filled `AddProductView` with `source: .claude` confidence.
4. **Barcode fallback to Open Food Facts.** Scan an unknown barcode; see `OpenFoodFactsProduct` data populate the form.
5. **Analytics time-range.** Cycle through 7d / 30d / 90d / 1y in `AnalyticsView`, observing the line chart reflow.
6. **Export.** Tap the export icon, choose "Excel (CSV)"; the share sheet appears with a file saved to temp. AirDrop it to a Mac and open it in Numbers.
7. **Logout hygiene.** Log out and log back in with a different account; no data leaks between accounts thanks to `PersistenceService.clearAllData()` + `.userDidLogout` observers.

**Code files as evidence for each technical claim.**
- Offline-first: `ProductRepository.fetchProducts`, `AnalyticsRepository.fetchDashboard`, `AlertRepository.fetchAlerts`.
- Optimistic updates: `InventoryViewModel.recordSale`, `updateProduct`, `addProduct`, `deleteProduct`.
- DTO isolation: `ProductDTO.toDomain()`, `UUID(deterministicFrom:)`, `UUID.apiString`.
- Auth hybrid flow: `AuthRepository.login`, `signInWithOAuth`, `restoreSession`.
- 3-tier AI: `AIRecognitionService.analyze`, `analyzeWithClaude`, `analyzeWithOpenAI`, `analyzeWithVision`.
- 401 interception: `APIClient.rawRequest` posts `.authTokenExpired`; `AuthViewModel.handleTokenExpired`.
- Charts recompute: `AnalyticsViewModel.recomputeFromLocalProducts`, `.inventoryDidChange` observer.
- Export: `ReportExporter.generateCSV` / `generatePDF`, `AnalyticsViewModel.presentShareSheet`.
- Security: `AuthViewModel.isValidEmail` / `isValidPassword` / `sendPasswordReset` rate limiter; `OpenFoodFactsRepository.lookup` input sanitization.

---

## 9. Ethics / Limitations / Future Work

**Current technical limitations.**
- The synthetic sales-trend fallback (`generateFallbackSalesData`) exists to avoid an empty chart in demo accounts, but it is still synthetic data. The chart displays real data only when `/analytics/sales-trend` returns non-empty results; Sprint 3 should replace the synthetic curve with an explicit empty state when the account has `<N` real sales, rather than any demo curve.
- Purchase-list persistence is local; `POST /restock/purchase-lists` is wired in `APIConfig` but not yet used by the ViewModel.
- Audit log is local-only (1000-event ring buffer); it does not flush to `/audit/logs` yet.
- Cycle-count, reservations, batches, and variants endpoints are declared in `APIConfig.APIEndpoint` but the corresponding views / ViewModels are pending.
- Language settings UI is placeholder — only Spanish is available this sprint.
- OAuth is Google-only in the UI; `OAuthProviderID.microsoft` is implemented in `AuthRepository.signInWithOAuth` but not surfaced in `LoginView`.

**Known tradeoffs.**
- **No rollback on optimistic writes.** This improves UX under flaky networks at the cost of possible silent divergence if the backend rejects a write. We consider this acceptable given the target user (a shopkeeper physically holding the stock), but a "pending sync" indicator could be added to reveal the divergence.
- **Client-side computation of stock/category charts.** The user sees their own edits instantly, but a multi-device user (e.g., two employees on two iPhones) will see divergent charts until each device refreshes. Sprint 3 will add push-driven invalidation.
- **Deterministic UUIDs from strings.** The `UUID(deterministicFrom:)` helper is a pragmatic bridge, not a cryptographic hash. Collisions are theoretically possible; in practice, collisions on Firestore-assigned UUIDs are negligible.

**Simulated / mock / pending.**
- Offline alert generation (`generateAlerts(for:)`) is a client-side simulation of what the backend would eventually emit; when both fire, backend alerts overwrite local ones at `loadData` time.
- The fallback sales series is explicitly synthetic and will be replaced or gated by a clear "demo data" label.
- `SettingsView` items "Idioma" and "Términos y Condiciones" are rendered as disabled placeholders with "próximamente".

**Planned for Sprint 3.**
- Replace synthetic sales trend with an explicit empty state.
- Wire purchase-list persistence and cycle-count flows.
- Flush audit trail to the backend.
- Add unit tests for every repository via the existing `*Protocol` interfaces.
- Add Microsoft and Apple OAuth providers to `LoginView`.
- Surface a "pending sync" indicator on optimistic writes.

**Ethical considerations.**
- **AI recognition accuracy.** Product names and suggested prices returned by Claude/OpenAI Vision are suggestions, never authoritative. `AIProductResult.confidence` is surfaced to the user so they can choose whether to trust it; the source tier (`.claude` / `.openAI` / `.onDevice`) is displayed as well. The user always confirms the product in `AddProductView` before saving.
- **Privacy.** Product images are sent to Anthropic / OpenAI only when the corresponding API key is configured; otherwise, recognition is fully on-device via Apple Vision. Camera and photo-library permissions are declared in `project.yml` with Spanish user-facing explanations.
- **Account enumeration.** The login and password-reset flows deliberately refuse to disclose whether an account exists.
- **Multi-tenant isolation.** `X-Store-Id` is attached globally and cleared on logout; combined with `PersistenceService.clearAllData()`, this ensures no data from a previous account persists for the next user of the same device.
- **Data retention.** The local audit log is capped at 1000 events. On logout, all cached product/alert/order/supplier data is deleted from disk.


