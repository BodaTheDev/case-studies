# Alkayyif: a NestJS e-commerce backend with a single SKU model, a self-healing cart and coffee subscriptions

Alkayyif is a production e-commerce backend for a bilingual (Arabic and English) specialty coffee and brewing equipment store. I designed and built the backend in NestJS, TypeScript, MongoDB and Redis: a multi-variant product catalog, a self-healing shopping cart, atomic checkout with stock control, and recurring coffee subscriptions.

*Employer project. This write-up covers design and decisions only. It contains no source code and no real data.*

## Summary

I delivered this in about three months as the only backend engineer, and I owned the backend end to end: data model, APIs, authentication, cart and checkout logic, subscriptions, invoices and deployment setup. I did not work on the frontend. The store sells coffee that customers customize (roast, weight, grind) next to simple items such as brewing tools, and it lets customers subscribe to repeat deliveries.

## The problem

Three groups needed different things from the same system.

- **Coffee buyers** wanted to choose roast level, bag size and grind, and add brewing equipment to the same order.
- **Regular drinkers** wanted to subscribe to a favorite variant at a discount, without reordering every cycle.
- **Store staff** needed control over stock for each variant, promotions, order stages and bilingual catalog content.

The hard part was keeping all of this consistent: prices and stock differ per bag size, carts stay open for days, and several customers can check out at the same moment.

## Solution and architecture

The backend is a modular monolith. Each business area (products, inventory, cart, orders, subscriptions, coupons, reviews, wishlist, users, auth) is its own module with clear boundaries. Requests pass through rate limiting, security headers and strict validation before reaching any logic. Catalog reads check a cache first and fall back to indexed database queries. A localization layer returns content in the language the caller asks for.

```mermaid
flowchart LR
    Storefront[Storefront] --> API[API]
    Admin[Admin dashboard] --> API
    API --> Auth[Auth and role guards]
    API --> Cache[(Cache and locks)]
    API --> Catalog[Catalog and tags]
    API --> Cart[Cart engine]
    API --> Orders[Order state machine]
    Scheduler[Daily subscription scheduler] --> Orders
    Catalog --> DB[(Database)]
    Cart --> DB
    Orders --> DB
    Orders --> Invoice[PDF invoice]
    Orders --> Mail[Email notifications]
```

At checkout the order engine locks the customer's checkout, deducts stock atomically, saves an immutable snapshot of the order's prices, creates any subscription schedules and clears the cart. Staff move orders from pending to processing, shipped and delivered, and the system streams a PDF invoice on request. A daily job turns due subscriptions into new orders and emails the customer and staff.

## The hardest problem: one SKU model for everything

Coffee comes in many combinations, while a brewing tool is a single item. If stock lives on the parent product, it breaks as soon as two bag sizes differ in price or availability. If every variant is sent in every list response, payloads grow and sorting by price gets wrong.

I considered three options:

1. Separate schemas for simple items and variable coffee. This duplicates logic across cart, inventory and orders.
2. A base price with option modifiers and stock per option label. This cannot describe the real physical bag.
3. Every purchasable combination is its own SKU, stock lives in a separate inventory collection indexed by SKU, and simple items get one default variant created automatically.

I chose the third. Cart, checkout, inventory and cancellation all work on one contract, with no "is this a simple product?" branching. Catalog lists return light cards with only the lowest starting price and an out-of-stock flag. The cart loads only the customer's selected SKU.

The cart then heals itself. Whenever it is read, it checks live stock and prices. If stock dropped while the customer was away, it lowers the quantity and flags the change. If an item sold out, it suggests in-stock alternatives from matching tags. At checkout, stock is deducted with atomic conditional updates. If one item in a multi-item order fails, everything already deducted is restored, so stock cannot go negative under concurrent orders.

## Key decisions and trade-offs

- **Cash on delivery at launch.** The client asked for it to avoid payment gateway costs in the early stage. I designed orders so a gateway can be added later without reshaping the order flow. The cost is that payment is not confirmed at order time, so customers can only cancel while an order is still pending.
- **One SKU model for all products.** Gain: one uniform path through cart, stock and orders. Cost: simple products carry a one-item variant list, so product creation needs smart ingestion logic.
- **Read-time cart enrichment.** Gain: the cart never shows a stale price or stock level. Cost: each cart read does batch lookups.
- **Pre-computed filter metadata.** Gain: storefront filters read one small document instead of aggregating on every request. Cost: product changes must trigger a sync step.
- **PDF invoices drawn in code.** Gain: invoices stream fast, with no headless browser in the deployment image. Cost: layout is coded by hand and uses simple English typography to avoid right-to-left shaping complexity.

## What I would improve next

- Move transactional emails to background jobs with automatic retries, so API speed does not depend on the mail provider.
- Add a payment gateway behind the existing order flow once the business is ready for online payment.
- Add automated test and build checks on every change.
- Add dashboards and alerts for orders, stock and subscription runs.

## Tech stack

Node.js, NestJS, TypeScript, MongoDB with Mongoose, Redis (caching, rate limiting, checkout locks), JWT authentication with role-based access, class-validator and Joi validation, PDFKit, NestJS Schedule, Nodemailer, Pino logging, Swagger/OpenAPI, Jest and Supertest, Docker.
