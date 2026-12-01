# Backend case studies

Design and decisions behind six backends I built as a backend engineer. Each case study explains the problem, the architecture, the trade-offs and what I would do differently.

These are employer projects, so the write-ups contain no source code and no real data. For code I can show in public, see [queue-lens](https://github.com/BodaTheDev/queue-lens), a NestJS job queue with RabbitMQ retries and a dead-letter queue.

## Projects

| Project | What it is | Stack | Duration |
|---|---|---|---|
| [Taxi Al-Khair](taxi-al-khair/README.md) | Charity ride platform for low-income patients: hybrid dispatch, live tracking, region-scoped admin access | NestJS, TypeScript, MongoDB, Redis | About 6 months |
| [WeCare](wecare/README.md) | Multi-school platform: real-time transit, NFC canteen wallets, live video | NestJS, TypeScript, MongoDB, Redis, MQTT | About 3 months |
| [Alkayyif](alkayyif/README.md) | Bilingual specialty coffee store: single SKU model, self-healing cart, subscriptions | NestJS, TypeScript, MongoDB, Redis | About 3 months |
| [TripSawa](tripsawa/README.md) | Ride-hailing with negotiated fares: live driver matching, bidding, prepaid driver wallet, event-driven services | Node.js, Express, MongoDB, Redis, RabbitMQ, MQTT | About 10 weeks |
| [Relive for Hospitals](relive-for-hospitals/README.md) | Hospital platform: double-booking-proof appointment tickets, live clinic queue, private medical documents | NestJS, TypeScript, PostgreSQL, Prisma, Redis | About 2 months |
| [Theqa](theqa/README.md) | Rental marketplace: lease negotiation without touching public listings, split payments, immutable ledger | Node.js, Express, MongoDB, Redis | About 2 months |

## What you will find in each one

- The problem and who it was for
- The hardest design decisions and why I made them
- How I handled concurrency, data integrity and security
- What I would change with more time

## About me

I am Abdelrahman Al-Meshwady, a backend engineer in Alexandria, Egypt, working mostly with NestJS and TypeScript.

[LinkedIn](https://www.linkedin.com/in/abdelrahman-al-meshwady) | [Portfolio](https://almeshwady.vercel.app/) | [GitHub](https://github.com/BodaTheDev)
