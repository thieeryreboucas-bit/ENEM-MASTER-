# ENEM Study — Complete Local MVP
This is a single Next.js app with API routes using SQLite (better-sqlite3).

## How to run locally
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start dev server:
   ```bash
   npm run dev
   ```
3. Open http://localhost:3000

Default behavior:
- Register users via /signup
- Login via /login (sets cookie)
- Dashboard at /dashboard
- Admin panel at /admin/users (no auth gate in UI - use API restrictions later)

Security note: this is an MVP scaffold. Replace secret and add proper auth checks for admin endpoints before production.
