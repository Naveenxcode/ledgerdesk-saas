# ledgerdesk-saas
LedgerDesk is a SaaS platform for Chartered Accountants to manage clients, documents, and requests in one place — eliminating dependency on WhatsApp and email for document collection.


## 🗂️ Project Structure

```
ca-saas/
├── backend/
│   ├── prisma/
│   │   └── schema.prisma          # Database schema (User model)
│   ├── src/
│   │   ├── config/
│   │   │   ├── env.js             # Environment variable validation
│   │   │   └── prisma.js          # Prisma client singleton
│   │   ├── controllers/
│   │   │   └── auth.controller.js # HTTP layer: parse req, call service, send res
│   │   ├── middleware/
│   │   │   ├── auth.middleware.js  # JWT verify + role-based access
│   │   │   └── error.middleware.js # Global error + 404 handler
│   │   ├── routes/
│   │   │   └── auth.routes.js     # Route definitions
│   │   ├── services/
│   │   │   └── auth.service.js    # Business logic (signup, login, getUser)
│   │   ├── utils/
│   │   │   ├── jwt.js             # generateToken / verifyToken
│   │   │   └── response.js        # Standardized API responses
│   │   ├── app.js                 # Express app setup
│   │   └── server.js              # Entry point
│   ├── .env.example
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── app/
    │   │   ├── layout.js           # Root layout with AuthProvider
    │   │   ├── page.js             # Root redirect (/ → login or dashboard)
    │   │   ├── login/page.js       # Login page
    │   │   ├── signup/page.js      # CA signup page
    │   │   ├── dashboard/page.js   # CA dashboard (protected)
    │   │   └── client-portal/page.js # Client portal (protected)
    │   ├── components/
    │   │   ├── auth/
    │   │   │   └── AuthCard.js     # Shared auth page wrapper
    │   │   └── ui/
    │   │       ├── Button.js       # Reusable button with loading state
    │   │       └── InputField.js   # Form input with label + error
    │   ├── hooks/
    │   │   └── useAuth.js          # Auth state: token, user, login, logout
    │   ├── services/
    │   │   ├── api.js              # Axios instance with JWT interceptors
    │   │   └── auth.service.js     # Auth API calls
    │   ├── styles/
    │   │   └── globals.css         # Tailwind + global styles
    │   └── utils/
    │       └── AuthContext.js      # React context + useAuthContext hook
    ├── .env.local.example
    ├── next.config.js
    ├── tailwind.config.js
    └── package.json
```

---

## ⚙️ Prerequisites

- Node.js v18+
- PostgreSQL (local or via Docker / Supabase / Neon)
- npm or yarn

---

## 🚀 Getting Started

### 1. Clone and navigate

```bash
git clone <your-repo-url>
cd ca-saas
```

---

### 2. Backend Setup

```bash
cd backend
npm install
```

**Create your `.env` file:**

```bash
cp .env.example .env
```

Edit `.env` with your values:

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/ca_saas_db"
JWT_SECRET="your-super-secret-jwt-key-min-32-chars"
JWT_EXPIRES_IN="7d"
PORT=5000
NODE_ENV=development
FRONTEND_URL="http://localhost:3000"
```

**Run Prisma migrations:**

```bash
# Generate Prisma client
npm run db:generate

# Create the database tables
npm run db:migrate
# Enter a migration name when prompted, e.g.: "init_users"
```

**Start the backend server:**

```bash
npm run dev
```

Backend runs at: `http://localhost:5000`

---

### 3. Frontend Setup

```bash
cd ../frontend
npm install
```

**Create your `.env.local` file:**

```bash
cp .env.local.example .env.local
```

Contents:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

**Start the frontend:**

```bash
npm run dev
```

Frontend runs at: `http://localhost:3000`

---

## 🔐 API Reference

### Base URL: `http://localhost:5000/api`

| Method | Endpoint      | Auth Required | Description              |
|--------|---------------|---------------|--------------------------|
| POST   | /auth/signup  | ❌            | Register a new CA        |
| POST   | /auth/login   | ❌            | Login (CA or Client)     |
| GET    | /auth/me      | ✅ Bearer JWT | Get current user         |

---

### POST `/auth/signup`

**Request Body:**
```json
{
  "name": "Rahul Sharma",
  "email": "rahul@cafirm.com",
  "password": "MyPass@123",
  "confirmPassword": "MyPass@123"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Account created successfully.",
  "data": {
    "user": {
      "id": "uuid-here",
      "name": "Rahul Sharma",
      "email": "rahul@cafirm.com",
      "role": "CA",
      "createdAt": "2024-01-01T00:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### POST `/auth/login`

**Request Body:**
```json
{
  "email": "rahul@cafirm.com",
  "password": "MyPass@123"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Login successful.",
  "data": {
    "user": { "id": "...", "name": "...", "email": "...", "role": "CA" },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### GET `/auth/me`

**Headers:**
```
Authorization: Bearer <your-jwt-token>
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "User fetched successfully.",
  "data": {
    "user": { "id": "...", "name": "...", "email": "...", "role": "CA", "createdAt": "..." }
  }
}
```

---

## 🧱 Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Backend    | Node.js, Express.js                 |
| Database   | PostgreSQL + Prisma ORM             |
| Auth       | JWT (jsonwebtoken) + bcryptjs       |
| Frontend   | Next.js 14 (App Router), React 18   |
| Styling    | Tailwind CSS                        |

---

## 🗺️ Roadmap (Next Features)

- [ ] Feature 2: Client Management (add, list, invite clients)
- [ ] Feature 3: Document Upload by Clients
- [ ] Feature 4: Document Requests from CA → Client
- [ ] Feature 5: Document Status Tracking
- [ ] Feature 6: Email Notifications
- [ ] Feature 7: Client Portal (full)
