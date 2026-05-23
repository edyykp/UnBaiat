```md id="architecture-md"
# ARCHITECTURE.md

# System Architecture Overview

Aceasta este arhitectura oficială pentru aplicația marketplace de meseriași din România.

Scop:
- MVP rapid, stabil
- arhitectură simplă (modular monolith)
- scalabilitate ulterioară fără rescriere
- zero overengineering

---

# 1. High-Level Architecture

## Sistemul este compus din:

### 1. Mobile App
- React Native (Expo)
- comunică exclusiv prin API REST + WebSockets

### 2. Backend API
- NestJS modular monolith
- REST API + WebSockets
- PostgreSQL + Prisma

### 3. Database
- PostgreSQL (single source of truth)

### 4. Realtime Layer
- Socket.IO (integrat în backend)

### 5. Storage
- Cloudflare R2 / AWS S3 pentru imagini

---

# 2. Core Architecture Principle

## IMPORTANT:
👉 NU se folosesc microservices

Toată logica backend rămâne într-un singur repo și deployment.

Motiv:
- MVP rapid
- debugging simplu
- cost redus
- mai puține puncte de failure

---

# 3. Domain Architecture (Business Logic)

## Entități principale:

- User
- ProfessionalProfile
- CustomerProfile
- Category
- Review
- Rating
- JobRequest
- Conversation
- Message
- Subscription
- Payment
- PortfolioImage
- Notification

---

# 4. System Modules (Backend)

Backend-ul NestJS este împărțit în module:

## 4.1 Auth Module
Responsabil pentru:
- login (phone OTP / Google / Apple)
- JWT access token
- refresh token rotation

---

## 4.2 Users Module
- user CRUD
- profile management
- role management (customer / professional)

---

## 4.3 Professionals Module
- profil meseriaș
- categorii
- portofoliu
- disponibilitate
- ranking logic

---

## 4.4 Search Module
- full-text search PostgreSQL (MVP)
- filters:
  - categorie
  - oraș
  - rating
  - disponibilitate

---

## 4.5 Reviews Module
- creare review
- validare (doar useri autentificați)
- rating 1-5
- anti-abuse logic

---

## 4.6 Chat Module (Realtime)
- Socket.IO
- conversations
- messages
- read receipts
- typing indicator

---

## 4.7 Subscription Module
- plans (free / premium)
- billing logic
- Stripe integration
- RevenueCat (mobile sync)

---

## 4.8 Payments Module
- Stripe integration
- invoices
- transaction records

---

## 4.9 Notifications Module
- push notifications (FCM)
- in-app notifications

---

## 4.10 Media Module
- upload images
- compression
- thumbnail generation
- storage in S3/R2

---

# 5. Mobile Architecture

## Pattern:
Feature-based architecture

```

/src
/features
/components
/navigation
/services
/store
/hooks
/utils
/types

```

---

## State Management

- Zustand (global state)
- React Query (server state)

NU:
- Redux
- MobX
- global Context abuse

---

## Networking

- Axios or fetch wrapper
- centralized API client
- interceptors for auth tokens

---

## UI Rules

- UI logic separate from business logic
- screens = composition only
- reusable components in /components

---

# 6. Backend Architecture (NestJS)

## Structure:

```

/src
/modules
/auth
/users
/professionals
/search
/reviews
/chat
/subscriptions
/payments
/notifications
/media
/common
/config
/database
/websocket
/queues

```

---

## Rules:

- Controllers = thin layer only
- Services = business logic
- Repositories = DB access
- DTOs = validation layer

---

# 7. Data Flow Architecture

## Example: Find & contact professional

1. Client opens app
2. Calls `/professionals?city=...&category=...`
3. Backend queries PostgreSQL
4. Returns list
5. Client opens profile
6. Client starts chat OR calls

---

## Chat Flow:

1. User opens conversation
2. Socket.IO connection established
3. Message sent via WebSocket
4. Backend persists in DB
5. Message broadcast to recipient

---

# 8. Database Architecture

## PostgreSQL rules:

- UUID primary keys
- createdAt, updatedAt mandatory
- soft delete for important entities
- relational modeling only

---

## Indexing rules:

- index on:
  - categoryId
  - city
  - rating
  - userId
  - createdAt (messages)

---

## Anti-patterns:

DO NOT:
- store JSON blobs for core entities
- duplicate user data across tables
- store images in DB
- use NoSQL

---

# 9. Realtime Architecture

## Socket.IO events:

- message:send
- message:receive
- typing:start
- typing:stop
- message:read

---

## Rules:

- WebSocket is ONLY for chat + presence
- REST is for everything else
- no business logic inside socket handlers

---

# 10. Authentication Flow

## Flow:

1. user logs in (phone / Google / Apple)
2. backend issues:
   - access token (short-lived)
   - refresh token (long-lived)
3. refresh rotation enabled
4. device sessions tracked

---

# 11. File Storage Architecture

## Flow:

1. client uploads image
2. backend generates signed URL OR proxy upload
3. file stored in S3/R2
4. thumbnail generated async

---

## Rules:

- no files stored on backend disk
- always compress images before upload
- serve via CDN (Cloudflare)

---

# 12. Subscription & Monetization Architecture

## Model:

- Professionals pay subscription

## Plans:
- Free
- Premium

## Features gated:
- ranking boost
- verified badge
- more photos
- featured listings

---

## Payments:

- Stripe (backend billing)
- RevenueCat (mobile subscription sync)

---

# 13. Search Architecture

## MVP:

- PostgreSQL full-text search
- basic filters

## Future:

- Meilisearch / Elasticsearch

---

# 14. Notification Architecture

## Types:

- push (FCM)
- in-app

## Events:

- new message
- new review
- subscription reminder
- job request

---

# 15. Scalability Strategy

Current:
- modular monolith

Future scaling options:
- split chat service
- split search service
- introduce queue-heavy processing

BUT ONLY WHEN NECESSARY

---

# 16. Performance Rules

Backend:
- avoid N+1 queries
- use Redis caching for hot data
- paginate everything

Mobile:
- virtualized lists
- lazy images
- minimal re-renders

---

# 17. Security Rules

- validate all inputs (DTO + Zod)
- rate limiting
- CORS strict
- Helmet enabled
- sanitize uploads

---

# 18. Critical Constraints

DO NOT:

- introduce microservices
- introduce GraphQL
- use Firebase as backend core
- use MongoDB
- overengineer architecture
- add AI features in MVP

---

# 19. MVP Definition

MVP includes:

- auth
- search professionals
- profiles
- chat
- reviews
- subscription
- basic notifications

NOT included:
- AI matching
- OCR
- analytics advanced
- admin AI automation

---

# 20. Final Rule

👉 If a decision is not explicitly defined in this document:

- choose simplest implementation
- avoid abstraction
- avoid premature optimization
- prefer readability over elegance

---
```
