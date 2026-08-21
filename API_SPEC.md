# Project 8: API Endpoint Specification

**Emganwini Nedbank Hub | Master Project Portfolio**  
*Created by Tonde*

---

# 📖 KuvakaHub REST API Specification

- **Base URL:** `https://api.kuvakahub.nedbank.co.zw/api` (Production) / `http://localhost:5000/api` (Development)
- **Version:** `v1.0.0`
- **Data Format:** `application/json`
- **Authentication Scheme:** `Bearer <JWT_TOKEN>` in `Authorization` header

---

## Authentication & Authorization Matrix

| Role | Access Permissions |
| :--- | :--- |
| **Public** | Register, Login, Health check, View public posts |
| **USER / MERCHANT** | View/edit own profile, create/update/delete own posts, AI chat & summarizer |
| **ADMIN** | Full administrative access, view all users, global moderation |

---

## 1. Authentication Endpoints

### 1.1 `POST /api/auth/register`
- **Description:** Registers a new merchant or community user.
- **Auth Required:** No (Public)
- **Request Body:**
```json
{
  "email": "tonde@emganwini.co.zw",
  "password": "SecurePassword123!",
  "fullName": "Tonde Moyo",
  "phoneNumber": "+263771234567",
  "role": "MERCHANT"
}
```
- **Success Response (`201 Created`):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
      "email": "tonde@emganwini.co.zw",
      "fullName": "Tonde Moyo",
      "role": "MERCHANT",
      "creditScore": 650,
      "createdAt": "2026-08-20T10:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```
- **Error Response (`409 Conflict`):**
```json
{
  "success": false,
  "error": {
    "code": "EMAIL_ALREADY_EXISTS",
    "message": "A user with this email address already exists."
  }
}
```

---

### 1.2 `POST /api/auth/login`
- **Description:** Authenticates user credentials and issues a 24-hour JWT token.
- **Auth Required:** No (Public)
- **Request Body:**
```json
{
  "email": "tonde@emganwini.co.zw",
  "password": "SecurePassword123!"
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Authentication successful",
  "data": {
    "user": {
      "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
      "email": "tonde@emganwini.co.zw",
      "fullName": "Tonde Moyo",
      "role": "MERCHANT"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```
- **Error Response (`401 Unauthorized`):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password provided."
  }
}
```

---

### 1.3 `GET /api/auth/me`
- **Description:** Retrieves the authenticated session profile.
- **Auth Required:** Yes (`Bearer <token>`)
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
    "email": "tonde@emganwini.co.zw",
    "fullName": "Tonde Moyo",
    "role": "MERCHANT",
    "creditScore": 650
  }
}
```
- **Error Response (`401 Unauthorized`):**
```json
{
  "success": false,
  "error": {
    "code": "TOKEN_EXPIRED",
    "message": "Your session has expired. Please log in again."
  }
}
```

---

## 2. Users Resource Endpoints (CRUD)

### 2.1 `GET /api/users`
- **Description:** List all users (Admin only) or active merchants.
- **Auth Required:** Yes (`Bearer <token>`)
- **Query Params:** `?page=1&limit=20&role=MERCHANT`
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
      "email": "tonde@emganwini.co.zw",
      "fullName": "Tonde Moyo",
      "role": "MERCHANT",
      "createdAt": "2026-08-20T10:00:00.000Z"
    }
  ]
}
```

---

### 2.2 `GET /api/users/:id`
- **Description:** Get a single user by ID.
- **Auth Required:** Yes (`Bearer <token>`)
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
    "fullName": "Tonde Moyo",
    "email": "tonde@emganwini.co.zw",
    "role": "MERCHANT",
    "postsCount": 12
  }
}
```
- **Error Response (`404 Not Found`):**
```json
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User with specified ID does not exist."
  }
}
```

---

### 2.3 `PUT /api/users/:id`
- **Description:** Update user profile.
- **Auth Required:** Yes (Owner / Admin)
- **Request Body:**
```json
{
  "fullName": "Tonde Moyo (Verified Merchant)",
  "phoneNumber": "+263779998877"
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "User profile updated successfully",
  "data": {
    "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
    "fullName": "Tonde Moyo (Verified Merchant)",
    "phoneNumber": "+263779998877"
  }
}
```

---

### 2.4 `DELETE /api/users/:id`
- **Description:** Deactivate and delete a user account.
- **Auth Required:** Yes (Owner / Admin)
- **Success Response (`204 No Content`)**

---

## 3. Posts & Orders Resource Endpoints (CRUD)

### 3.1 `GET /api/posts`
- **Description:** List marketplace posts with pagination & filtering.
- **Auth Required:** No (Public)
- **Query Params:** `?status=PUBLISHED&limit=10&page=1`
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "data": [
    {
      "id": "a91b2c3d-e4f5-6789-0123-abcdef456789",
      "title": "Fresh Hydroponic Spinach Crate",
      "content": "Grade-A fresh spinach harvested daily in Umguza, available for bulk dispatch.",
      "price": 12.50,
      "status": "PUBLISHED",
      "author": {
        "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
        "fullName": "Tonde Moyo"
      },
      "createdAt": "2026-08-20T11:30:00.000Z"
    }
  ]
}
```

---

### 3.2 `GET /api/posts/:id`
- **Description:** Retrieve details of a single post by ID.
- **Auth Required:** No
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "a91b2c3d-e4f5-6789-0123-abcdef456789",
    "title": "Fresh Hydroponic Spinach Crate",
    "content": "Grade-A fresh spinach harvested daily in Umguza...",
    "price": 12.50,
    "status": "PUBLISHED",
    "author": {
      "id": "c1f8a49e-7164-4e2a-9e12-87f54c9a89d1",
      "fullName": "Tonde Moyo"
    }
  }
}
```

---

### 3.3 `POST /api/posts`
- **Description:** Create a new marketplace post or order request.
- **Auth Required:** Yes (`Bearer <token>`)
- **Request Body:**
```json
{
  "title": "Fresh Hydroponic Spinach Crate",
  "content": "Grade-A fresh spinach harvested daily in Umguza, available for bulk dispatch.",
  "price": 12.50,
  "status": "PUBLISHED",
  "categoryIds": ["b2c3d4e5-f6a7-8901-2345-6789abcdef01"]
}
```
- **Success Response (`201 Created`):**
```json
{
  "success": true,
  "message": "Post created successfully",
  "data": {
    "id": "a91b2c3d-e4f5-6789-0123-abcdef456789",
    "title": "Fresh Hydroponic Spinach Crate",
    "price": 12.50,
    "status": "PUBLISHED",
    "createdAt": "2026-08-20T11:30:00.000Z"
  }
}
```

---

### 3.4 `PUT /api/posts/:id`
- **Description:** Update an existing post.
- **Auth Required:** Yes (Post Author / Admin)
- **Request Body:**
```json
{
  "title": "Fresh Hydroponic Spinach Crate (Discounted)",
  "price": 10.00
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "message": "Post updated successfully",
  "data": {
    "id": "a91b2c3d-e4f5-6789-0123-abcdef456789",
    "title": "Fresh Hydroponic Spinach Crate (Discounted)",
    "price": 10.00
  }
}
```

---

### 3.5 `DELETE /api/posts/:id`
- **Description:** Delete a post.
- **Auth Required:** Yes (Post Author / Admin)
- **Success Response (`204 No Content`)**

---

## 4. AI & Intelligence Endpoints

### 4.1 `POST /api/ai/chat`
- **Description:** Interactive multi-turn conversational AI assistance with session memory.
- **Auth Required:** Yes (`Bearer <token>`)
- **Request Body:**
```json
{
  "message": "How do I calculate my daily cash flow for the Kuvaka loan application?",
  "conversationId": "7c8d9e0f-1a2b-3c4d-5e6f-7a8b9c0d1e2f"
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "reply": "To calculate your daily cash flow for Kuvaka, add all your daily EcoCash and cash receipts, subtract daily direct stock costs, and record the net daily margin over a 30-day period.",
    "tokensUsed": 142
  }
}
```

---

### 4.2 `POST /api/ai/summarize`
- **Description:** Generates a concise 3-sentence summary of long business documents.
- **Auth Required:** Yes (`Bearer <token>`)
- **Request Body:**
```json
{
  "text": "The Emganwini cooperative marketplace saw a 45% increase in monthly trade volume...",
  "temperature": 0.5
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "summary": "Cooperative trade volume in Emganwini increased by 45% this month due to digital payment adoption. Vegetable vendors reported the highest revenue growth across Bulawayo retail nodes. Infrastructure investments in solar power ensured continuous trading without interruption.",
    "tokens": 88
  }
}
```

---

### 4.3 `POST /api/ai/rag`
- **Description:** Queries the RAG pipeline against the official Hub Knowledge Base.
- **Auth Required:** Yes (`Bearer <token>`)
- **Request Body:**
```json
{
  "question": "What is the interest rate for the AgriGrow loan?"
}
```
- **Success Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "question": "What is the interest rate for the AgriGrow loan?",
    "answer": "The AgriGrow Micro-Credit Facility has a monthly interest rate capped at 2.8% on a declining balance with tenures of 3, 6, or 12 months.",
    "sources": [
      {
        "chunkId": 8,
        "score": 0.892
      }
    ]
  }
}
```

---

## 5. Summary of 14 Endpoints
1. `POST /api/auth/register`
2. `POST /api/auth/login`
3. `GET /api/auth/me`
4. `GET /api/users`
5. `GET /api/users/:id`
6. `PUT /api/users/:id`
7. `DELETE /api/users/:id`
8. `GET /api/posts`
9. `GET /api/posts/:id`
10. `POST /api/posts`
11. `PUT /api/posts/:id`
12. `DELETE /api/posts/:id`
13. `POST /api/ai/chat`
14. `POST /api/ai/rag`
