# Samieyul Islam Yamaan: portfolio

Live site: https://yamaands.github.io/  ·  Admin dashboard: https://yamaands.github.io/admin.html

Every file sits at the top level (no folders), so the whole site can be uploaded
on GitHub with **Add file → Upload files**. GitHub Pages: Settings → Pages →
Source "Deploy from a branch", branch `main`, folder `/ (root)`.

- `site-data.js`: all portfolio content (used until the database is connected, and imported into it on first admin login)
- `config.js`: paste your Supabase Project URL and publishable/anon key here to switch on the admin dashboard
- `database-schema.sql`: run once in Supabase → SQL Editor (tables, security rules, media bucket)
- Full setup, costs and security notes: see the detailed README in the folder version you received.
