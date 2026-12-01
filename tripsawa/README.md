# TripSawa: an event-driven ride-hailing backend with negotiated fares, live matching and a prepaid driver wallet

TripSawa is a ride-hailing backend where riders and drivers agree on the fare instead of accepting a fixed price. I designed and built it in Node.js, Express, MongoDB, Redis, RabbitMQ and MQTT: live driver tracking and matching, a bidding flow, an active-ride lifecycle with cancellation rules, a prepaid driver credit wallet, identity verification and push notifications.

*Employer project. This write-up covers design and decisions only. It contains no source code and no real data.*

## Summary

I was the only backend contributor in the repository and I built the backend end to end over about ten weeks: five services, the shared data models, authentication, real-time tracking, bidding, payments, identity verification and the notification pipeline. I did not work on the mobile apps or any web client. The platform serves riders, drivers and administrators in a regional market.

## The problem

- **Riders** want to see an estimated fare, offer their own price, compare competing driver bids with live arrival times, and track and rate the trip. Some riders prefer a female driver.
- **Drivers** want to find nearby requests, bid or counter-offer, and keep more of what they earn. Instead of paying a commission per trip, they buy prepaid ride credits.
- **Administrators** need to approve driver applications, define service zones and pricing rules, adjust wallets with an audit trail, and manage in-app ads.

The hard parts were real-time load from constant driver location updates, money correctness across services, and fairness when many drivers bid on the same request.

## Solution and architecture

The backend is split into five Node.js services inside one monorepo: Auth, User, Ride, Location and Notification. Shared packages hold the data models and the authentication middleware, so every service enforces the same roles.

Clients use two channels. Normal actions such as logging in, topping up a wallet or accepting a bid go over HTTPS. Live driver coordinates, ride updates and in-ride chat go over MQTT. The Location service reads the coordinates and keeps an in-memory geospatial index of online drivers in Redis. When a rider posts a request, the Ride service saves it and a matching worker asks Redis for nearby eligible drivers and notifies them.

Services talk to each other through RabbitMQ events. When a ride starts, a late cancellation happens or a review is submitted, the Ride service publishes an event, and the User service updates credits, penalties, trip counts and ratings. Accounts, wallets and pricing zones live in one MongoDB database, and trips, bids and chat live in another.

```mermaid
flowchart LR
  Apps[Client apps] -->|HTTPS| Auth[Auth service]
  Apps -->|HTTPS| User[User service]
  Apps -->|HTTPS| Ride[Ride service]
  Apps <-->|MQTT| Broker[MQTT broker]
  Broker --> Loc[Location service]
  Broker <--> Ride
  Loc --> Redis[(Redis geo index)]
  Ride --> Redis
  User <-->|events| Bus[RabbitMQ]
  Ride <-->|events| Bus
  Loc -->|events| Bus
  Notif[Notification service] -->|events| Bus
  User --> UserDB[(User database)]
  Ride --> RideDB[(Ride database)]
  Notif -->|push| Apps
```

## Key decisions and trade-offs

**Driver locations live in Redis, not the main database.**
Drivers send their position all the time, and writing every update to MongoDB would make it the bottleneck. I stream coordinates over MQTT into a Redis geospatial index and keep driver status and gender in a small Redis hash, synced by events. Matching reads only Redis, then filters by online status and the rider's preference.
*Trade-off:* fast matching and light database load, in exchange for two data stores that must stay in sync and a short delay between them.

**Money runs inside transactions, and payment webhooks are verified.**
The user database runs as a replica set so wallet changes can use transactions. Payment webhooks are checked with a signature, completed records are skipped so a repeated webhook does nothing, and the amount is validated before the wallet and the transaction record are updated together. Credit purchases and admin adjustments follow the same pattern, and credits and penalties triggered by rides arrive through events.
*Trade-off:* strong correctness for money inside one service without coupling the Ride service to it, while event-driven updates are eventually consistent.

**A partial unique index keeps bidding fair.**
A driver must not be able to flood one request with several pending offers, but must be able to bid again after an offer expires or is rejected. A normal unique index would block the second case. A partial unique index applies only to pending offers, so history is kept and re-bidding still works. Accepting a bid closes the request, creates the ride and rejects the competing bids.
*Trade-off:* simple and fast without distributed locks, though the accept and cancel steps on the ride database are not wrapped in one transaction.

**Cancellations depend on how far the trip got.**
Before pickup, the rule compares the elapsed time with half of the driver's estimated arrival time. After the driver arrives, a no-show is judged against a waiting limit that admins can configure. If the driver drops out before the trip, the request reopens and matching runs again.

## Tech stack

Node.js (ES modules), Express, MongoDB with Mongoose (replica set for transactions), Redis (geospatial index and status), RabbitMQ (durable topic and direct exchanges), MQTT, JWT with role-based access, bcrypt, a payment gateway with signed webhooks, an identity-verification provider with signed webhooks, Firebase push notifications, Nodemailer, Multer, pnpm workspaces, Docker Compose, PM2.
