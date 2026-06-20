# Product Authenticity Verification System

A full-stack clone of the "Check Authenticity" feature (Name, Email, Phone, Product Code → genuine/fake check), plus an admin-only backend to generate and manage product codes.

**Stack:** React (Vite) · Node.js / Express · MySQL · JWT auth (admin only)

## Features

- **Public page** (`/`) — anyone enters Full Name, Email, Phone, Product Code → instant Genuine / Already Verified / Fake result.
- **Admin login** (`/admin/login`) — JWT-based, bcrypt-hashed passwords. Admin is the ONLY role that can log in.
- **Admin dashboard** (`/admin/dashboard`) — generate unique product codes (single or bulk), view all codes and their status, view a log of every public verification attempt (with IP, timestamp).
- Rate limiting on the public verify endpoint to prevent code brute-forcing.

## 1. Database setup

1. Make sure MySQL is running.
2. Run the schema:
   ```bash
   mysql -u root -p < backend/models/schema.sql
   ```
   This creates the `auth_verify` database with `admins`, `product_codes`, and `verification_logs` tables.

## 2. Backend setup

```bash
cd backend
cp .env.example .env
# edit .env: set DB_PASSWORD, JWT_SECRET (use a long random string), CLIENT_ORIGIN, etc.
npm install
npm run dev      # or: npm start
```

Backend runs at `http://localhost:5000`.

### Create your first admin account

Easiest way — run the seed script, which creates a **default admin account**:

```bash
npm run seed:admin
```

This creates an admin with:
- **Email:** `admin@example.com`
- **Password:** `Admin@12345`

⚠️ **Change this password immediately after your first login** (especially before deploying anywhere public) — open `backend/seedAdmin.js` and edit `DEFAULT_EMAIL` / `DEFAULT_PASSWORD` to your own values, or add a "change password" feature.

Alternatively, you can call `/api/auth/register` directly with your own credentials instead of using the seed script:

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Your Name","email":"admin@example.com","password":"a-strong-password"}'
```

## 3. Frontend setup

```bash
cd frontend
cp .env.example .env
# edit .env if your backend isn't on localhost:5000
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`.

- Public verification form: `http://localhost:5173/`
- Admin login: `http://localhost:5173/admin/login`

## API Summary

| Method | Endpoint              | Auth   | Description                          |
|--------|------------------------|--------|---------------------------------------|
| POST   | /api/auth/register     | none*  | Create admin (one-time setup only)    |
| POST   | /api/auth/login        | none   | Admin login → returns JWT             |
| GET    | /api/auth/me           | JWT    | Get logged-in admin profile           |
| POST   | /api/products/verify   | none   | Public: verify a product code         |
| POST   | /api/products/codes    | JWT    | Admin: generate new code(s)           |
| GET    | /api/products/codes    | JWT    | Admin: list recent codes              |
| GET    | /api/products/logs     | JWT    | Admin: list recent verification logs  |

\* Remove or protect this route after creating your admin account.

## Security notes

- Passwords are hashed with bcrypt (12 rounds).
- JWT secret must be a long random string in production — never commit `.env`.
- The verify endpoint is rate-limited (20 requests / 15 min per IP) to deter brute-forcing product codes.
- Always serve over HTTPS in production, and set `CLIENT_ORIGIN` to your real frontend domain (CORS).

## Deploying

- Backend: any Node host (Render, Railway, EC2, etc.) + managed MySQL (PlanetScale, RDS, etc.).
- Frontend: `npm run build` in `frontend/` produces a static `dist/` folder you can deploy to Vercel, Netlify, or any static host. Update `VITE_API_URL` to point to your deployed backend.
