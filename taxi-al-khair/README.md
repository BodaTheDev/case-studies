# Taxi Al-Khair: a NestJS backend for a charity ride platform with hybrid dispatch and region-scoped access

Taxi Al-Khair is a charity ride platform that takes low-income patients to their hospital appointments with verified volunteer drivers. I designed and built its backend in NestJS, TypeScript, MongoDB and Redis: hybrid dispatch for immediate and advance rides, live tracking and chat over WebSockets, a background document-verification queue, and region-scoped access for admins.

*Employer project, built for the Taxi Al-Khair charity initiative. This write-up covers design and decisions only. It contains no source code and no real data.*

## Summary

I built the backend over about six months as a backend engineer. The build is finished and the platform is live. I only go back for bug fixes, security updates and small additions. I owned the backend end to end: the data model, authentication, ride booking and dispatch, live tracking and chat, document verification, hospital directory, charity campaign records, audit logging and admin tools. I did not work on the mobile apps or the admin dashboard.

The mission is simple: help patients who cannot afford transport reach their hospital appointments, with volunteers who have been checked, and with a system the charity's staff can trust and audit.

## The problem

- **Patients** need a safe, free ride to a medical appointment, sometimes right now and often days ahead.
- **Volunteer drivers** need to see only the rides that are relevant to them, in their own area.
- **Charity staff** must verify both sides before anyone is matched, so the service is not misused, and they need an audit trail of what they approve.
- **The charity** operates across regions, and specialist hospitals sometimes serve patients from several of them.

## Solution and architecture

The backend follows a layered design: controllers and WebSocket gateways at the edge, use cases that hold the business rules, a domain layer of pure entities, events and contracts, and an infrastructure layer for the database, cache, queues, file storage and push notifications. Modules cover authentication, users, rides, chat, hospitals, charity campaigns, a dashboard and auditing. Internal events connect actions such as bookings, chats and admin reviews to notifications and audit records without tying the modules together.

```mermaid
flowchart LR
    Patient[Patient app] --> API[API]
    Driver[Driver app] --> API
    Admin[Admin dashboard] --> API
    Patient <--> WS[Live tracking and chat gateway]
    Driver <--> WS
    API --> UC[Use cases]
    WS --> UC
    UC --> DB[(Database)]
    UC --> Geo[(In-memory geo index and queues)]
    UC --> Files[(Private file storage)]
    UC --> Events[Event bus]
    Events --> Workers[Background workers]
    Events --> Push[Push notifications]
    Workers --> DB
    Workers --> Files
```

Roles are patient, driver and admin. An admin with no region is national, and an admin tied to a region only sees that region, enforced through one central visibility resolver. Patients and drivers see each other only through a small coordination profile, never identity numbers or documents.

## The hardest problem: urgent rides and advance rides in one system

Some patients need a ride soon. Others book days ahead for a hospital appointment. Alerting every driver about every ride would be noise, polling the database for driver locations would be heavy, and processing document checks during signup would slow registration down.

I considered three approaches:

1. Poll the main database for driver locations and filter per request.
2. Treat every ride the same and alert everyone at booking time.
3. Hybrid dispatch: keep live driver positions in an in-memory geospatial index, and handle the two ride types differently.

I chose the third. For a ride needed soon, the backend looks up nearby online drivers in memory, sends localized high-priority push alerts and broadcasts to the right region's live room. For an advance ride, it appears on a scheduled board for drivers, and a delayed background job is set for a time before pickup. When that job wakes up, it runs live dispatch only if no volunteer has claimed the ride yet. The delayed job is a safety net, so no advance ride is forgotten. Booking also blocks overlapping rides for the same patient and prevents a second immediate ride while one is active.

Document checks use the same idea: registration saves the account in a processing state and returns quickly, and a background worker checks and stores the files, then moves the account to pending review. If a job fails, the document status is reverted so nobody is stuck.

## Regional visibility, rolled out without downtime

When the charity grew across regions, I added regional scoping to a live system. I added region fields next to the existing data, wrote values on new records, and backfilled old records with a parser for Egyptian Arabic address text. The parser never guesses: an address it cannot read with confidence is left for manual review instead of being assigned to a region. A single resolver decides visibility everywhere, behind a feature flag that is off by default, so I could switch it on gradually and roll it back instantly. Specialist national referral hospitals stay visible to every region. Tests cover cross-region access denials, national referral access and flag-off behavior matching the old system.

## Key decisions and trade-offs

- **Background queue for document checks.** Gain: fast registration and controlled load. Cost: the account is briefly in a processing state, so the app must refresh its status.
- **Dual-write migration with a no-guess parser and a flag.** Gain: no downtime, instant rollback, no invented regions. Cost: temporary duplicate fields and some old addresses that need a human look.
- **In-memory geo index for live drivers.** Gain: frequent location updates without database churn. Cost: positions are ephemeral, and I do not store historical routes.
- **Manual donation ledger instead of an online payment gateway.** Gain: simpler operation and no payment processing scope; entries are immutable, update the campaign total atomically and are audited. Cost: staff must enter donations by hand.
- **Visibility caching and cross-region corridor matching kept for later.** Gain: simpler, more predictable access behavior at first. Cost: the scope is evaluated on each request until a cache is added.
- **Events between modules.** Gain: loose coupling between bookings, notifications and audit. Cost: behavior is spread across listeners, so it takes discipline to trace.

## What I would improve next

- Extract a shared helper for document handling that several use cases currently repeat.
- Add the short-lived visibility cache that the design already leaves a hook for.
- Add cross-region corridor matching for referrals that span regions.

## Tech stack

Node.js, NestJS, TypeScript, MongoDB with Mongoose (geospatial and compound indexes), Redis (in-memory geo index and BullMQ background jobs), WebSockets, S3-compatible private file storage, push notifications, JWT with rotating refresh tokens, class-validator, Jest.
