# Relive for Hospitals: a concurrency-safe clinic queue and private medical records backend in NestJS

Relive for Hospitals is a hospital management and patient platform with an Arabic-first interface. I designed and built its backend in NestJS, TypeScript, PostgreSQL (Prisma), Redis and WebSockets: first-come first-served appointment ticketing that cannot double-book, a live clinic queue, recurring doctor schedules across branches, and private delivery of medical documents.

*Employer project. This write-up covers design and decisions only. It contains no source code and no real data.*

## Summary

I delivered this backend in about two months as a backend engineer. I owned the backend end to end: the data model, APIs, queue and booking logic, real-time updates, authentication, notifications, file handling and server deployment. I did not work on the dashboard or the mobile app.

It is an MVP that is running in production. The client built it so they could show it to hospitals and market it, and I built the backend with that goal: correct where it matters (queue numbers, booking, private records), and simple everywhere else.

## The problem

- **Patients** wait in clinics without knowing their place in line, and have no easy digital access to their visit summaries and lab or radiology files.
- **Reception and admin staff** repeat manual work: setting up recurring doctor shifts across branches, moving the line forward, and telling patients when a shift is cancelled.
- **The hospital group** needed one system for many branches, doctors and specialties, and a patient experience in Arabic.

The hard part was fairness and safety under concurrency: two patients booking at the same moment must never get the same queue number, and medical files must never be reachable by the wrong person.

## Solution and architecture

The backend is a modular NestJS application: authentication, users, branches, specialties, services, doctors, schedules, appointments, a live queue, medical records, content pages, notifications and an operations dashboard. The model is one hospital brand with several branches, and every schedule and appointment belongs to a specific branch and doctor. Access is enforced with a token guard and a role guard, plus ownership checks in the service layer, so a patient only ever reaches their own appointments and documents.

```mermaid
flowchart LR
    Patient[Patient app] --> API[API]
    Admin[Admin dashboard] --> API
    API --> Auth[Auth and role guards]
    API --> Queue[Live queue gateway]
    API --> DB[(Database)]
    API --> Cache[(Cache)]
    API --> Files[(Private file storage)]
    API --> Notify[Push and email]
    Queue -->|live updates| Patient
```

Public directory content (branches, specialties, articles, contact settings) is served from a cache and falls back to the database if the cache is down. Sensitive actions such as booking go straight to the database under strict locking. Medical files live in private storage; the backend checks the patient's identity and streams the file to them, so the storage is never exposed.

## The hardest problem: fair queue tickets under concurrent bookings

A clinic queue is first-come first-served. If the backend reads the highest ticket number and then inserts the next one in separate steps, two patients booking together can receive the same number. Cancelling a busy shift adds a second risk: firing every notification at once can exhaust memory and hit push rate limits.

I considered these options:

1. Pre-generated fixed time slots. This does not fit a queue model.
2. Insert first and rely on the client to retry when a uniqueness error appears. This pushes complexity to the apps.
3. Do the number assignment and the insert in one serializable database transaction, backed by a compound unique index on the shift and the queue number.

I chose the third. The transaction checks that the shift is active and inside its booking window, confirms the patient has no active booking on that shift, takes the next ticket number and saves the appointment. Even if two transactions race, the database rejects the loser and the service turns that into a clean conflict response. Moving the line forward is an atomic increment, and the new number is broadcast over WebSockets to patients watching that clinic. Cancellation alerts are sent in small batches after the transaction commits, so memory stays bounded and no extra queue infrastructure is needed.

## Key decisions and trade-offs

- **Stream medical files through the backend instead of handing out direct storage links.** Gain: the storage stays closed to the public and every download is authenticated and ownership-checked. Cost: file traffic passes through the application process.
- **Recurring doctor shifts are expanded into individual shifts when created.** Gain: each shift can be booked or cancelled on its own, with no recurrence edge cases. Cost: shifts are generated up to a fixed horizon.
- **Check the user's account on every authenticated request.** Gain: a deactivated account loses access immediately. Cost: one extra lookup per call.
- **Read-through caching for directory and content.** Gain: fast public pages and less database load. Cost: writes must invalidate the cache.
- **Time-ordered identifiers on high-volume tables.** Gain: less index fragmentation as data grows. Cost: identifiers are less random-looking.
- **Application on the host, data services in containers.** Gain: simple process management and a small footprint on a modest server. Cost: the runtime depends on the host setup.
- **A deliberately small feature set.** As an MVP, I kept roles and workflows tight so the client could demo something dependable, and left the rest for later phases.

## What I would improve next

- Move push and email dispatch to a persistent background job queue so admin actions return instantly at any volume.
- Add richer staff roles (for example reception and clinical staff) as the hospital group's needs grow.
- Extend the operations dashboard with more reporting.

## Tech stack

Node.js, NestJS, TypeScript (strict), PostgreSQL with Prisma and migrations, Redis, S3-compatible private object storage, Socket.IO WebSockets, Firebase push notifications, JWT with refresh-token rotation, class-validator, Swagger/OpenAPI, PM2, Docker.
