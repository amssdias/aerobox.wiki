# Aerobox – Architecture Overview

## Overview

Aerobox is a subscription-based cloud storage SaaS built with Django.
This document describes the system architecture, component interactions,
core data flows, and key design decisions.


## System Context

Aerobox consists of the following core components:

- Client (Web frontend)
- Django API (DRF)
- PostgreSQL database
- Redis (cache and Celery broker)
- Celery workers
- AWS S3 (object storage)
- Stripe (billing and subscriptions)

![alt](https://github.com/amssdias/aerobox/blob/master/docs/images/architecture.png)


## Core Components

### API Layer
Handles HTTP requests, authentication, validation, and serialization.

### Domain / Service Layer
Contains business rules such as:
- Plan storage limits
- Share link validation
- Subscription enforcement

### Persistence Layer
PostgreSQL database accessed through Django ORM.
Includes soft delete strategy for files.

### Async Processing
Celery workers handle background tasks such as:
- File cleanup
- S3 deletion retries
- Subscription state updates

### External Integrations
- AWS S3 for file storage
- Stripe for subscription management


## Core System Flows

### File Upload Flow (High-Level)
1. User requests upload initialization.
2. Backend validates plan limits.
3. Presigned URL is generated.
4. Client uploads directly to S3.
5. File status transitions to SUCCESS.

### ShareLink Creation Flow (High-Level)
1. User requests share link creation.
2. Plan restrictions are validated.
3. ShareLink record is created.
4. Public access validates token, expiration, and password.

### Subscription Lifecycle (High-Level)
1. User subscribes via Stripe.
2. Stripe webhook confirms payment.
3. Subscription status is updated.
4. Plan features become active.


## Key Design Decisions

- Direct-to-S3 uploads reduce backend load.
- Plan-based feature system allows flexible SaaS scaling.
- Soft delete ensures data recovery and integrity.
- ShareLink access is isolated via public token mechanism.
- Business rules are enforced server-side.


## Security & Data Ownership

- Every file and folder belongs to a specific user.
- All access is validated at the API layer.
- ShareLink is the only public access mechanism.


## Operational Considerations

- Celery workers must be running in production.
- Stripe webhooks must be reachable.
- Environment variables configure S3, Stripe, DB, and Redis.