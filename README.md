<h1 align="center">SecureBank</h1>

<p align="center">
  A full-stack personal banking web app: a React + Tailwind single-page frontend backed by an Express REST API, SQLite storage, and JWT authentication with role-based admin access.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/React_Router-7-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router 7" />
  <img src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/SQLite-better--sqlite3-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Database Schema](#database-schema)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the App](#running-the-app)
  - [Demo Data](#demo-data)
- [Available Scripts](#available-scripts)
- [Future Improvements](#future-improvements)

---

## Overview

SecureBank simulates a retail banking portal. Customers sign up, log in, open and close bank accounts, record debit transactions against those accounts, and manage their profile and security settings. Administrators get a separate panel to view every user and account in the system and remove users.

The frontend is a Vite-powered React SPA; all data flows through a JSON REST API built with Express and persisted in a local SQLite database via `better-sqlite3`.

---

## Key Features

### Customer

| Feature | Details |
|---|---|
| **Sign up and log in** | Passwords hashed with bcrypt; a signed JWT (24h expiry) is returned on success and stored client-side |
| **Persistent sessions** | On reload, the stored token is validated against `/api/profile`; invalid tokens are cleared automatically |
| **Protected routes** | A `ProtectedRoute` wrapper (React Router `<Outlet />`) redirects unauthenticated users to `/login` |
| **Dashboard** | Total balance across all accounts (formatted in INR), active account count, and transactions this month |
| **Account management** | List accounts with balance, masked account number, and status; create new savings accounts; delete accounts |
| **Money transfers** | Debit any owned account with an amount and description; the balance is updated server-side |
| **Transaction history** | All transactions across the user's accounts, newest first, colour-coded Credit / Debit |
| **Profile** | View and update name, email, and phone |
| **Security center** | Change password (verifies the current password first) and toggle a two-factor-authentication preference flag |

### Admin

| Feature | Details |
|---|---|
| **Role-based access** | `role` is embedded in the JWT; admin routes are guarded by middleware returning `403` for non-admins |
| **User management** | List all users and delete them (self-deletion is blocked) |
| **Accounts overview** | System-wide view of every account joined with its owner's name |
| **Conditional navigation** | The "Admin Panel" sidebar link only renders for admin users |

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| UI | React 19 | Component-based SPA |
| Routing | React Router DOM 7 | Client-side routing, nested and protected routes |
| State | React Context API | Global auth state (`AuthContext`: user, token, login, logout) |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) | Utility-first, responsive layout |
| Build / Dev server | Vite 8 | HMR dev server, production build, `/api` proxy to the backend |
| API | Node.js + Express 5 | REST API with modular routers |
| Database | SQLite via `better-sqlite3` | Synchronous, file-based relational storage with foreign keys and cascades |
| Auth | `jsonwebtoken` | Stateless bearer-token authentication |
| Password hashing | `bcryptjs` | Salted password hashing (cost factor 10) |
| CORS | `cors` | Cross-origin support for the API |
| Linting | ESLint 10 + React Hooks / React Refresh plugins | Code quality |

---

## Architecture

```
┌──────────────────────────┐     /api/* (Vite proxy)     ┌──────────────────────────┐
│  React SPA (Vite :5173)  │ ──────────────────────────▶ │  Express API (:3001)     │
│  AuthContext + Router    │   Authorization: Bearer JWT │  authenticateToken       │
│  Tailwind UI             │ ◀────────────────────────── │  admin role guard        │
└──────────────────────────┘          JSON               └────────────┬─────────────┘
                                                                      │ better-sqlite3
                                                                      ▼
                                                         ┌──────────────────────────┐
                                                         │  server/securebank.db    │
                                                         │  users, accounts,        │
                                                         │  transactions, sessions  │
                                                         └──────────────────────────┘
```

The frontend uses the ES-module root `package.json`, while `server/package.json` sets `"type": "commonjs"` so the backend can use `require()` in the same repository.

---

## Project Structure

```
securebank/
├── public/                    # Static assets (favicon, icons)
├── server/                    # Express backend (CommonJS)
│   ├── index.js               # App entry: middleware + router mounting, PORT 3001
│   ├── db.js                  # SQLite connection, schema creation, demo-data seeding
│   ├── middleware/
│   │   └── auth.js            # JWT generation and verification middleware
│   ├── routes/
│   │   ├── auth.js            # Signup and login
│   │   ├── accounts.js        # Account CRUD (scoped to the logged-in user)
│   │   ├── transactions.js    # Transaction listing and creation + balance update
│   │   ├── profile.js         # Get / update profile
│   │   ├── security.js        # Password change, 2FA toggle
│   │   └── admin.js           # Admin-only user and account management
│   ├── package.json           # { "type": "commonjs" }
│   └── securebank.db          # SQLite database file
├── src/                       # React frontend
│   ├── main.jsx               # Root render: BrowserRouter + AuthProvider
│   ├── App.jsx                # Route table (public + protected layout)
│   ├── context/
│   │   └── AuthContext.jsx    # Auth state, token persistence, session restore
│   ├── components/
│   │   ├── Navbar.jsx         # Header, user initials, logout
│   │   ├── Sidebar.jsx        # Navigation (admin link is role-aware)
│   │   └── ProtectedRoute.jsx # Redirects to /login without a token
│   ├── pages/
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Accounts.jsx
│   │   ├── Transactions.jsx
│   │   ├── Profile.jsx
│   │   ├── Security.jsx
│   │   └── AdminPanel.jsx
│   ├── assets/
│   └── index.css
├── index.html
├── vite.config.js             # React + Tailwind plugins, /api proxy
├── eslint.config.js
└── package.json               # Frontend + backend dependencies and scripts
```

---

## API Endpoints

Base URL: `http://localhost:3001/api`. All endpoints except `/auth/*` require an `Authorization: Bearer <token>` header.

### Auth

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/signup` | Register (`name`, `email`, `phone`, `password`); returns `{ token, user }` |
| `POST` | `/auth/login` | Log in (`email`, `password`); returns `{ token, user }` |

### Accounts

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/accounts` | List the current user's accounts |
| `POST` | `/accounts` | Create an account (`type`, optional `balance`); account number is generated |
| `DELETE` | `/accounts/:id` | Delete one of the current user's accounts |

### Transactions

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/transactions` | List transactions across all of the user's accounts, newest first |
| `POST` | `/transactions` | Create a transaction (`account_id`, `title`, `amount`, `type`: `Credit`/`Debit`); verifies account ownership and adjusts the balance |

### Profile and Security

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/profile` | Get the current user's profile |
| `PUT` | `/profile` | Update `name`, `email`, `phone` |
| `PUT` | `/security/password` | Change password (`currentPassword`, `newPassword`) |
| `PUT` | `/security/2fa` | Set the two-factor flag (`enabled`: boolean) |

### Admin (requires `role = admin`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/admin/users` | List all users (password hashes excluded) |
| `GET` | `/admin/accounts` | List all accounts with owner names |
| `DELETE` | `/admin/users/:id` | Delete a user (cascades to their accounts and transactions); cannot delete self |

---

## Database Schema

Tables are created automatically on server start (`server/db.js`).

| Table | Key columns |
|---|---|
| `users` | `id`, `name`, `email` (unique), `phone`, `password_hash`, `role` (default `user`), `two_factor_enabled`, `created_at` |
| `accounts` | `id`, `user_id` → `users.id` (`ON DELETE CASCADE`), `type`, `account_number` (unique), `balance`, `status` (default `Active`), `created_at` |
| `transactions` | `id`, `account_id` → `accounts.id` (`ON DELETE CASCADE`), `title`, `amount`, `type` (`Credit`/`Debit`), `date` |
| `sessions` | `id`, `user_id`, `device`, `ip`, `last_active` (schema defined; not yet used by the API) |

---

## Getting Started

### Prerequisites

- **Node.js** 20.19+ or 22.12+ (required by Vite 8)
- **npm**
- A C/C++ build toolchain may be needed if a prebuilt `better-sqlite3` binary is not available for your platform

### Installation

```bash
git clone https://github.com/Sarfarajzkhan/securebank.git
cd securebank
npm install
```

All dependencies (frontend and backend) are installed from the root `package.json`.

### Environment Variables

The backend reads the following optional variables:

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3001` | Port for the Express API |
| `JWT_SECRET` | built-in development fallback | Secret used to sign JWTs; **always set this outside local development** |

No `.env` loader is included, so export variables in your shell before starting the server, for example:

```bash
export JWT_SECRET=<your-secret>
```

> If you change `PORT`, also update the `/api` proxy target in `vite.config.js`.

### Running the App

Run the backend and frontend in two terminals:

```bash
# Terminal 1: API server on http://localhost:3001
node server/index.js

# Terminal 2: Vite dev server on http://localhost:5173
npm run dev
```

Open `http://localhost:5173`. Requests to `/api/*` are proxied to the Express server.

### Demo Data

When the `users` table is empty, `server/db.js` seeds one admin user, one customer with two accounts, and a few sample transactions. The demo login details are defined in `seedData()` in `server/db.js`. Delete `server/securebank.db` to reset the database and trigger re-seeding.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server with HMR |
| `npm run build` | Build the frontend for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint across the project |
| `node server/index.js` | Start the Express API server |

---

## Future Improvements

- **Atomic, validated transactions** - wrap insert + balance update in a SQLite transaction, reject non-positive amounts and overdrafts, and support transfers to another account
- **Input validation** - schema validation (e.g. Zod or express-validator) on every request body
- **Real 2FA** - replace the preference flag with TOTP or email OTP verification at login
- **Session tracking** - use the existing `sessions` table to list and revoke active devices
- **Hardened auth** - require `JWT_SECRET` at startup, move tokens to httpOnly cookies, add rate limiting and Helmet
- **Testing and CI** - API tests (Jest + Supertest), component tests (Vitest + React Testing Library), and a GitHub Actions pipeline
- **Developer experience** - `server`/`start` npm scripts, `.env` support, and a single command to run both servers
- **Production database** - migrate to PostgreSQL and stop tracking the SQLite file in Git

---

<p align="center">
  Built by <a href="https://github.com/Sarfarajzkhan">Sarfarajzkhan</a>
</p>
