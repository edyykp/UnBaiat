# CLAUDE.md

# Referenced files

Please refer to the ./docs/CLAUDE-UXUI.md file for more UX/UI details too.
Please refer to the ./docs/ARCHITECTURE.md for architectural decisions.
Please refer to the ./docs/API_CONTRACT.md file for API contracts.
Please refer to the ./docs/NON_NEGOTIABLES.md file for more rules.

# Project Overview

Aceasta aplicatie este un marketplace mobil pentru servicii de constructii, renovari si meseriasi din Romania.

Aplicatia este similara conceptual cu Mero, dar pentru:
- electricieni
- instalatori
- faiantari
- zugravi
- tamplari
- montatori AC
- firme renovari
- rigipsari
- parchetari
- sudori
- firme curatenie
- montatori mobila
- gradinari
- handymen

Aplicatia este MOBILE-FIRST si orientata in principal catre piata din Romania.

Scopul principal:
- conectarea rapida dintre clienti si meseriasi
- cresterea increderii prin reviews si portofolii
- monetizare prin abonamente premium si promovare

Aplicatia NU este:
- social media
- ecommerce
- platforma de livrari
- aplicatie desktop-first

---

# Product Vision

Aplicatia trebuie sa rezolve urmatoarele probleme:

Pentru clienti:
- gasesc greu meseriasi de incredere
- nu pot vedea lucrari reale
- nu exista reviews centralizate
- raspunsurile sunt lente pe OLX/Facebook

Pentru meseriasi:
- nu au prezenta profesionala
- depind de Facebook sau recomandari
- nu pot centraliza reviews
- nu au lead-uri constante

---

# Target Market

Initial:
- Romania
- limba romana exclusiv

Future:
- posibilitate internationalizare
- suport multi-language ulterior

IMPORTANT:
- toate textele din aplicatie trebuie scrise initial in limba romana
- UX-ul trebuie adaptat utilizatorilor romani
- formularele trebuie optimizate pentru utilizatori non-tehnici

---

# Core Product Principles

1. Mobile-first
2. Simplitate maxima
3. UX rapid
4. Performanta buna pe Android low-end
5. Scalabilitate
6. Cod production-ready
7. Arhitectura strict tipata
8. Realtime communication
9. Monetizare incorporata de la inceput
10. Evitarea overengineering-ului

---

# Tech Stack (STRICT)

## Mobile App

Framework:
- React Native
- Expo
- TypeScript

UI:
- React Native Reanimated
- React Native Gesture Handler
- FlashList

State Management:
- Zustand

Networking:
- TanStack Query

Forms:
- React Hook Form
- Zod

Navigation:
- React Navigation

Storage:
- MMKV

Push Notifications:
- Firebase Cloud Messaging

Analytics:
- Firebase Analytics

Crash Reporting:
- Sentry

DO NOT:
- Folosi Redux fara aprobare
- Folosi MobX
- Folosi JavaScript simplu
- Folosi class components
- Pune business logic direct in screen-uri

---

# Backend (STRICT)

Framework:
- NestJS

Database:
- PostgreSQL

ORM:
- Prisma

Realtime:
- Socket.IO
- WebSockets

Caching:
- Redis

Queue System:
- BullMQ

Authentication:
- JWT + Refresh Tokens

Storage:
- Cloudflare R2 OR AWS S3

Deployment:
- Docker

DO NOT:
- Folosi Firebase ca backend principal
- Folosi MongoDB
- Folosi microservices initial
- Folosi GraphQL fara aprobare

Arhitectura backend:
- modular monolith ONLY

---

# Infrastructure

Hosting initial:
- Hetzner OR DigitalOcean

CDN:
- Cloudflare

CI/CD:
- GitHub Actions

Proxy:
- Nginx

Containerization:
- Docker

IMPORTANT:
- niciun secret hardcodat
- toate cheile in .env

---

# Application Features

## Functionalitati Client

- cautare meseriasi
- filtre pe categorie
- filtre pe oras
- vizualizare reviews
- vizualizare poze lucrari
- apel direct
- mesaj direct
- favorite
- cereri de oferta

## Functionalitati Meserias

- profil public
- galerie lucrari
- reviews
- rating
- chat cu clienti
- setare disponibilitate
- abonament premium
- promovare profil

## Functionalitati Comune

- notificari push
- autentificare
- realtime chat
- raportare utilizatori

---

# Realtime Chat Rules

Realtime:
- Socket.IO ONLY

Functionalitati:
- text
- imagini
- typing indicator
- read receipts

DO NOT:
- polling repetitiv
- refresh manual chat

---

# Authentication Rules

Login methods:
- telefon + OTP
- Google login
- Apple login

Security:
- JWT access token
- refresh token rotation
- device session tracking

Passwords:
- bcrypt hashing

DO NOT:
- stoca parole plaintext
- crea criptografie custom

---

# Monetization

## Subscription Plans

Meseriasii platesc abonament lunar.

## Free Tier

- poze limitate
- vizibilitate redusa
- profil basic

## Premium Tier

- poze nelimitate
- badge verificat
- ranking mai bun
- promovare in search

## Payments

- Stripe
- RevenueCat

DO NOT:
- implementa procesare plati custom
- stoca date carduri

---

# Ads

Provider:
- Google AdMob

Allowed:
- banner ads
- native ads
- interstitial limitat

DO NOT:
- abuza de reclame
- intrerupe chat-ul cu ads
- popup-uri agresive

---

# Reviews System

Rules:
- doar clienti autentificati
- rating 1-5
- un review per interactiune

Moderation:
- report review
- admin moderation

DO NOT:
- reviews anonime

---

# Search Requirements

Filtre:
- categorie
- oras
- rating
- disponibilitate
- pret

MVP:
- PostgreSQL full-text search

Future:
- Elasticsearch OR Meilisearch

---

# Notifications

Push provider:
- Firebase Cloud Messaging

Notification types:
- mesaj nou
- review nou
- reminder abonament
- cerere noua

DO NOT:
- spam notificari

---

# Database Design Rules

Mandatory tables:
- User
- ProfessionalProfile
- CustomerProfile
- Review
- Rating
- Category
- JobRequest
- Message
- Conversation
- Subscription
- Payment
- PortfolioImage
- Notification
- City

Rules:
- UUID primary keys
- createdAt
- updatedAt
- soft delete unde este relevant

DO NOT:
- stoca imagini in DB
- folosi JSON blobs inutil
- duplica date user

---

# Media Upload Rules

Images:
- compress before upload
- generate thumbnails
- upload direct in S3/R2

DO NOT:
- upload imagini originale uriase
- stoca fisiere pe disk server

---

# Security Rules

MANDATORY:
- validate all inputs
- DTO validation
- Zod validation
- rate limiting
- Helmet
- CORS restrictions
- sanitize uploads

DO NOT:
- trust frontend validation only
- expose stack traces
- unrestricted uploads

---

# React Native Rules

MANDATORY:
- functional components only
- hooks only
- feature-based architecture
- separate UI/business logic

DO NOT:
- API calls direct in UI
- giant screens cu sute de linii

---

# NestJS Rules

MANDATORY:
- feature modules
- DTO validation
- service-repository separation
- guards pentru authorization

DO NOT:
- business logic in controllers
- Prisma direct in controllers

---

# Folder Structure

## Mobile

/src
  /features
  /components
  /navigation
  /services
  /hooks
  /store
  /theme
  /utils
  /types

## Backend

/src
  /modules
  /common
  /config
  /database
  /queues
  /websocket

---

# Romanian UX Rules

IMPORTANT:
- toate textele trebuie sa fie naturale pentru utilizatori romani
- evita termeni corporatisti inutili
- foloseste formulare simple
- minimizeaza numarul de pasi
- telefonul este metoda principala de contact

Tone:
- simplu
- profesional
- clar
- direct

---

# Performance Requirements

Mobile:
- 60 FPS
- lazy loaded images
- paginated lists

Backend:
- Redis caching
- optimized queries
- no N+1 queries

DO NOT:
- incarca toate mesajele simultan
- fetch datasets uriase

---

# Admin Panel Requirements

Admin panel trebuie sa suporte:
- moderare reviews
- moderare utilizatori
- analytics
- raportari
- fraud detection
- gestionare abonamente

Preferred:
- admin web app separat

---

# Future Features

Phase 2:
- licitatii lucrari
- AI recommendations
- promoted listings
- availability calendar

Phase 3:
- AI estimare pret
- OCR facturi/devize
- fraud detection AI
- smart ranking

---

# Coding Standards

MANDATORY:
- strict TypeScript
- no any
- explicit return types

DO NOT:
- ts-ignore fara aprobare
- quick hacks
- duplicated logic

---

# Testing

Frontend:
- Jest
- React Native Testing Library

Backend:
- Jest
- integration tests

E2E:
- Detox OR Maestro

DO NOT:
- livra flow-uri critice netestate

---

# AI Assistant Rules (IMPORTANT)

Cand generezi cod:
- prefera cod production-ready
- prefera arhitectura scalabila
- respecta TypeScript strict
- respecta arhitectura existenta

DO NOT:
- inventa API-uri
- inventa metode inexistente
- genera pseudo-code fara cerere
- ignora deciziile arhitecturale

Daca exista incertitudine:
- cere clarificari
- NU halucina implementari

Respecta STRICT acest fisier.