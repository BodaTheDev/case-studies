# Theqa: a Node.js rental marketplace backend with copy-on-write lease negotiation and split payments

Theqa is a real estate rental marketplace and digital lease backend. I designed and built it in Node.js, Express, MongoDB and Redis: owners list units with default lease terms, tenants negotiate their own terms without touching the public listing, and rent is paid online through marketplace split payments recorded in an immutable ledger.

*Employer project. This write-up covers design and decisions only. It contains no source code and no real data.*

## Summary

I built Theqa in about two months as a backend engineer and owned the backend end to end: the data model, authentication and roles, owner verification, property publishing with photos, the lease negotiation engine, payments and the ledger, notifications and the server setup. I did not work on the frontend, the mobile app or the product design.

## The problem

- **Tenants and owners** need to agree on rent, deposit and dates, and each tenant may want different terms for the same unit.
- **Owners** need to be verified before money is routed to them.
- **The platform** needed to take rent online without holding customers' money, which brings custody liability and manual payouts.

Two risks sat at the center. If a negotiation edits the property listing itself, one tenant's counter-offer changes the price every other visitor sees. And if the platform holds funds in a wallet, it becomes responsible for them.

## Solution and architecture

The backend is a layered Express application: routes, middleware, controllers, services and models. Every request passes authentication, role checks, multipart parsing and schema validation before reaching a controller, and controllers hand all business decisions to services. There are three roles: tenant, owner and admin. Ownership is taken from the authenticated token, never from request input, and contracts can only be read by their own tenant and owner.

```mermaid
flowchart LR
    Client[Client app] --> MW[Auth and validation middleware]
    MW --> Ctl[Controllers]
    Ctl --> Svc[Domain services]
    Svc --> DB[(Database)]
    Svc --> Queue[(Job queue)]
    Svc --> Pay[Payment provider]
    Pay -->|webhook| Svc
    Queue --> Worker[Notification worker]
    Worker --> Push[Push]
    Worker --> Mail[Email]
```

Owners upload verification documents, an admin approves them, and only then can the owner receive payouts. A property and its photos are published in a single request. A background worker sends push and email notifications at a controlled rate, so broadcasts never slow down API responses. The app runs clustered under a process manager across all cores.

## The hardest problem: negotiating lease terms without corrupting the listing

I needed many tenants to negotiate different rent, deposit and dates on the same unit, with strict turns, a full history, and a rented status that only appears after verified payment.

I considered these options:

1. Edit the terms on the property record. Simple, but it leaks one tenant's offer to everyone.
2. Give each negotiation its own copy of the terms (copy-on-write).

I chose the second. The property holds the default template. When a tenant starts, the service copies the default rent, deposit, frequency and duration into a separate draft contract. The draft moves through a turn-based state machine: submit, counter, accept or reject. The service refuses to let a party accept their own counter-offer, and every transition keeps the previous terms in an embedded history. A partial unique index means a tenant can have only one open negotiation per property, which stops spam at the database level.

## The second hard problem: taking rent without holding the money

I considered an internal wallet and marketplace split payments, and chose splits. When both sides agree, the tenant asks for a payment link. The backend checks the owner is verified, reads the current platform commission from settings, calculates the exact split between owner and platform, creates a split charge with the payment provider and writes an initiated entry in the ledger. When the provider's webhook arrives, the service asks the provider directly whether the charge was captured, checks the ledger so the same event is never processed twice, then activates the contract, marks the property rented and notifies both parties. The platform never holds the funds, and reporting stays complete through the ledger.

## Key decisions and trade-offs

- **Copy-on-write contracts.** Gain: listings stay clean and negotiations are isolated and auditable. Cost: more documents, and each contract carries its own history.
- **One open negotiation per tenant per property.** Gain: no duplicate requests. Cost: a tenant cannot run parallel offers on the same unit.
- **Split payments instead of a wallet.** Gain: no custody liability and automatic payouts. Cost: every owner must be verified and onboarded with the provider before anyone can pay for their units.
- **Verify payments with the provider, not the webhook alone.** Gain: spoofed notifications cannot activate a lease. Cost: an extra call to the provider on every webhook.
- **Single multipart request to publish a property.** Gain: a listing and its photos arrive together, with no orphaned uploads. Cost: custom middleware to parse nested JSON and map files into the body before validation.
- **Application on the host, data services in containers.** Gain: simple clustering and direct TLS handling. Cost: the runtime depends on host setup instead of one image.
- **Queue for notifications.** Gain: broadcasts never slow the API and retry with backoff. Cost: one more moving part to run.

## What I would improve next

- When one tenant pays and a unit becomes rented, automatically close or notify the other open negotiations on it.
- Stream recipients from the database in pages when preparing very large broadcasts, to keep memory flat.
- Add reporting for owners beyond earnings and occupancy.

## Tech stack

Node.js (ES modules), Express, MongoDB with Mongoose, Redis with BullMQ, Joi validation, Multer, JWT with role-based access, bcrypt, Firebase push, Nodemailer, marketplace split payments through a payment provider API, PM2 cluster, Docker.
