# Al-Quds Roastery — Supabase -> MySQL migration

This workspace contains a migration that replaces client-side Supabase usage with a server-side Node.js API backed by MySQL (AeonFree).

What I added:
- `server/` — Express server implementing CRUD endpoints for products, articles, orders, site_settings and admin login; also file upload endpoint.
- `.env` — contains the provided MySQL credentials and image key.
- `create_tables.sql` — SQL script to create the necessary tables in the MySQL database.
- An index.html change: removed Supabase CDN and added a minimal `window.supabase` shim that proxies calls to the server API endpoints.

How to run the server (Windows PowerShell):

1. Install dependencies:

```powershell
cd .\server
npm install
```

2. Start server:

```powershell
npm start
```

The server listens on port defined in `.env` (default 3000). It exposes endpoints under `/api/*` used by the frontend shim.

Notes / next steps:
- Run the SQL in `create_tables.sql` against your AeonFree database (use phpMyAdmin or mysql client) to create tables.
- The image upload endpoint saves files to `uploads/` and returns a public URL like `/uploads/<folder>/<file>`. If you want remote storage (CDN), replace upload handler accordingly and wire in `IMAGE_KEY` usage.
- The admin login endpoint expects `admin_users` rows. Insert an admin user (email/password) after creating the table.

Security:
- Passwords are currently matched in plaintext for compatibility with the original app; please migrate to hashed passwords (bcrypt) for production.
- Ensure `.env` is not committed to version control.

If you want, I can:
- Run quick tests hitting the live AeonFree MySQL to validate queries (requires network access from this environment), or guide you to run them locally.
- Switch the upload handler to use an external image service that uses `IMAGE_KEY` if you provide its API details.
