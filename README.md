# The Card Vault — Baseball Card Storefront

A React + Vite storefront with an Express + Prisma authentication API starter. The shop supports guest checkout as the intended purchase path, with optional customer accounts for future order history.

## Requirements

- Node.js 20 LTS recommended
- PostgreSQL 14+

## Install

```bash
npm install
cp .env.example .env
```

Edit `.env` and set `DATABASE_URL` to your PostgreSQL database.

## Create the database tables

```bash
npm run db:generate
npm run db:migrate
```

When Prisma asks for a migration name, use `init`.

## Run the storefront and API

In terminal 1:

```bash
npm run dev:api
```

In terminal 2:

```bash
npm run dev
```

Open the Vite URL, normally http://localhost:5173. Vite proxies `/api` requests to the Express API on port 4000.

## Customer accounts included

- Account registration with server-side input validation
- Password hashing with bcrypt (12 rounds)
- Login and logout
- Random session tokens; only SHA-256 token hashes are stored in PostgreSQL
- HttpOnly, SameSite=Lax session cookies (Secure cookies when `NODE_ENV=production`)
- Session expiration after 14 days
- Rate limiting on authentication endpoints
- Signed-in customer order-history endpoint, scoped to the authenticated user's ID
- Customer account panel in the storefront
- Guest checkout remains available and does not require an account

## Important limitations before launch

This is a development foundation, not a production-ready store. Product catalog, cart, admin tools, and checkout are still prototype UI. No live order creation, payment collection, shipping labels, email verification, password reset, CSRF/origin hardening, admin authorization, inventory reservation, or payment webhooks have been implemented. The order-history endpoint will show records only after a trusted order-creation/payment workflow links an order to a signed-in user's `userId`.

Before production: enforce HTTPS, set a strict `APP_ORIGIN`, add CSRF protection/origin validation, add email verification and password reset, review privacy/retention requirements, add monitoring/backups, implement role-protected admin routes, and complete the Stripe Checkout + webhook flow. Never trust a browser redirect as proof of payment. Keep all secrets in environment variables and never commit `.env`.

## Project layout

- `src/` — React storefront
- `server/index.js` — Express authentication and account API
- `prisma/schema.prisma` — PostgreSQL schema
- `.env.example` — environment variable template
