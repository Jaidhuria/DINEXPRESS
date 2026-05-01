<div align="center">

<br/>

```
██████╗ ██╗███╗   ██╗███████╗██╗  ██╗██████╗ ██████╗ ███████╗███████╗███████╗
██╔══██╗██║████╗  ██║██╔════╝╚██╗██╔╝██╔══██╗██╔══██╗██╔════╝██╔════╝██╔════╝
██║  ██║██║██╔██╗ ██║█████╗   ╚███╔╝ ██████╔╝██████╔╝█████╗  ███████╗███████╗
██║  ██║██║██║╚██╗██║██╔══╝   ██╔██╗ ██╔═══╝ ██╔══██╗██╔══╝  ╚════██║╚════██║
██████╔╝██║██║ ╚████║███████╗██╔╝ ██╗██║     ██║  ██║███████╗███████║███████║
╚═════╝ ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝╚══════╝
```

<h3>🍽️ Restaurant Management Backend API</h3>

<p><em>Fast &nbsp;·&nbsp; Scalable &nbsp;·&nbsp; Production-Ready &nbsp;·&nbsp; Developer-First</em></p>

<br/>

[![Node.js](https://img.shields.io/badge/Node.js-v14+-43853d?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-v5.2.1-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Latest-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Mongoose](https://img.shields.io/badge/Mongoose-v9.6.1-880000?style=for-the-badge&logo=mongodb&logoColor=white)](https://mongoosejs.com/)

<br/>

[![License](https://img.shields.io/badge/License-ISC-f59e0b?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-6366f1?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Active-22c55e?style=flat-square)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![Maintained](https://img.shields.io/badge/Maintained-Yes-blue?style=flat-square)]()
[![Open Issues](https://img.shields.io/github/issues/Jaidhuria/DINEXPRESS?style=flat-square)](https://github.com/Jaidhuria/DINEXPRESS/issues)

<br/>

**[🚀 Quick Start](#-quick-start)** &nbsp;·&nbsp;
**[📡 API Reference](#-api-routes)** &nbsp;·&nbsp;
**[🔐 Auth Guide](#-authentication--authorization)** &nbsp;·&nbsp;
**[🏗️ Architecture](#%EF%B8%8F-architecture)** &nbsp;·&nbsp;
**[🚢 Deployment](#-deployment)** &nbsp;·&nbsp;
**[🗺️ Roadmap](#%EF%B8%8F-roadmap)**

</div>

---

## 📖 Overview

**DineXpress** is a robust, production-ready RESTful backend API engineered to power modern restaurant and dining management platforms. From user authentication and role-based access control, to menu management, order lifecycle tracking, and restaurant data — DineXpress provides clean, consistent, and well-documented endpoints that any frontend or mobile client can integrate with effortlessly.

Whether you're building a customer-facing ordering app, a restaurant admin dashboard, or a multi-tenant SaaS dining platform, DineXpress gives you a rock-solid foundation to build on.

```
What DineXpress handles:

  🧑 Users & Auth    →   Register, login, JWT issuance, role enforcement
  🏪 Restaurants     →   CRUD, listing, filtering by cuisine / location
  🥘 Menu            →   Items, categories, pricing, availability toggling
  📦 Orders          →   Placement, status tracking, order history
```

---

## ✨ Features

| Category | Feature | Details |
|---|---|---|
| ⚡ Performance | **Express 5** | Latest Express with native async/await & improved error propagation |
| 🍃 Database | **MongoDB + Mongoose 9** | Flexible schemas, indexing, population, and validation built-in |
| 🔐 Security | **JWT Authentication** | Stateless token-based auth with configurable expiry |
| 👮 Access Control | **Role-Based Authorization** | Granular `admin` / `staff` / `user` permission layers |
| 🌐 Integration | **CORS Configured** | Ready for any frontend origin (configurable whitelist) |
| 🛡️ Reliability | **Centralized Error Handling** | Consistent error shapes, async wrapper, no unhandled rejections |
| 🔧 Config | **Environment-Driven** | All secrets and config via `.env` — zero hardcoding |
| 📐 Structure | **MVC Architecture** | Clean separation: Models → Controllers → Routes |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client / Frontend                        │
│              (Browser, Mobile App, Postman, etc.)               │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP Requests
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Express Server                            │
│                                                                 │
│  ┌─────────────┐   ┌────────────────┐   ┌──────────────────┐  │
│  │    CORS     │──▶│ Auth Middleware │──▶│  Route Handlers  │  │
│  │  Middleware │   │  (JWT Verify)  │   │  /api/v1/...     │  │
│  └─────────────┘   └────────────────┘   └────────┬─────────┘  │
│                                                   │             │
│  ┌────────────────────────────────────────────────▼──────────┐ │
│  │                     Controllers                           │ │
│  │  userCtrl  │  restaurantCtrl  │  menuCtrl  │  orderCtrl  │ │
│  └────────────────────────────────────────────────┬──────────┘ │
│                                                   │             │
│  ┌────────────────────────────────────────────────▼──────────┐ │
│  │                  Mongoose Models (ODM)                    │ │
│  │    User  │  Restaurant  │  MenuItem  │  Order            │ │
│  └────────────────────────────────────────────────┬──────────┘ │
└───────────────────────────────────────────────────┼─────────────┘
                                                    │
                 ┌──────────────────────────────────▼──────────────────────────┐
                 │                          MongoDB                             │
                 │    users  │  restaurants  │  menuitems  │  orders            │
                 └─────────────────────────────────────────────────────────────┘
```

### Request Lifecycle

```
Incoming Request
      │
      ├──▶ [1] CORS Middleware       → Validate origin header
      ├──▶ [2] Body Parser           → Parse JSON body
      ├──▶ [3] Route Matching        → Match HTTP method + path
      ├──▶ [4] isAuthenticated       → Verify JWT token (if protected)
      ├──▶ [5] authorizeRole(...)    → Check user role permissions
      ├──▶ [6] catchAsyncErrors()    → Wrap async handler safely
      ├──▶ [7] Controller Logic      → Business logic + DB operations
      └──▶ [8] JSON Response  ──OR── [9] Error Middleware → Formatted error
```

---

## 🛠️ Tech Stack

```
┌──────────────────────────────────────────────────────┐
│  Runtime         Node.js  v14+                       │
│  Framework       Express  v5.2.1                     │
│  Database        MongoDB  (latest)                   │
│  ODM             Mongoose v9.6.1                     │
│  Authentication  JSON Web Tokens (jsonwebtoken)      │
│  Password Hash   bcryptjs                            │
│  Config          dotenv                              │
│  Dev Server      nodemon                             │
└──────────────────────────────────────────────────────┘
```

---

## ⚡ Quick Start

### Prerequisites

| Tool | Version | Link |
|------|---------|------|
| Node.js | v14+ | [nodejs.org](https://nodejs.org/) |
| MongoDB | Latest | [mongodb.com](https://www.mongodb.com/try/download/community) |
| npm | Bundled with Node | — |
| Git | Any | [git-scm.com](https://git-scm.com/) |

> **Tip:** Use [MongoDB Atlas](https://www.mongodb.com/atlas) for a free cloud-hosted database — no local installation needed.

---

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Jaidhuria/DINEXPRESS.git
cd DineXpress
```

**2. Install backend dependencies**

```bash
cd backend
npm install
```

**3. Set up your environment config**

Create `backend/config/config.env`:

```env
# ── Server ────────────────────────────────────────────
PORT=8000
NODE_ENV=development

# ── Database ──────────────────────────────────────────
MONGODB_URI=mongodb://localhost:27017/dinexpress
# MongoDB Atlas: mongodb+srv://<user>:<pass>@cluster.mongodb.net/dinexpress

# ── Authentication ────────────────────────────────────
JWT_SECRET=replace_this_with_a_long_random_secret_string
JWT_EXPIRES_IN=7d
JWT_COOKIE_EXPIRES_IN=7

# ── CORS ──────────────────────────────────────────────
CLIENT_URL=http://localhost:3000
```

> ⚠️ **Never commit `config.env` to Git.** Add it to `.gitignore` immediately.

**4. Start the server**

```bash
# Production mode
npm start

# Development mode (auto-reload)
npx nodemon server.js
```

**5. Verify it's running**

```bash
curl http://localhost:8000/api/health
# → { "status": "ok", "uptime": 3.2 }
```

---

## 📂 Project Structure

```
DineXpress/
│
├── backend/
│   ├── app.js                       # Express app: middleware stack, route mounting, error handler
│   ├── server.js                    # Entry point: MongoDB connect, HTTP server bootstrap
│   ├── package.json
│   │
│   ├── config/
│   │   └── config.env               # All environment variables (never commit this!)
│   │
│   ├── controllers/                 # Pure business logic — one file per resource
│   │   ├── authController.js        # register, login, logout, getMe
│   │   ├── userController.js        # getAllUsers, updateUser, deleteUser
│   │   ├── restaurantController.js  # CRUD + search/filter
│   │   ├── menuController.js        # CRUD + category management
│   │   └── orderController.js       # placeOrder, updateStatus, getHistory
│   │
│   ├── models/                      # Mongoose schemas with validation
│   │   ├── User.js                  # name, email, password (hashed), role, createdAt
│   │   ├── Restaurant.js            # name, cuisine, location, hours, rating
│   │   ├── MenuItem.js              # name, description, price, category, available
│   │   └── Order.js                 # items[], totalAmount, status, user ref, restaurant ref
│   │
│   ├── routes/                      # Thin route definitions → controllers
│   │   ├── userRoutes.js
│   │   ├── restaurantRoutes.js
│   │   ├── menuRoutes.js
│   │   └── orderRoutes.js
│   │
│   ├── middleware/
│   │   ├── auth.js                  # isAuthenticated: verifies JWT, attaches req.user
│   │   ├── authorizeRole.js         # Role guard: authorizeRole('admin', 'staff')
│   │   ├── catchAsyncErrors.js      # HOF wrapper: eliminates try/catch boilerplate
│   │   └── error.js                 # Global error handler: formats all errors uniformly
│   │
│   └── utils/
│       ├── ApiError.js              # Custom error class with statusCode
│       ├── sendToken.js             # JWT generation + cookie setter
│       └── apiFeatures.js           # Query helper: filter, sort, paginate, search
│
├── test.js                          # Manual API test file
└── README.md
```

---

## 📡 API Routes

**Base URL:** `http://localhost:8000/api`

---

### 👤 Authentication & Users

#### `POST /api/users/register` — Register a new user

**Request Body:**
```json
{
  "name": "Riya Sharma",
  "email": "riya@example.com",
  "password": "securePass123",
  "role": "user"
}
```

**Response `201 Created`:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "_id": "64f3a1b2c8e4d5f6a7b8c9d0",
    "name": "Riya Sharma",
    "email": "riya@example.com",
    "role": "user",
    "createdAt": "2024-09-02T10:30:00.000Z"
  }
}
```

---

#### `POST /api/users/login` — Login

**Request Body:**
```json
{
  "email": "riya@example.com",
  "password": "securePass123"
}
```

**Response `200 OK`:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

#### `GET /api/users/me` — Get current user `🔒 Auth`

**Headers:** `Authorization: Bearer <token>`

**Response `200 OK`:**
```json
{
  "success": true,
  "user": {
    "_id": "64f3a1b2c8e4d5f6a7b8c9d0",
    "name": "Riya Sharma",
    "email": "riya@example.com",
    "role": "user"
  }
}
```

---

### 🏪 Restaurants — `/api/restaurants`

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `GET` | `/api/restaurants` | List all restaurants (paginated) | Public |
| `GET` | `/api/restaurants/:id` | Get a single restaurant by ID | Public |
| `POST` | `/api/restaurants` | Create a new restaurant | 🔒 Admin |
| `PUT` | `/api/restaurants/:id` | Update restaurant details | 🔒 Admin |
| `DELETE` | `/api/restaurants/:id` | Delete a restaurant | 🔒 Admin |

**`GET /api/restaurants` — Supported Query Params:**

| Param | Type | Description | Example |
|-------|------|-------------|---------|
| `page` | number | Page number | `?page=2` |
| `limit` | number | Results per page (default: 10) | `?limit=5` |
| `cuisine` | string | Filter by cuisine type | `?cuisine=Italian` |
| `sort` | string | Sort field (`rating`, `name`) | `?sort=-rating` |
| `search` | string | Search by restaurant name | `?search=biryani` |

**Example Response:**
```json
{
  "success": true,
  "count": 3,
  "totalPages": 1,
  "currentPage": 1,
  "restaurants": [
    {
      "_id": "64f3b2c3d9e5f6a7b8c9d1e2",
      "name": "Spice Garden",
      "cuisine": "Indian",
      "rating": 4.7,
      "address": "12 MG Road, Bhopal",
      "isOpen": true
    }
  ]
}
```

---

### 🥘 Menu — `/api/menu`

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `GET` | `/api/menu` | Get all menu items | Public |
| `GET` | `/api/menu/:id` | Get a single item | Public |
| `GET` | `/api/menu/restaurant/:restaurantId` | Get all items for a restaurant | Public |
| `POST` | `/api/menu` | Add a new menu item | 🔒 Admin |
| `PUT` | `/api/menu/:id` | Update a menu item | 🔒 Admin |
| `PATCH` | `/api/menu/:id/toggle` | Toggle item availability | 🔒 Admin/Staff |
| `DELETE` | `/api/menu/:id` | Remove a menu item | 🔒 Admin |

**`POST /api/menu` — Create Menu Item:**
```json
{
  "name": "Paneer Tikka Masala",
  "description": "Creamy, spiced paneer in tomato-based gravy",
  "price": 249,
  "category": "Main Course",
  "restaurant": "64f3b2c3d9e5f6a7b8c9d1e2",
  "isAvailable": true,
  "isVeg": true
}
```

---

### 📦 Orders — `/api/orders`

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `POST` | `/api/orders` | Place a new order | 🔒 Auth |
| `GET` | `/api/orders/my` | Get logged-in user's order history | 🔒 Auth |
| `GET` | `/api/orders/:id` | Get order details by ID | 🔒 Auth |
| `GET` | `/api/orders` | Get all orders (admin view) | 🔒 Admin |
| `PUT` | `/api/orders/:id/status` | Update order status | 🔒 Admin/Staff |
| `DELETE` | `/api/orders/:id` | Cancel an order | 🔒 Auth |

**`POST /api/orders` — Place an Order:**
```json
{
  "restaurant": "64f3b2c3d9e5f6a7b8c9d1e2",
  "items": [
    { "menuItem": "64f4c3d4e0f6a7b8c9d2e3f4", "quantity": 2 },
    { "menuItem": "64f4c3d4e0f6a7b8c9d2e3f5", "quantity": 1 }
  ],
  "deliveryAddress": "42 Neem Street, Bhopal",
  "paymentMethod": "cash"
}
```

**Order Status Flow:**
```
pending → confirmed → preparing → out_for_delivery → delivered
                                                    ↘ cancelled
```

**`GET /api/orders/:id` — Response:**
```json
{
  "success": true,
  "order": {
    "_id": "64f5d4e5f1a7b8c9d3e4f5a6",
    "user": { "name": "Riya Sharma", "email": "riya@example.com" },
    "restaurant": { "name": "Spice Garden" },
    "items": [
      { "name": "Paneer Tikka Masala", "quantity": 2, "price": 249 }
    ],
    "totalAmount": 498,
    "status": "preparing",
    "createdAt": "2024-09-02T11:00:00.000Z"
  }
}
```

---

## 🔐 Authentication & Authorization

### JWT Auth Flow

```
┌─────────┐                      ┌──────────────┐           ┌─────────┐
│  Client │                      │  DineXpress  │           │ MongoDB │
└────┬────┘                      └──────┬───────┘           └────┬────┘
     │                                  │                        │
     │  POST /api/users/login           │                        │
     │  { email, password }             │                        │
     │ ───────────────────────────────▶ │                        │
     │                                  │  Find user by email    │
     │                                  │ ──────────────────────▶│
     │                                  │ ◀────────────────────── │
     │                                  │  Compare bcrypt hash   │
     │                                  │  Sign JWT (secret+exp) │
     │  200 OK { token: "eyJ..." }      │                        │
     │ ◀─────────────────────────────── │                        │
     │                                  │                        │
     │  GET /api/orders/my              │                        │
     │  Authorization: Bearer eyJ...    │                        │
     │ ───────────────────────────────▶ │                        │
     │                                  │  jwt.verify(token)     │
     │                                  │  Attach user to req    │
     │                                  │  authorizeRole check   │
     │  200 OK { orders: [...] }        │                        │
     │ ◀─────────────────────────────── │                        │
```

### Role Permissions Matrix

| Permission | `user` | `staff` | `admin` |
|---|:---:|:---:|:---:|
| View restaurants & menu | ✅ | ✅ | ✅ |
| Place orders | ✅ | ✅ | ✅ |
| View own orders | ✅ | ✅ | ✅ |
| Update order status | ❌ | ✅ | ✅ |
| Toggle menu availability | ❌ | ✅ | ✅ |
| Create / Edit / Delete restaurants | ❌ | ❌ | ✅ |
| Create / Edit / Delete menu items | ❌ | ❌ | ✅ |
| View all users | ❌ | ❌ | ✅ |
| View all orders | ❌ | ❌ | ✅ |

### Sending the Token

```bash
# curl
curl -H "Authorization: Bearer YOUR_TOKEN_HERE" \
     http://localhost:8000/api/orders/my

# JavaScript fetch
const res = await fetch('/api/orders/my', {
  headers: { 'Authorization': `Bearer ${token}` }
});

# Axios
axios.get('/api/orders/my', {
  headers: { Authorization: `Bearer ${token}` }
});
```

---

## 🛡️ Middleware Deep Dive

### `catchAsyncErrors.js`

Eliminates repetitive `try/catch` blocks across every controller.

```js
// ❌ Without catchAsyncErrors — repetitive boilerplate
export const getRestaurant = async (req, res, next) => {
  try {
    const restaurant = await Restaurant.findById(req.params.id);
    res.json({ success: true, restaurant });
  } catch (error) {
    next(error);
  }
};

// ✅ With catchAsyncErrors — clean and minimal
export const getRestaurant = catchAsyncErrors(async (req, res, next) => {
  const restaurant = await Restaurant.findById(req.params.id);
  res.json({ success: true, restaurant });
});
```

---

### `authorizeRole.js`

Factory middleware that accepts one or more allowed roles. Mount it after `isAuthenticated`.

```js
// Admin only
router.delete('/:id', isAuthenticated, authorizeRole('admin'), deleteRestaurant);

// Admin or staff
router.patch('/:id/status', isAuthenticated, authorizeRole('admin', 'staff'), updateOrderStatus);

// Everyone logged in (no role restriction)
router.get('/my', isAuthenticated, getMyOrders);
```

---

### `error.js` — Global Error Handler

All error types are caught and formatted into a consistent response shape.

```js
// Throw a custom error anywhere in the app
throw new ApiError('Restaurant not found', 404);

// Mongoose CastError (bad ObjectId) → auto-handled
// Mongoose ValidationError (missing required field) → auto-handled
// Duplicate key error (email already exists) → auto-handled
// JWT errors (invalid / expired) → auto-handled
```

**Unified error response shape:**
```json
{
  "success": false,
  "message": "Restaurant not found",
  "statusCode": 404,
  "stack": "... (development mode only)"
}
```

---

## 📋 HTTP Status Codes Reference

| Code | Meaning | When Used |
|------|---------|-----------|
| `200` | OK | Successful GET, PUT, PATCH |
| `201` | Created | Successful POST (new resource created) |
| `204` | No Content | Successful DELETE |
| `400` | Bad Request | Validation error, malformed input |
| `401` | Unauthorized | Missing or invalid JWT token |
| `403` | Forbidden | Valid token but insufficient role |
| `404` | Not Found | Resource doesn't exist |
| `409` | Conflict | Duplicate entry (e.g. email already in use) |
| `500` | Internal Server Error | Unexpected server-side failure |

---

## ⚙️ Environment Variables Reference

| Variable | Required | Default | Description |
|----------|:--------:|---------|-------------|
| `PORT` | No | `8000` | HTTP server port |
| `NODE_ENV` | No | `development` | `development` or `production` |
| `MONGODB_URI` | ✅ | — | Full MongoDB connection string |
| `JWT_SECRET` | ✅ | — | Long, random string for signing JWTs |
| `JWT_EXPIRES_IN` | No | `7d` | Token lifetime (e.g. `1d`, `2h`, `30m`) |
| `JWT_COOKIE_EXPIRES_IN` | No | `7` | Cookie expiry in days |
| `CLIENT_URL` | No | `*` | Allowed CORS origin for browser clients |

> 💡 Generate a secure `JWT_SECRET` with:
> ```bash
> node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
> ```

---

## 🧪 Testing

### Manual Testing with `test.js`

```bash
cd DineXpress
node test.js
```

### Testing with `curl`

```bash
# Register a new user
curl -X POST http://localhost:8000/api/users/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","password":"Test@1234"}'

# Login
curl -X POST http://localhost:8000/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test@1234"}'

# Access a protected route (paste your token)
curl http://localhost:8000/api/users/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"

# Get all restaurants (public)
curl http://localhost:8000/api/restaurants

# Place an order (replace token and IDs)
curl -X POST http://localhost:8000/api/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "restaurant": "RESTAURANT_ID",
    "items": [{ "menuItem": "ITEM_ID", "quantity": 2 }],
    "deliveryAddress": "42 Neem Street, Bhopal",
    "paymentMethod": "cash"
  }'
```

### Recommended Tools

- **[Postman](https://www.postman.com/)** — Full-featured GUI for API testing, supports environment variables and auto-token injection
- **[Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client)** — Lightweight API client built directly into VS Code
- **[REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)** — Send requests from `.http` files inside VS Code

---

## 🚢 Deployment

### Option 1: Render *(Recommended — Free Tier Available)*

1. Push your code to GitHub
2. Go to [render.com](https://render.com) → **New Web Service**
3. Connect your GitHub repo and configure:
   - **Build Command:** `cd backend && npm install`
   - **Start Command:** `cd backend && node server.js`
4. Add environment variables in Render's dashboard:
   ```
   MONGODB_URI  =  your_atlas_connection_string
   JWT_SECRET   =  your_generated_secret
   NODE_ENV     =  production
   PORT         =  8000
   ```

---

### Option 2: Railway

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and initialize project
railway login
railway init

# Set environment variables
railway variables set MONGODB_URI=... JWT_SECRET=... NODE_ENV=production

# Deploy
railway up
```

---

### Option 3: VPS / DigitalOcean (Ubuntu)

```bash
# Install Node.js on the server
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Clone and install dependencies
git clone https://github.com/Jaidhuria/DINEXPRESS.git
cd DineXpress/backend
npm install --production

# Use PM2 for process management
npm install -g pm2
pm2 start server.js --name "dinexpress"
pm2 save && pm2 startup

# Set up Nginx as a reverse proxy (optional but recommended)
# proxy_pass http://localhost:8000 → your domain with SSL
```

---

## 🔒 Security Best Practices

The following packages are strongly recommended for production:

```bash
npm install helmet express-rate-limit express-mongo-sanitize xss-clean
```

```js
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';
import mongoSanitize from 'express-mongo-sanitize';
import xss from 'xss-clean';

// Set security HTTP headers
app.use(helmet());

// Sanitize NoSQL injection attempts
app.use(mongoSanitize());

// Sanitize XSS (user input containing HTML/JS)
app.use(xss());

// Rate-limit auth routes (100 req / 15 min per IP)
const limiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 100 });
app.use('/api/users/login', limiter);
app.use('/api/users/register', limiter);
```

Additional hardening checklist:

- [x] Passwords hashed with `bcryptjs` (already in place)
- [x] JWT secrets stored in `.env` (never hardcoded)
- [ ] Add `helmet()` for security headers
- [ ] Add `express-rate-limit` on auth routes
- [ ] Add `express-mongo-sanitize` for NoSQL injection
- [ ] Serve over HTTPS in production (use a cloud provider or Let's Encrypt)
- [ ] Set `NODE_ENV=production` to suppress stack traces in error responses

---

## 🗺️ Roadmap

Planned features for upcoming releases:

- [ ] **v1.1** — Full-text search on restaurant names and menu items
- [ ] **v1.2** — Image upload via Cloudinary (restaurant & menu item photos)
- [ ] **v1.3** — Review & rating system for restaurants and menu items
- [ ] **v1.4** — Real-time order status updates with Socket.io
- [ ] **v1.5** — Payment gateway integration (Razorpay / Stripe)
- [ ] **v1.6** — Email notifications (order confirmation, status updates via Nodemailer)
- [ ] **v2.0** — Multi-tenant support (each restaurant owner manages their own space)
- [ ] **v2.1** — Admin analytics dashboard (revenue, orders/day, popular items)
- [ ] **v2.2** — Swagger / OpenAPI documentation auto-generation

> Have a feature idea? [Open an issue](https://github.com/Jaidhuria/DINEXPRESS/issues/new) and let's discuss it!

---

## 🐛 Troubleshooting & FAQ

**MongoDB connection fails on startup**
> Ensure MongoDB is running locally (`mongod`) or that your Atlas connection string is correct and your IP is whitelisted in Atlas Network Access.

**JWT token is always invalid**
> `JWT_SECRET` must be identical between token signing and verification. Changing this secret invalidates all previously issued tokens.

**CORS error from the browser**
> Set `CLIENT_URL` in `config.env` to match your frontend's exact origin — including the port (e.g. `http://localhost:3000`). No trailing slash.

**`Cannot find module` errors after cloning**
> Run `npm install` inside the `backend/` directory, not the project root.

**`req.user` is undefined in a controller**
> The `isAuthenticated` middleware wasn't mounted before your route. Check route definition order in your router file.

---

## 🤝 Contributing

Contributions are what make open source amazing — any contribution you make is greatly appreciated.

**Before contributing:**
- Check existing [issues](https://github.com/Jaidhuria/DINEXPRESS/issues) and [pull requests](https://github.com/Jaidhuria/DINEXPRESS/pulls)
- Read this README to understand the project's structure and conventions

**Steps:**

1. Fork the repository
2. Create a feature branch
   ```bash
   git checkout -b feature/add-reviews-endpoint
   ```
3. Make your changes with clear commits
   ```bash
   git commit -m "feat(orders): add cancel order endpoint"
   git commit -m "fix(auth): handle expired token gracefully"
   git commit -m "docs: update API routes table"
   ```
4. Push your branch
   ```bash
   git push origin feature/add-reviews-endpoint
   ```
5. Open a Pull Request with a clear title and description of what changed and why

### Commit Message Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Use For |
|--------|---------|
| `feat:` | New features |
| `fix:` | Bug fixes |
| `docs:` | Documentation updates |
| `refactor:` | Code restructuring (no behavior change) |
| `test:` | Adding or updating tests |
| `chore:` | Dependency updates, config, tooling |

---

## 📝 License

This project is licensed under the **ISC License**. See the [LICENSE](LICENSE) file for full details.

---

<div align="center">

<br/>

Built with ❤️ by **[Jaidhuria](https://github.com/Jaidhuria)**

<br/>

If this project helped you, please consider giving it a ⭐ — it means a lot!

<br/>

[![GitHub stars](https://img.shields.io/github/stars/Jaidhuria/DINEXPRESS?style=social)](https://github.com/Jaidhuria/DINEXPRESS/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/Jaidhuria/DINEXPRESS?style=social)](https://github.com/Jaidhuria/DINEXPRESS/network/members)

</div>
