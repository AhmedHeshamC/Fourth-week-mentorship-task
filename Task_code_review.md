# DigiPay Codebase Quality Review Report


## 1. CORRECTNESS


| # | Issue | File | Line |
|---|-------|------|------|
| 1 | **No authentication on API routes** — both `/api/v1/webhooks` and `/api/v1/payouts/xml` are completely unprotected | `routes/api.php` | 20-24 |
| 2 | **References non-existent `App\Models\Payout`** in NotificationDispatcher when sending payout notifications | `NotificationDispatcher.php` | 134-136 |
| 3 | **Parser key mismatch** — `AcmeParser` returns `'reference'` key but `ProcessWebhookJob` expects `'bankReference'` | `AcmeParser.php` | 68-73 |
| 4 | **Wrong HTTP status code** — returns `422` for unknown bank providers; `400 Bad Request` is semantically correct | `WebhookController.php` | 29 |
| 5 | **Missing null validation** on parsed fields before creating transactions — `amount` and `bank_reference` could be null | `ProcessWebhookJob.php` | 71-80 |
| 6 | **Wallet ID hardcoded as `1`** in 4+ locations — no dynamic wallet resolution | `PayoutController.php`, `ProcessWebhookJob.php` | 55, 72, 143, 168 |


---

## 2. RELIABILITY 


| # | Issue | File | Line |
|---|-------|------|------|
| 1 | **No database transactions** — `ProcessWebhookJob` loops creating transactions without wrapping in `DB::transaction()`. A mid-loop failure leaves partial state | `ProcessWebhookJob.php` | 71-85 |
| 2 | **Race condition in balance calculation** — `updateWalletBalance()` recalculates from ALL transactions using `SUM()`. Two concurrent jobs will overwrite each other's balance | `ProcessWebhookJob.php` | 166-186 |
| 3 | **No negative balance constraint** — wallet allows overdrafts at database level | `Wallet` model / migration | — |
| 4 | **No retry/circuit-breaker for email sending** — `EmailSender` calls `Mail::raw()` without any failure recovery | `EmailSender.php` | 35-38 |
| 5 | **Inconsistent error handling across senders** — `PushSender` catches and logs failures silently; `EmailSender` re-throws exceptions. Consumers get different behaviors per channel | `PushSender.php` vs `EmailSender.php` | 44-57 |
| 6 | **Unbounded payload reading** — `$request->getContent()` with no size limit; large payloads could exhaust memory | `WebhookController.php` | 33 |
| 7 | **Metadata parsing assumes well-formed input** — `PayTechParser` loops key-value pairs but doesn't guard against malformed data | `PayTechParser.php` | 95-101 |


---

## 3. USABILITY 


| # | Issue | File | Line |
|---|-------|------|------|
| 1 | **Inconsistent response formats** — `PayoutController` returns raw XML; `WebhookController` returns plain text strings. No standardized JSON API format | Both controllers | — |
| 2 | **Validation errors return plain text** — should return `422` with structured JSON error details (field-level) | `PayoutController.php` | 30-32 |
| 3 | **No API documentation** — no Swagger/OpenAPI specs, no Postman collection, no inline API docs | — | — |
| 4 | **No pagination** — while no list endpoints exist yet, the pattern doesn't prepare for it | — | — |
| 5 | **Mixed naming conventions** — route params use `bankName` (camelCase), validation uses `bank` (snake_case), DB fields are snake_case | `WebhookController.php` | 21 |
| 6 | **Generic error messages** — `'Validation error'` and `'Unknown bank provider'` don't tell consumers what's wrong or how to fix it | `WebhookController.php` | 29, 46 |


---

## 4. MAINTAINABILITY 


| # | Issue | File | Line |
|---|-------|------|------|
| 1 | **Business logic in controllers** — XML generation, notification dispatch, and wallet lookups all happen directly in `PayoutController` | `PayoutController.php` | 37-59 |
| 2 | **No Form Request classes** — validation is inline in controllers instead of dedicated `StorePayoutRequest`, `StoreWebhookRequest` | Both controllers | — |
| 3 | **Hardcoded values** — wallet ID `1`, currency `'USD'`, email recipient scattered across files | `PayoutController.php:55`, `NotificationDispatcher.php:65` | — |
| 4 | **No API Resource classes** — direct model serialization means no consistent response shape | — | — |
| 5 | **Tight coupling** — controllers instantiate models directly (`Wallet::find(1)`) instead of using dependency injection | `PayoutController.php` | 55 |
| 6 | **Duplicated code in parsers** — `AcmeParser` and `PayTechParser` share similar multi-line parsing structure without a base class | Both parsers | 24-40 |
| 7 | **Duplicated notification record creation** — all three senders (Email, SMS, Push) create DB records independently | All senders | — |


---

## 5. PORTABILITY 


| # | Issue | File | Line |
|---|-------|------|------|
| 1 | **Hardcoded wallet ID** — `Wallet::find(1)` assumes a specific database state | Multiple files | — |
| 2 | **Hardcoded currency `'USD'`** — not configurable per environment | `NotificationDispatcher.php` | 65 |
| 3 | **No environment config** for default wallet, currency, or notification settings | — | — |
| 4 | **SQLite in testing, MySQL implied in production** — query differences could cause subtle bugs | `.env.example`, migrations | — |


---

## 6. EFFICIENCY 


| # | Issue | File | Line |
|---|-------|------|------|
| 1 | **Full balance recalculation on every transaction** — `SUM()` over all transactions instead of incremental `UPDATE wallet SET balance = balance + X` | `ProcessWebhookJob.php` | 175-186 |
| 2 | **Two separate queries for credits/debits** — could be a single conditional `SUM(CASE WHEN type='credit' THEN amount ELSE -amount END)` | `ProcessWebhookJob.php` | 175-177 |
| 3 | **Missing database indexes** — `webhook_calls.bank_provider`, `webhook_calls.status`, `webhook_calls.created_at` are frequently queried but unindexed | Webhook calls migration | — |
| 4 | **No caching** — wallet balance, parser factory results, and configuration values are queried from DB on every request | — | — |
| 5 | **No query optimization** — no eager loading patterns, no chunked processing for bulk operations | `ProcessWebhookJob.php` | — |
| 6 | **Unbounded payload in memory** — no size limit on webhook payload reading | `WebhookController.php` | 33 |

---

## 7. REUSABILITY 


| # | Issue | File | Line |
|---|-------|------|------|
| 1 | **No base NotificationSender** — all 3 senders duplicate notification record creation, status marking, and error handling | All senders | — |
| 2 | **No base Parser** — `AcmeParser` and `PayTechParser` share structure without a shared abstract class | Both parsers | — |
| 3 | **No WalletService/Repository** — wallet access logic scattered across controllers and jobs | Multiple files | — |
| 4 | **No Form Request classes** — validation logic not reusable | Both controllers | — |
| 5 | **No API Resource classes** — response formatting not reusable | — | — |
| 6 | **Empty base Controller** — no shared functionality for common controller patterns | `Controller.php` | — |



---

# Adapter Pattern Payment System - review

## 1. Correctness Violations

**PaymentRequest DTO is never consumed by PaymentProcessor** (`PaymentProcessor.php:12`)
The BRD (Story 3) specifies the Builder creates a `PaymentRequest` to be "passed to the Adapter." But `PaymentProcessor::processPayment(float $amount): bool` only accepts a `float`. The `PaymentRequest` object — with its currency, description, customerId, metadata — is built and then has nowhere to go. The Builder and Adapter/Factory patterns are **disconnected**.

**Missing `PaymentService` client** (BRD Section 3)
The BRD's architecture table defines `PaymentService` as "The core logic that only talks to the Interface." This class does not exist. The component that ties Factory + Builder + Adapter together was never implemented.

**Builder allows $0.00 payments** (`PaymentRequestBuilder.php:192`)
Validation rejects negative amounts but allows `0.0`. A $0.00 payment is semantically invalid in any real payment system. The PayPal processor would reject it (`$amount > 0` returns false), but the Builder itself doesn't prevent it.

**PaymentRequest DTO has no constructor validation** (`PaymentRequest.php:30`)
Anyone can `new PaymentRequest(amount: -500, currency: 'X')` directly, bypassing the Builder's validation. The DTO trusts callers entirely. Since the class docblock says "immutable data structure," it should also be self-validating at construction time.

---

## 2. Reliability Violations

**No error context on payment failure** (`StripeAdapter.php:51`)
When a payment fails, the adapter returns `false` with zero diagnostic information. No error code, no message, no exception. A caller cannot distinguish between "insufficient funds," "network timeout," or "invalid card." For real payment processing, this is a significant reliability gap.

**StripeSDK simulation hides failure modes** (`StripeSDK.php:31`)
The mock always returns the input amount, meaning it always "succeeds." The only failure test coverage comes from a manually mocked test (`StripeAdapterTest.php:117`). Real failure scenarios — network errors, declined cards, rate limits — have no test coverage at all.

**No logging mechanism** — None of the payment classes log anything. In production, silent `false` returns with no audit trail make debugging payment failures extremely difficult.

---

## 3. Usability Violations

**PaymentProcessor interface is too thin for real use** (`PaymentProcessor.php:12`)
A single method `processPayment(float $amount): bool` is all there is. Real payment workflows need: refund, status query, payment ID retrieval, currency specification. The interface cannot be used as-is for any real payment scenario.

**Factory is purely static — no dependency injection** (`PaymentGatewayFactory.php:49`)
`getProcessor()` is a static method. This prevents:
- Injecting configured SDK instances (API keys, environment URLs)
- Replacing processors in tests without modifying the factory
- Using Laravel's service container for configuration

**No integration between Builder and Processor** — A developer using this code would build a `PaymentRequest` with currency and metadata, then have to manually extract `$request->getAmount()` and pass only that float to the processor. The other fields are silently discarded.

---

## 4. Maintainability Violations

**Factory violates Open/Closed Principle** (`PaymentGatewayFactory.php:63-67`)
Adding a new payment provider requires editing the `match` statement in `getProcessor()`, adding a new constant, and adding a new private factory method. A registry-based approach would let new providers register themselves without modifying the factory.

**Tight coupling to concrete StripeSDK** (`StripeAdapter.php:30`, `PaymentGatewayFactory.php:82`)
`StripeAdapter` type-hints the concrete `StripeSDK` class rather than an interface. If the Stripe SDK changes its class name or structure, both the Adapter and Factory need editing. An interface would decouple them.

**No API configuration path** — `StripeSDK` accepts no constructor arguments. In a real system, API keys, endpoints, timeouts, and retry strategies would need to be injected. The current design has no extension point for this.

---

## 5. Portability Violations

**Hardcoded to Laravel namespace structure** (`App\Payment\*`)
The payment code is namespaced under `App\Payment\`, making it non-portable to other PHP projects without restructuring. A standalone package namespace (e.g., `PaymentGateway\`) would be more portable.

**PHP 8.2+ only features** — Named arguments, `match` expressions, constructor property promotion, and union types (`?string`) lock the code to PHP 8.0+. This is a minor concern since PHP 8.2 is standard, but worth noting for environments stuck on older versions.

---

## 6. Efficiency Violations

**Factory creates new instances on every call** (`PaymentGatewayFactory.php:49`)
Each `getProcessor('stripe')` call creates a new `StripeSDK` + `StripeAdapter`. In a real application processing thousands of payments, this means thousands of SDK instantiations. A cached/resolved instance would be more efficient.

**No lazy initialization** — All dependencies are eagerly constructed. For a system that might support 10+ gateways but only use 1-2 per session, this wastes memory and initialization time.

---

## 7. Reusability Violations

**PaymentProcessor interface is not reusable beyond this project** — With only `processPayment(float): bool`, it can't support refunds, recurring payments, authorization/capture flows, or partial charges. Any real payment system would outgrow it immediately.

**StripeAdapter coupled to concrete class, not interface** (`StripeAdapter.php:30`)
The adapter takes `StripeSDK` (a concrete class) instead of a `StripeSDKInterface`. This means you can't reuse the adapter with a different Stripe SDK version or a test double that doesn't extend the concrete class.

**PaymentRequest metadata is untyped** (`PaymentRequest.php:29`)
`?array $metadata` has no type constraints on keys or values. Any caller can put anything in there. For safe serialization to payment APIs, this should at minimum be `array<string, mixed>` with documented constraints.

---

# Builder Pattern Codebase - review

## 1. Correctness Violations

**`empty()` used for validation — rejects valid values**
`app/Builders/ProductBuilder.php:45` — `empty($this->data[$field])` treats `"0"` as empty. A product named `"0"` or SKU `"0"` would be incorrectly rejected. This is a real correctness bug.

**Migration `down()` doesn't drop pivot table**
`database/migrations/2026_02_28_180741_create_products_table.php:37` — `down()` drops `products` but not `product_shipping_method`. On rollback in MySQL (with FK enforcement), this would error. The pivot table is orphaned.

**No validation on shipping method ID existence before `sync()`**
`app/Builders/ProductBuilder.php:56` — Invalid shipping IDs are only caught by a raw database constraint error at `sync()` time. The caller gets a generic `QueryException`, not a meaningful domain error.

## 2. Reliability Violations

**Generic `Exception` thrown instead of domain-specific exception**
`app/Builders/ProductBuilder.php:46` — `throw new Exception(...)` makes it impossible for callers to distinguish builder validation failures from other exceptions. Should use a custom exception (e.g., `ProductBuildException`).

**No graceful handling for duplicate SKU**
The `sku` column has a unique constraint, but `ProductBuilder::build()` doesn't catch the `QueryException`. A duplicate SKU produces a raw database error message, not a user-friendly one.

**Demo command has no error handling for database state**
`app/Console/Commands/DemoProductBuilder.php:25-26` — `ShippingMethod::create()` is called without try/catch. If the database isn't set up or constraints fail, the command crashes with an unhandled exception and no user guidance.

## 3. Maintainability Violations

**Required fields are a magic array in `build()`**
`app/Builders/ProductBuilder.php:43` — `['name', 'sku', 'variants']` is hardcoded. Adding a new required field requires remembering to update this array — easy to forget and no test will catch it until runtime.

**Pivot table created inside the products migration**
`database/migrations/2026_02_28_180741_create_products_table.php:25-29` — The `product_shipping_method` table is created in the same migration as `products`. These are separate concerns and should be separate migrations for independent rollback and clarity.

**No type validation on builder setter inputs**
`addVariants(array $variants)` accepts any array — including empty arrays, non-associative arrays, or nested arrays. Validation is deferred to runtime/database rather than failing fast at the setter.

## 4. Efficiency Violations

**`build()` always eager-loads shipping methods**
`app/Builders/ProductBuilder.php:59` — `$product->load('shippingMethods')` runs an extra query every time, even if the caller doesn't need shipping methods.

**No database indexes beyond `sku`**
The `products` table has no index on `name`. If search/filter queries are added, they'll be full table scans. The `variants` JSON column also has no index support.

## 5. Reusability Violations

**Builder is tightly coupled to the `Product` model**
`app/Builders/ProductBuilder.php:52` — Directly calls `Product::create()`. The builder pattern can't be reused or adapted for other models without rewriting.

**No builder interface/contract**
`ProductBuilder` has no interface, making it harder to swap implementations, mock in tests, or enforce a consistent builder API across the codebase.

## 6. Portability — No Significant Violations

Migrations use Laravel's schema builder (database-agnostic). The `.env.example` uses SQLite for development. No raw SQL or platform-specific code found. This is clean.

## 7. Usability — Not Applicable

This is a backend API/code exercise with no end-user interface beyond an Artisan command, so usability in the traditional sense doesn't apply.


