# Future Admin Panel

The current website is intentionally static. This directory is reserved for the future admin interface.

Recommended next phase:
- Add authenticated admin routes (never rely on a front-end-only password).
- Connect Supabase Auth for secure sign-in.
- Store profile, research, blog and media records in database tables.
- Use Supabase Storage for image uploads.
- Replace the static JSON content models with API-backed data access.
- Protect write operations with server-side authorization / Row Level Security.

Do not deploy a public admin login until authentication and authorization are implemented.
