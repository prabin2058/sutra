# Sutra Capital Investor Portal (clickable prototype)

One static page, no build step: `index.html` (HTML, CSS and JS together).
Project context for a new chat is in `HANDOFF.md`.

## Run locally

```bash
python3 -m http.server 4173
```

Open http://localhost:4173

## Deploy to Vercel

Option A, dashboard: push this folder to GitHub, then on vercel.com choose
Add New > Project, import the repo, Framework Preset "Other", leave the build
command and output directory empty, and click Deploy.

Option B, CLI, from this folder:

```bash
npx vercel          # preview link
npx vercel --prod   # final link
```

`vercel.json` adds noindex and basic security headers.

## Demo logins

- Admin: admin@sutracapitals.com / admin123 (Super Admin), staff@sutracapitals.com / staff123 (Staff)
- Investor (OTP only, no password): enter phone 9800000001 (or 9811111111), tap Request OTP, enter 123456
- Investors only hold Sutra Capital shares (one number). The admin Share values page is Sutra's own portfolio of companies.

## Notes

- Prototype only: data and passwords are kept in each visitor's own browser
  (localStorage), the OTP is fake, and edits made by an admin are not shared.
- Fonts and sample photos load from the internet.
- Consider Vercel password protection before sending the link to a client.
