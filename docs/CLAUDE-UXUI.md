# CLAUDE-UXUI.md

# UX/UI Design System Rules (Romania Marketplace App)

Acest fișier definește regulile stricte de UX/UI pentru aplicația mobilă tip marketplace pentru meseriași din România.

Scop:
- maximizarea conversiei (client → contact meseriaș)
- simplitate extremă pentru utilizatori non-tehnici
- încredere vizuală (trust-first design)
- performanță pe device-uri low-end
- claritate în limba română

---

# 1. Design Philosophy

## Principii fundamentale

1. Simplitate peste orice
2. Încredere înainte de estetică
3. Contact rapid > browsing lung
4. Minim de pași pentru orice acțiune
5. UX optimizat pentru utilizatori non-digital savvy
6. Mobile-first (90% trafic)

---

# 2. Target Users UX Assumptions

## Clienți:
- nu sunt tehnici
- preferă telefonul în locul chat-ului
- vor răspuns rapid
- decid pe baza pozelor + rating

## Meseriași:
- nu sunt UX-savvy
- preferă apeluri telefonice
- vor lead-uri directe, nu navigare complexă

---

# 3. UI Language Rules

- TOATE textele sunt în limba română
- fără jargon tehnic
- fără termeni corporate

## Exemplu corect:
- „Caută meseriaș”
- „Sună acum”
- „Trimite mesaj”
- „Disponibil azi”

## Exemplu interzis:
- „Submit request”
- „Engage professional”
- „Service provider onboarding”

---

# 4. Navigation Rules

## Structură bottom bar (MVP)

- Acasă
- Caută
- Cereri
- Mesaje
- Profil

Reguli:
- max 5 tab-uri
- fără submeniuri ascunse în MVP
- acces rapid la căutare din orice ecran

---

# 5. Home Screen UX

Home trebuie să fie:
- search bar dominant
- categorii rapide
- meseriași recomandați
- cereri recente

Reguli:
- search bar = element principal
- nu aglomera cu content inutil
- scroll scurt

---

# 6. Search UX

Search este CORE feature.

Trebuie să includă:

- categorie
- oraș
- rating
- disponibilitate

Reguli UX:
- rezultate instant
- infinite scroll (paginare)
- filtre simple, nu complexe

Interzis:
- filtre multi-nivel complicate
- UX tip "enterprise dashboard"

---

# 7. Professional Profile UX

Profil meseriaș trebuie să includă:

## Secțiune principală:
- nume
- categorie
- rating
- oraș
- buton CALL
- buton MESAJ

## Galerie:
- poze lucrări (FOCUS principal)
- max impact vizual

## Social proof:
- reviews
- număr lucrări

Regulă critică:
👉 BUTONUL „SUNĂ ACUM” trebuie să fie cel mai vizibil element

---

# 8. Conversion UX Rules

## Primary conversion action:
- CALL (telefon)

## Secondary:
- CHAT
- MESSAGE

Reguli:
- call button always visible
- sticky CTA pe profil
- zero fricțiune pentru contact

---

# 9. Chat UX Rules

Chat trebuie să fie:
- simplu ca WhatsApp
- fără features inutile

Include:
- text messages
- imagini
- read receipts
- typing indicator

Interzis:
- emoji-heavy UI
- reacții complexe
- threads
- channels

---

# 10. Colors & Visual Identity

## Stil general:
- curat
- alb / light mode primary
- accent albastru sau verde (trust colors)

## Principii:
- contrast mare
- lizibilitate maximă
- fără culori agresive

Interzis:
- gradiente exagerate
- neon UI
- dark UX default (doar optional)

---

# 11. Typography Rules

- font simplu (Inter / System font)
- dimensiuni mari pentru readability
- evită text mic

Reguli:
- titluri clare
- butoane mari
- spacing generos

---

# 12. Buttons & CTA Rules

## CTA principal:
- „Sună acum”

## CTA secundar:
- „Trimite mesaj”

Reguli:
- butoane mari
- colțuri rotunjite
- sticky CTA în pagini importante

Interzis:
- multiple CTA-uri concurente
- ambiguitate

---

# 13. Image & Portfolio UX

Imaginile sunt CEL MAI IMPORTANT ELEMENT.

Reguli:
- fullscreen preview
- swipe între imagini
- lazy loading
- thumbnails optimizate

Interzis:
- imagini mici într-un grid haotic
- UI care ascunde pozele

---

# 14. Reviews UX

Reviews trebuie să fie:

- ușor de citit
- autentice
- scurte

Structură:
- rating (1-5)
- comentariu scurt
- nume client (anonimizat parțial)

Interzis:
- formulare lungi de review
- UI complicat de review writing

---

# 15. Forms UX

Reguli:
- cât mai puține câmpuri
- auto-fill unde posibil
- validare instant

Interzis:
- formulare lungi tip enterprise
- pași inutili

---

# 16. Performance UX Rules

UX trebuie să fie perceput ca:
- instant
- fluid
- fără lag

Reguli:
- skeleton loaders
- imagini lazy load
- list virtualization

Interzis:
- loading spinners lungi
- blocarea UI

---

# 17. Monetization UX Rules

## Subscription UI:
- simplu
- clar
- fără dark patterns

Reguli:
- explică clar beneficiile
- compară planuri simplu

Interzis:
- UX manipulator
- paywalls agresive

---

# 18. Ads UX Rules

Ads:
- discret
- non-intruziv

Permis:
- banner ads
- native ads în feed

Interzis:
- ads în chat
- popups
- full-screen interrupt frecvent

---

# 19. Trust UX Rules

Încrederea este CRITICĂ.

Trebuie să includă:
- badge verificat
- rating vizibil
- număr lucrări
- poze reale

Interzis:
- profiluri goale fără semnale de încredere
- utilizatori anonimi fără verificare

---

# 20. Error UX Rules

Erori trebuie să fie:
- clare
- în română
- acționabile

Exemplu corect:
„Nu s-a putut trimite mesajul. Încearcă din nou.”

Interzis:
- stack traces
- erori tehnice brute

---

# 21. Empty States UX

Empty states trebuie să:
- explice ce lipsește
- ofere next step

Exemplu:
„Nu ai mesaje încă. Contactează un meseriaș.”

---

# 22. Accessibility Rules

- fonturi mari
- contrast ridicat
- butoane mari
- touch targets min 44px

---

# 23. Animations Rules

- subtile
- rapide
- funcționale

Interzis:
- animații decorative lente
- parallax excesiv

---

# 24. UX Anti-Patterns (STRICTLY FORBIDDEN)

- onboarding complicat
- prea multe ecrane înainte de acțiune
- dark patterns la abonamente
- UI tip social media feed complex
- gamification inutil
- scroll infinit fără scop

---

# 25. Core UX Goal

Obiectiv final UX:

👉 Un utilizator trebuie să poată:
- găsească un meseriaș în <30 sec
- să îl contacteze în <2 tap-uri

---

# 26. Design Priority Order

1. Call / Contact
2. Trust (reviews + poze)
3. Search
4. Filters
5. Aesthetic polish

NU invers.

---

# 27. AI Assistant Rule (IMPORTANT)

Când generezi UI:
- păstrează simplitatea extremă
- prioritizează conversia
- evită overdesign
- nu inventa UX patterns nejustificate

Dacă ai dubii:
👉 alege varianta mai simplă

---

# END OF UX/UI SPEC