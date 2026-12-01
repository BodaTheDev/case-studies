# WeCare: a multi-school NestJS backend for real-time transit, cashless canteen wallets and live video

WeCare is a production backend for a school platform that covers student transport, a cashless canteen and school operations. I designed and built it in NestJS, TypeScript, MongoDB and Redis: real-time vehicle tracking over MQTT and WebSockets, NFC canteen wallets with transactional integrity, live onboard video, bilingual notifications and strict separation of data between schools.

*Employer project. This write-up covers design and decisions only. It contains no source code and no real data.*

## Summary

I delivered this backend in about three months as a backend engineer. I owned the backend end to end: the data model, APIs, real-time pipelines, authentication, canteen payments, notifications, background jobs, backups and the deployment pipeline. I did not work on the mobile apps or dashboards. The platform lets parents see where a school vehicle is and watch an authorized live camera, lets cashiers sell to students from a prepaid wallet, and lets school staff manage students, vehicles and announcements.

## The problem

Different people needed different things from one system.

- **Parents** wanted to know when a vehicle is close to home, and to feel safe about their child's journey.
- **Canteen staff and parents** wanted a fast checkout at the register, with spending limits parents control and restrictions on certain items.
- **School staff** needed to manage their own school only, in Arabic or English, with notifications and reports.
- **The platform owner** needed many schools on one system, with no data leaking between them, and hosting costs that stay low.

The hard parts were real-time load at peak hours, money correctness, and isolation between schools.

## Solution and architecture

The backend is a modular NestJS application, split by business area: school and fleet administration, canteen and wallets, trip tracking, live video integration, academics, subscriptions and billing, notifications, analytics, maintenance jobs, and identity and access control. Roles (platform admin, school admin, cashier, driver, parent, student) are enforced by guards. School staff only ever see their own school: every school-scoped query and every real-time room is filtered by the institution tied to their account.

```mermaid
flowchart LR
    Vehicle[Vehicle app] -->|telemetry| Broker[Message broker]
    Broker --> API[API]
    Dashboards[Admin dashboards] <-->|live updates| API
    Parents[Parent app] --> API
    Cashier[Canteen register] --> API
    API --> Auth[Auth and role guards]
    API --> Cache[(Cache and geo index)]
    API --> DB[(Database)]
    API --> Media[Media streaming engine]
    Jobs[Background workers] --> DB
    Jobs --> Backup[(Off-site backup storage)]
    API --> Push[Push and email notifications]
```

Vehicle telemetry arrives over a lightweight message broker and is pushed to dashboards over WebSockets. Canteen purchases run as database transactions. A media streaming engine delivers live camera video, and the backend decides who may watch. Background workers handle cleanup, year-end archiving and backups. Process clustering and automated zero-downtime deployments keep releases uneventful.

## The hardest problem: live proximity alerts without crushing the database

Parents need an alert when the vehicle is near their child's stop. Running a distance query against every student home on every location update would overload the database in the morning rush. Vehicles also lose connection or apps crash, which leaves "ghost trips" on live maps.

I considered three options:

1. Query the database for nearby students on each location update. Simple, but it scales badly.
2. Pre-compute fixed stops. This breaks when routes or assignments change.
3. Load the assigned students' home locations into an in-memory geospatial index when a trip starts, and search that index on each update.

I chose the third. At trip start, the backend loads the trip's student locations into the cache. Each location update is accepted only for an active trip, broadcast to that school's live room, and checked against the in-memory index. Each family gets one approaching alert. The database stays out of the hot path.

For ghost trips I did not rely on the mobile app to say goodbye. Cleanup works in layers: starting a new trip closes any stale one, a background sweeper completes trips after sustained silence and frees their memory, and dashboards are told immediately when a trip ends.

## Key decisions and trade-offs

- **Self-hosted media, broker and gateway instead of managed services.** I ran the streaming engine, MQTT broker, process manager and reverse proxy myself, rather than paying for services such as Agora, VideoSDK or AWS Broadcast. Against the managed-service price for the same camera workload, this cut the projected cost by roughly 95%. That is an estimate from vendor pricing, not real bills. The cost is that I own operations, uptime and scaling of those parts.
- **Two kinds of sessions.** Admin users get stateless tokens and can work on several devices. Drivers, parents and cashiers get short-lived tokens tied to a session id checked in the cache, with rotating refresh tokens, so a second login ends the first immediately. Gain: instant single-device control without database reads on each request. Cost: field requests depend on the cache.
- **Server-side sweeper over mobile "last will" messages.** Gain: no dependence on app behavior and no churn when a vehicle passes through a dead zone. Cost: an abandoned trip stays open until the inactivity window passes, unless a new trip replaces it.
- **Atomic canteen sales.** A sale locks the wallet, checks the balance and the daily limit, deducts, and writes an immutable record in one transaction. Any failed check rolls everything back. Money uses exact decimal types.
- **Denormalized roster names.** Student and vehicle-group names are stored on both sides for fast search. Cost: both sides must stay in sync.
- **Hybrid rate limiting.** Signed-in users are limited by account, anonymous traffic by address, so a whole school sharing one network is not blocked by one noisy device.
- **Streamed backups.** Nightly database archives stream straight to off-site storage with no local copy, so the server's disk and memory are safe as data grows.

## What I would improve next

- Split background workers into separate queues per domain so sweepers and archiving never compete.
- Move the media engine to its own node as camera usage grows, so video never competes with the API for CPU.
- Give parents more self-service: wallet history, spending controls, report cards, with automatic alerts on purchases and new scores.
- Add end-to-end tests for payments, school isolation and token rotation, and ship logs to an external monitoring tool.

## Tech stack

Node.js, NestJS, TypeScript, MongoDB (geospatial indexes, multi-document transactions, decimal types), Redis (geo search, sessions, rate limiting, caching, WebSocket scaling, job queues), MQTT, Socket.IO, WebRTC and low-latency HLS via a media streaming engine, Firebase push notifications, JWT with refresh-token rotation, Swagger/OpenAPI, PM2 cluster, Nginx, Docker, GitHub Actions.
