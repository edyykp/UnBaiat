# NON_NEGOTIABLES.md

# Strict System Constraints (DO NOT BREAK)

Acest document definește regulile absolute ale proiectului.
Orice încălcare = design greșit al sistemului.

Scop:
- prevenirea overengineering-ului
- prevenirea hallucination-urilor AI
- stabilitate arhitecturală pe termen lung
- MVP rapid și corect

---

# 1. ARCHITECTURE NON-NEGOTIABLES

## 1.1 Backend Architecture

- ❌ NU microservices
- ❌ NU event-driven architecture complex în MVP
- ❌ NU GraphQL
- ❌ NU serverless pentru core logic
- ❌ NU Firebase ca backend principal
- ❌ NU MongoDB

✔ DO:
- NestJS modular monolith
- PostgreSQL + Prisma
- REST API + WebSockets

---

## 1.2 Mobile Architecture

- ❌ NU Redux
- ❌ NU MobX
- ❌ NU JavaScript simplu
- ❌ NU class components
- ❌ NU business logic în UI

✔ DO:
- React Native + Expo
- TypeScript strict
- Zustand (state global)
- React Query (server state)

---

# 2. CODE GENERATION RULES

## 2.1 NO HALLUCINATIONS

- ❌ NU inventa API endpoints
- ❌ NU inventa librării inexistente
- ❌ NU inventa metode în SDK-uri
- ❌ NU presupune structuri nedefinite în API_CONTRACT.md

✔ DO:
- dacă lipsește informație → ASK
- dacă nu e definit → NU implementa

---

## 2.2 NO PSEUDO-CODE

- ❌ NU pseudo-code în loc de implementare
- ❌ NU “TODO: implement later” în logică critică
- ❌ NU exemple incomplete pentru backend logic

✔ DO:
- cod complet, funcțional
- tipat strict (TypeScript)
- structurat pe module

---

## 2.3 STRICT TYPE SAFETY

- ❌ NU `any`
- ❌ NU `ts-ignore`
- ❌ NU tipuri implicite în API-uri

✔ DO:
- TypeScript strict mode ON
- DTO-uri validate
- Zod validation unde este necesar

---

# 3. BUSINESS LOGIC RULES

## 3.1 SINGLE SOURCE OF TRUTH

- ❌ NU duplicare de logică între frontend și backend
- ❌ NU logică de business în UI
- ❌ NU calcul de prețuri în client
- ❌ NU validări critice doar în frontend

✔ DO:
- backend este singurul source of truth
- frontend doar consumă API

---

## 3.2 CHAT SYSTEM

- ❌ NU polling pentru chat
- ❌ NU implementări custom fără Socket.IO
- ❌ NU business logic în WebSocket handlers

✔ DO:
- Socket.IO only
- REST fallback doar pentru fetch inițial

---

# 4. DATA RULES

## 4.1 DATABASE

- ❌ NU NoSQL
- ❌ NU JSON blobs pentru entități principale
- ❌ NU stocare imagini în DB
- ❌ NU duplicare user data între tabele

✔ DO:
- PostgreSQL relațional
- UUID primary keys
- normalizare corectă

---

## 4.2 FILE STORAGE

- ❌ NU stocare locală pe server
- ❌ NU upload direct neoptimizat

✔ DO:
- Cloudflare R2 / AWS S3
- CDN (Cloudflare)
- thumbnail generation async

---

# 5. AUTHENTICATION RULES

- ❌ NU parole în plain text
- ❌ NU JWT fără refresh token
- ❌ NU sesiuni fără tracking device

✔ DO:
- JWT access token + refresh token
- OTP login pentru telefon
- Google / Apple login suport

---

# 6. MONETIZATION RULES

## 6.1 SUBSCRIPTIONS

- ❌ NU logică custom de billing
- ❌ NU stocare card data
- ❌ NU bypass la Stripe/RevenueCat

✔ DO:
- Stripe (backend billing)
- RevenueCat (mobile subscriptions sync)

---

## 6.2 ADS

- ❌ NU ads intruzive
- ❌ NU ads în chat
- ❌ NU popups agresive

✔ DO:
- Google AdMob
- banner / native ads only

---

# 7. PERFORMANCE RULES

## MOBILE

- ❌ NU liste nepaginate
- ❌ NU load all messages at once
- ❌ NU imagini fără lazy loading

✔ DO:
- pagination obligatorie
- virtualized lists
- image optimization

---

## BACKEND

- ❌ NU N+1 queries
- ❌ NU fetch-uri neoptimizate
- ❌ NU lipsă caching pe date frecvente

✔ DO:
- Redis caching
- query optimization
- indexes corecte

---

# 8. SECURITY RULES

- ❌ NU trust frontend validation
- ❌ NU upload-uri nesecurizate
- ❌ NU expunere stack traces

✔ DO:
- DTO validation
- rate limiting
- CORS strict
- input sanitization
- Helmet middleware

---

# 9. UX RULES (STRICT BINDING)

- ❌ NU UI complicat tip enterprise dashboard
- ❌ NU onboarding lung
- ❌ NU mai mult de 2–3 tap-uri pentru acțiuni core

✔ DO:
- “Sună acum” prioritate maximă
- UX în limba română
- simplitate extremă

---

# 10. FEATURE SCOPE CONTROL

## IN SCOPE (MVP ONLY)

- auth
- professionals
- search
- chat
- reviews
- subscriptions
- media upload
- notifications

## OUT OF SCOPE

- AI matching
- OCR document scanning
- microservices
- advanced analytics
- gamification
- complex admin automation

---

# 11. AI / CLAUDE BEHAVIOR RULES

Când generezi cod:

- ❌ NU inventa API-uri
- ❌ NU presupune structuri lipsă
- ❌ NU extinde scope-ul
- ❌ NU adăuga features “nice to have”

✔ DO:
- respectă strict documentele existente
- dacă lipsește ceva → întreabă
- preferă implementarea simplă

---

# 12. PRIORITY RULE

Dacă există conflict între reguli:

1. NON_NEGOTIABLES.md (acest fișier)
2. API_CONTRACT.md
3. ARCHITECTURE.md
4. CLAUDE.md
5. CLAUDE-UXUI.md

---

# 13. FINAL RULE (ABSOLUTE)

👉 Dacă ceva nu este explicit permis:

❌ NU implementa  
❌ NU presupune  
❌ NU extinde  

✔ Întreabă sau oprește generarea