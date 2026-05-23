````md id="api-contract-md"
# API_CONTRACT.md

# API Contract (MVP) - Marketplace Meseriași România

Acest document definește contractul API pentru aplicația mobilă de tip marketplace (clienți ↔ meseriași).

Scop:
- eliminarea inventării de endpoint-uri de către AI / dezvoltatori
- standardizare strictă request/response
- suport pentru MVP stabil și predictibil

---

# 1. API PRINCIPLES

- REST API ONLY (MVP)
- JSON request/response
- versioning obligatoriu: `/api/v1`
- fără GraphQL
- fără endpoints dinamice inventate
- fără business logic în client

---

# 2. AUTH FLOW

## 2.1 Login with phone OTP

### Request
`POST /api/v1/auth/otp/send`

```json
{
  "phone": "+40XXXXXXXXX"
}
````

### Response

```json
{
  "success": true
}
```

---

### Verify OTP

`POST /api/v1/auth/otp/verify`

```json
{
  "phone": "+40XXXXXXXXX",
  "otp": "123456"
}
```

### Response

```json
{
  "accessToken": "jwt_access_token",
  "refreshToken": "jwt_refresh_token",
  "user": {
    "id": "uuid",
    "role": "customer | professional"
  }
}
```

---

## 2.2 Refresh token

`POST /api/v1/auth/refresh`

```json
{
  "refreshToken": "token"
}
```

---

# 3. USERS

## Get current user

`GET /api/v1/users/me`

Response:

```json
{
  "id": "uuid",
  "name": "Ion Popescu",
  "phone": "+40...",
  "role": "professional",
  "createdAt": "date"
}
```

---

## Update user

`PATCH /api/v1/users/me`

```json
{
  "name": "Ion Popescu"
}
```

---

# 4. PROFESSIONALS

## List professionals (SEARCH CORE)

`GET /api/v1/professionals`

Query params:

```
categoryId
city
rating
available
page
limit
```

Response:

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Electrician Ion",
      "category": "electrician",
      "city": "Bucuresti",
      "rating": 4.8,
      "reviewsCount": 120,
      "isVerified": true,
      "profileImage": "url"
    }
  ],
  "page": 1,
  "limit": 20
}
```

---

## Get professional profile

`GET /api/v1/professionals/:id`

Response:

```json
{
  "id": "uuid",
  "name": "Ion Popescu",
  "description": "Electrician autorizat",
  "category": "electrician",
  "city": "Bucuresti",
  "rating": 4.8,
  "reviewsCount": 120,
  "portfolioImages": [
    "url1",
    "url2"
  ],
  "isVerified": true
}
```

---

## Create professional profile

`POST /api/v1/professionals`

```json
{
  "description": "Electrician cu experienta",
  "categoryId": "uuid",
  "city": "Bucuresti"
}
```

---

## Update professional profile

`PATCH /api/v1/professionals/me`

---

# 5. REVIEWS

## Create review

`POST /api/v1/reviews`

```json
{
  "professionalId": "uuid",
  "rating": 5,
  "comment": "Foarte bun, recomand!"
}
```

Rules:

* only authenticated users
* only 1 review per interaction (future constraint)

---

## Get reviews

`GET /api/v1/reviews?professionalId=uuid`

---

# 6. SEARCH

Alias for professionals endpoint.

`GET /api/v1/search`

Same query params as professionals:

* category
* city
* rating
* page
* limit

---

# 7. CHAT (REALTIME + REST)

## 7.1 Conversations list

`GET /api/v1/conversations`

Response:

```json
[
  {
    "id": "uuid",
    "participant": {
      "id": "uuid",
      "name": "Ion"
    },
    "lastMessage": "Salut",
    "updatedAt": "date"
  }
]
```

---

## 7.2 Messages list

`GET /api/v1/messages?conversationId=uuid`

---

## 7.3 Send message (fallback REST)

`POST /api/v1/messages`

```json
{
  "conversationId": "uuid",
  "text": "Salut"
}
```

---

## 7.4 WebSocket Events (PRIMARY CHAT)

Namespace: `/chat`

### Client → Server

* `message:send`
* `typing:start`
* `typing:stop`
* `message:read`

### Server → Client

* `message:receive`
* `typing:update`
* `message:read`

---

# 8. SUBSCRIPTIONS

## Get plans

`GET /api/v1/subscriptions/plans`

---

## Subscribe

`POST /api/v1/subscriptions/subscribe`

```json
{
  "planId": "uuid",
  "paymentMethod": "stripe"
}
```

---

## Current subscription

`GET /api/v1/subscriptions/me`

---

# 9. PAYMENTS

## Create payment intent

`POST /api/v1/payments/create-intent`

```json
{
  "amount": 49.99,
  "currency": "EUR"
}
```

---

# 10. JOB REQUESTS (FUTURE CORE FEATURE)

## Create job request

`POST /api/v1/job-requests`

```json
{
  "categoryId": "uuid",
  "city": "Bucuresti",
  "description": "Am nevoie de electrician urgent"
}
```

---

## List job requests

`GET /api/v1/job-requests`

---

# 11. MEDIA UPLOAD

## Get upload URL

`POST /api/v1/media/upload-url`

```json
{
  "fileType": "image/jpeg"
}
```

### Response:

```json
{
  "uploadUrl": "signed_url",
  "fileUrl": "final_public_url"
}
```

---

# 12. NOTIFICATIONS

## Get notifications

`GET /api/v1/notifications`

---

## Mark as read

`POST /api/v1/notifications/:id/read`

---

# 13. ERROR FORMAT (STRICT)

Toate erorile trebuie să fie standardizate:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message"
  }
}
```

---

# 14. AUTHORIZATION RULES

* JWT required pentru toate endpoint-urile protejate
* role-based access:

  * customer
  * professional
  * admin

---

# 15. PAGINATION RULE

Toate list endpoints:

Query:

```
page
limit
```

Response:

```json
{
  "data": [],
  "page": 1,
  "limit": 20,
  "hasNext": true
}
```

---

# 16. STRICT RULES (IMPORTANT)

DO NOT:

* inventa endpoint-uri noi fără actualizare în acest document
* adăuga GraphQL
* modifica response format
* returna date fără pagination la list endpoints
* amesteca business logic în client

---

# 17. MVP SCOPE API

Acestea sunt endpoint-urile permise în MVP:

* auth
* users
* professionals
* search
* reviews
* chat
* subscriptions
* payments
* media
* notifications

Anything outside this list = OUT OF SCOPE.

---

# 18. FINAL RULE

👉 Dacă un endpoint sau comportament nu este definit aici:

* NU îl implementa
* cere clarificare
* sau adaugă în document înainte de implementare

```
```
