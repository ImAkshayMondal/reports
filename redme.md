yourcart_analize 06-01-2025 1st

# Project Deep Audit Report

**Project:** YourCart.In E-Commerce Platform  
**Audit Date:** January 6, 2026  
**Scope:** Full-stack (React + TypeScript Frontend / PHP + MySQL Backend)  
**Type:** Read-Only Technical Audit

---

## ✅ Correctly Implemented

### Authentication & Security

- **JWT Authentication** → Proper implementation using Firebase PHP-JWT with access/refresh token pattern
- **Password Hashing** → Uses `PASSWORD_BCRYPT` with `password_hash()` and `password_verify()`
- **Prepared Statements** → PDO prepared statements used consistently throughout (no SQL injection via parameters)
- **User Enumeration Prevention** → Login returns generic "Invalid email or password" message
- **Forgot Password Protection** → Returns same response regardless of email existence
- **Token Blacklisting** → Refresh token revocation mechanism implemented correctly
- **File Upload Security** → MIME type verification, extension whitelist, size limits in `FileUpload.php`
- **Row Locking** → `SELECT FOR UPDATE` used for license assignment to prevent race conditions
- **Rate Limiting** → File-based rate limiting implemented for login, register, forgot-password endpoints

### Frontend Architecture

- **Session Expiry Handling** → Proper event-based system with cross-tab logout synchronization via `storage` event
- **Token Refresh** → Proactive token refresh 5 minutes before expiry
- **Context Hierarchy** → Well-structured: Theme → Toast → Auth → Store → Cart
- **Error Boundary** → Global ErrorBoundary component wrapping entire app
- **Type Safety** → Comprehensive TypeScript interfaces in `types.ts`
- **Pagination Component** → Reusable with URL parameter synchronization
- **Dark Mode** → System-aware with manual toggle, persisted to localStorage
- **Responsive Design** → Mobile-first approach with adaptive layouts

### Backend Architecture

- **Response Standardization** → `Response` class provides consistent API responses
- **Audit Logging** → Comprehensive audit logging with `AuditLogger` class
- **Settings Cache** → `SettingsCache` class reduces database queries
- **CORS Handling** → Centralized CORS handling with origin validation
- **Environment Validation** → Production mode enforces strong JWT secret
- **Transaction Support** → Database transactions used for multi-step operations

### Database Design

- **Proper Indexing** → Good indexes on `orders`, `products`, `licenses` tables
- **Foreign Key Constraints** → Proper referential integrity with ON DELETE CASCADE/SET NULL
- **Unique Constraints** → Proper unique keys on `email`, `slug`, `code` fields
- **Soft Delete Pattern** → `is_archived` column used for products and categories

---

## ❌ Missing Implementations

| Item                                           | Where It Should Exist                                              | Impact                                                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **CSRF Protection Enforcement**                | All state-changing API endpoints                                   | HIGH - CSRF class exists in `core/CSRF.php` but is never called in any endpoint                |
| **AI Endpoint Authentication**                 | `api/ai.php`                                                       | HIGH - Completely public, allows anyone to consume API credits                                 |
| **AI Endpoint Rate Limiting**                  | `api/ai.php`                                                       | HIGH - No rate limiting, vulnerable to abuse/DoS                                               |
| **Bulk Order Status Update**                   | `api/orders.php`                                                   | MEDIUM - Frontend expects bulk updates but backend only supports single order PUT              |
| **Customer `notes` Field in Response**         | `api/customers.php`                                                | MEDIUM - Interface expects `notes` but backend `formatCustomerForFrontend()` doesn't return it |
| **Newsletter UI**                              | Frontend - no visible subscription form                            | LOW - `api/newsletter.php` exists but no frontend consumer                                     |
| **Order Tracking Page**                        | Frontend - `TrackOrder.tsx` exists but may need integration review | LOW - `api/track.php` endpoint available                                                       |
| **Product `gallery` in Frontend Type**         | `frontend/src/types.ts`                                            | LOW - Backend returns `gallery` array but not in Product interface                             |
| **Review `verifiedPurchase` in Frontend Type** | `frontend/src/types.ts`                                            | LOW - Backend returns this field but missing from Review interface                             |

---

## ⚠️ Bugs / Incorrect Behavior

| Issue                                     | Affected File(s)                                           | Reason                                                                                                          |
| ----------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Hardcoded Default JWT Secret**          | `backend/config/env.php` (line 144)                        | Default secret `your_secret_key_here_change_this_in_production` will be used if no env var is set               |
| **Password Strength Threshold Incorrect** | `backend/api/auth.php`                                     | Checks `$strengthResult['score'] < 2` but score is 0-100, should check against 40+                              |
| **IP Spoofing Vulnerability**             | `backend/core/Security.php` (lines 341-347)                | `getClientIp()` trusts X-Forwarded-For without checking trusted proxies                                         |
| **IP Spoofing in Rate Limiter**           | `backend/core/RateLimiter.php` (lines 53-56)               | Trusts HTTP_X_FORWARDED_FOR without validation                                                                  |
| **Order POST Allows Unauthenticated**     | `backend/api/orders.php`                                   | `$user = $auth->validateToken()` can return false but order still created for "guest" without proper validation |
| **SSL Verification Disabled in Dev**      | `backend/api/ai.php` (lines 85-92)                         | SSL verification disabled in development mode - MitM vulnerability                                              |
| **Misleading Cart Quantity Buttons**      | `frontend/src/context/CartContext.tsx`                     | UI shows +/- buttons that only show toast message instead of actually changing quantity                         |
| **Email Enumeration in Track**            | `backend/api/track.php` (lines 28-55)                      | Track endpoint confirms if an order exists for a given email                                                    |
| **Incomplete DELETE Handlers**            | `api/licenses.php`, `api/coupons.php`, `api/templates.php` | DELETE case implementations appear truncated in some files                                                      |

---

## 🔁 Loopful / Redundant Logic

| Description                              | Locations                                                       | Why It Is Inefficient/Risky                                                                                      |
| ---------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Product Image Fetch in Loop**          | `backend/api/products.php` (GET list handler)                   | Pre-fetching product images in batch query would be more efficient                                               |
| **Database Connection Pattern Repeated** | All files in `backend/api/*.php`                                | `$db = $database->connect(); if ($db === null)` pattern repeated in every single API file - should use bootstrap |
| **IP Retrieval Logic Duplicated**        | `Security.php`, `RateLimiter.php`, `auth.php`, `newsletter.php` | Same IP detection logic implemented differently in 4+ places                                                     |
| **No Pagination for Admin Lists**        | `api/licenses.php`, `api/coupons.php`                           | Admin endpoints return ALL records without pagination - performance issue at scale                               |

---

## 🧩 Duplicate Code

| Description                       | Locations                                                                                                                           | What Should Be Shared                                                                |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Price Formatting Function**     | `Checkout.tsx`, `CartDrawer.tsx`, `ProductCard.tsx`, `ProductDetail.tsx`, `Store.tsx`, `Wishlist.tsx`, `Orders.tsx`, `Products.tsx` | Extract to `utils/formatPrice.ts` - function duplicated 8+ times                     |
| **`isAdminRoute()` Helper**       | `CartContext.tsx` (line 14-16), `StoreContext.tsx` (line 14-16)                                                                     | Move to `utils/routeHelpers.ts` - exact same function in both files                  |
| **`getAuthToken()` Helper**       | `AuthContext.tsx` and inline in multiple components                                                                                 | Should use centralized helper from AuthContext                                       |
| **Product INSERT/UPDATE Queries** | `backend/api/products.php`                                                                                                          | Product INSERT and UPDATE queries nearly identical - should use shared field builder |
| **Order Details Fetching**        | `backend/api/orders.php`                                                                                                            | Order details fetching duplicated in PUT handler                                     |

---

## 🎨 Missing or Incomplete UI

| Feature                                        | Expected Screen/Component   | Current Behavior                                                                           |
| ---------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------ |
| **Newsletter Subscription Form**               | Footer or dedicated section | No visible subscription UI despite `api/newsletter.php` endpoint                           |
| **Guest to Account Linking**                   | Post-checkout flow          | Guest users cannot link their order to a newly created account                             |
| **Email Verification Requirement at Checkout** | Checkout page               | Users with unverified emails can complete checkout for digital products                    |
| **Coupon Category/Product Applicability**      | Admin Coupons page          | Frontend has `applicableCategories` and `applicableProducts` fields but no UI to configure |
| **Product Gallery Management**                 | Admin Products page         | Backend supports `gallery` JSON array but no admin UI to manage multiple images            |
| **Review `verifiedPurchase` Badge**            | Product reviews display     | Backend tracks verified purchases but no visual indicator in review cards                  |
| **Order Tracking by Email**                    | Track Order page            | `TrackOrder.tsx` exists but integration with `track.php` needs verification                |

---

## 🔄 Frontend vs Backend Mismatches

| Description                                            | Frontend File                                              | Backend File                                                      | Impact                                                         |
| ------------------------------------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------- |
| **Hardcoded API Base URL**                             | `constants.ts` (`BASE_URL = 'http://localhost:8000/api/'`) | N/A                                                               | Should use environment variable `import.meta.env.VITE_API_URL` |
| **Phone Validation Mismatch**                          | `Checkout.tsx` validates `/^[6-9]\d{9}$/` (India 10-digit) | `api/orders.php` only validates max length (20 chars)             | Inconsistent validation - backend more permissive              |
| **Password Strength Sync Issue**                       | `Auth.tsx` shows strength indicator (visual only)          | `api/auth.php` enforces strength with incorrect threshold         | Frontend may allow weak passwords backend will reject          |
| **Coupon `applicableCategories`/`applicableProducts`** | `types.ts` defines these fields                            | `api/coupons.php` - no filtering logic                            | Frontend expects feature backend doesn't implement             |
| **Review `productSlug` Field**                         | `types.ts` - Review interface has `productSlug`            | `api/reviews.php` - `formatReview()` doesn't return `productSlug` | Optional field never populated                                 |
| **Bulk Delete for Coupons**                            | Admin uses `?ids=` query parameter                         | `api/coupons.php` DELETE handler may not support bulk             | Potential 404/error on bulk delete                             |
| **`email_resend.php` vs Auth Action**                  | Frontend uses `auth.php?action=resend-verification`        | Both endpoints exist but different patterns                       | Unused duplicate endpoint                                      |

---

## 🛠️ Fix-Only Improvements (Minimal)

| What to Improve                                      | Why                                                    | Where                                                                          |
| ---------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------ |
| **Enforce CSRF protection**                          | CSRF class exists but unused - security risk           | Call `CSRF::enforce()` in all POST/PUT/DELETE handlers                         |
| **Add authentication to AI endpoint**                | Public access allows abuse of API credits              | `api/ai.php` - require auth or strict rate limiting                            |
| **Fix password strength threshold**                  | Current check is meaningless (score is 0-100, not 0-4) | `api/auth.php` - change `< 2` to `< 40`                                        |
| **Consolidate IP detection**                         | Inconsistent implementations create security gaps      | Use `RateLimiter::getClientId()` pattern everywhere                            |
| **Extract price formatter**                          | 8+ duplications across frontend                        | Create `utils/formatPrice.ts` and import everywhere                            |
| **Extract `isAdminRoute()` helper**                  | Duplicated in 2 context files                          | Move to `utils/routeHelpers.ts`                                                |
| **Add pagination to admin license/coupon endpoints** | No pagination causes performance issues at scale       | `api/licenses.php`, `api/coupons.php`                                          |
| **Remove misleading quantity buttons**               | Shows controls that don't work                         | `CartContext.tsx` - remove +/- or implement functionality                      |
| **Use environment variable for API URL**             | Hardcoded localhost breaks production                  | `constants.ts` - use `import.meta.env.VITE_API_URL`                            |
| **Add `notes` to customer response**                 | Interface expects it, backend doesn't return it        | `api/customers.php` - add `notes` to `formatCustomerForFrontend()`             |
| **Complete truncated DELETE handlers**               | Some DELETE cases appear incomplete                    | Review and complete `api/licenses.php`, `api/coupons.php`, `api/templates.php` |

---

## 📊 Database Considerations

### Missing Index Suggestions (Based on Query Patterns)

- `orders(user_id, created_at)` - for user order history queries
- `order_items(order_id, product_id)` - for order item lookups
- `licenses(product_id, status)` - for available license queries
- `reviews(product_id, status)` - for approved reviews by product

### Table Verification Required

All referenced tables exist in `database.sql`:

- ✅ `coupon_usage` - exists
- ✅ `email_templates` - exists
- ✅ `refresh_token_blacklist` - exists
- ✅ `newsletter_subscribers` - exists

---

## 📋 Security Summary

| Category            | Count                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------- |
| **Critical Issues** | 4 (JWT default secret, AI endpoint public, AI no rate limit, CSRF unused)             |
| **High Severity**   | 5 (SSL disabled in dev, IP spoofing x3, weak ticket auth)                             |
| **Medium Severity** | 6 (inadequate sanitization, search patterns, rate limit bypass, missing CA bundle)    |
| **Low Severity**    | 3 (info disclosure in health endpoint, partial key exposure, missing MIME validation) |

---

## 🎯 Priority Matrix

### Immediate (Before Production)

1. Remove or change default JWT secret
2. Add authentication to AI endpoint
3. Enforce CSRF protection on all state-changing endpoints
4. Fix IP spoofing vulnerabilities

### Short-Term (Within Sprint)

1. Fix password strength validation threshold
2. Add pagination to admin endpoints
3. Extract duplicate code (price formatter, admin route helper)
4. Complete truncated DELETE handlers

### Medium-Term (Backlog)

1. Implement coupon category/product applicability or remove from types
2. Add product gallery management UI
3. Add newsletter subscription UI
4. Implement guest-to-account order linking

---

_End of Audit Report_
