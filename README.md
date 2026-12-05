# Artem — Python Backend Developer

I build backend services with **Python, Django, Django REST Framework and FastAPI**. I have around two years of experience working on web applications, APIs, databases and integrations, and I am looking for a Python backend role.

My interests are reliable business logic, transactional state changes, background processing, reproducible deployments and practical automated testing.

## Selected projects

The repositories below are public code samples, internship projects and technical assignments. They are demonstrations of engineering work, not claims of live production traffic or commercial adoption.

| Project | What to look at |
| --- | --- |
| [Vehicle Catalog & Data Pipeline](https://github.com/mank000/parsestudy) · internship / demo | Scrapy ingestion, resumable cursor-based synchronization, PostgreSQL persistence and filtering, FastAPI with JWT and cursor pagination, monitoring and synthetic-data demo. |
| [Electronics Store & Telegram Mini App](https://github.com/mank000/tok-electronics-demo) · internship / demo | Django + PostgreSQL commerce workflows: stock reservations, order lifecycle, coupon handling, Telegram identity and shopping-state synchronization. Payments are simulated or sandbox-only. |
| [Payment Processing Service](https://github.com/mank000/fintech-intership) · technical assignment | DRF API, transactional dispatch intents, PostgreSQL row locking, retry-safe provider requests and receipt-driven status changes. Uses a provider simulator, not real money. |
| [Booking API](https://github.com/mank000/booking_test) · technical assignment | Async FastAPI, SQLAlchemy, Alembic, PostgreSQL, Redis and TaskIQ; booking lifecycle, idempotency and API tests. |
| [Service Request Workflow](https://github.com/mank000/empire) · internship | Django request handling, database-backed notification delivery, Celery and deployment/backup tooling. |
| [Equipment Catalog](https://github.com/mank000/heat-empire) · internship | Django catalog, admin workflows, quote requests, Telegram bot and deployment configuration. |

Additional sample: [Receipt Registration & Moderation](https://github.com/mank000/firstitcompanytest) — Django authorization, constraint-backed duplicate prevention, image validation and moderation tests.

## Private commissioned work

**Crypto Payment Gateway** — FastAPI, PostgreSQL, SQLAlchemy, Redis and Celery.

Backend work on payment request idempotency, concurrent order creation, merchant-scoped authorization, confirmation tracking and precise monetary values. The latest maintenance changes include database integration tests and automated CI checks with synthetic data.

The source code remains private. I can discuss non-confidential engineering decisions and my contribution within the permitted scope; no claim of production readiness or real payment volume.

**Public code sample:** [Payment Intents Lab](https://github.com/mank000/payment-intents-demo) — an independently built portfolio demonstration of idempotent requests, concurrent event delivery, merchant isolation and synthetic confirmation tracking. This is not customer source code or a production integration.

### Examples of my changes

- [Catalog demo and Docker setup](https://github.com/mank000/parsestudy/pull/1) and [container permission fix](https://github.com/mank000/parsestudy/pull/2).
- [Order reservations, returns and shopping-state synchronization](https://github.com/mank000/tok-electronics-demo/pull/36).
- [Equipment catalog and filters](https://github.com/mank000/heat-empire/pull/19), [model comparison](https://github.com/mank000/heat-empire/pull/21).

## Engineering toolkit

- **Backend:** Python, Django, DRF, FastAPI, REST, authentication, SQLAlchemy
- **Data:** PostgreSQL, SQL, Redis, schema migrations, transactions
- **Async work:** Celery, TaskIQ, HTTP integrations, retries and idempotency
- **Delivery:** Docker Compose, GitHub Actions, Linux, Nginx
- **Quality:** pytest, Django tests, integration checks, reproducible local environments

Earlier repositories include coursework and learning exercises. The projects above are a better starting point for reviewing my recent backend work.

**Open to Python backend opportunities.** / Открыт к предложениям на позицию Python backend-разработчика.
