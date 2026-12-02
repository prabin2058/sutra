# Next session brief: Sutra Capital portal

Written 2026-12-02. Read this first. `HANDOFF.md` is the older, longer log; where the two disagree, this file is newer. The most important change is section 3: the client has changed the business model, so a large part of the current prototype is built on the wrong assumption.

## 1. What this project is
A clickable prototype of the **Sutra Capital investor portal**, built by DarviLab for the client from `Proposal.pdf` and `Storyboard Sutra Capital.pdf`:
- Public website (Home with Investments and Insights sections, company pages, light and dark theme).
- Investor login (phone + OTP) and a read-only investor portal.
- Admin panel for a Super Admin and Staff.

Everything is **one file, `index.html`**, vanilla HTML, CSS and JavaScript with no build step. Data lives in the browser (`localStorage`, key `sutra_proto_v4`). The real product is planned as Next.js, NestJS and PostgreSQL.

- **Repo:** https://github.com/prabin2058/sutra (branch `main`). Vercel deploys it automatically from `main` at https://sutra-green-sigma.vercel.app.
- **Run locally:** `python3 -m http.server 4200` in the project folder, open `http://localhost:4200/index.html`.
- **Ignore:** `sutra-prototype.html` (an old duplicate) and `screenshots/` (untracked).

## 2. Demo accounts
The demo sign-ins and codes are listed in `README.md` (kept out of this file on purpose). In short: one Super Admin and one Staff account, an authenticator code and an OTP that are fixed for the demo, and about 60 fictional investors, including one with a large portfolio and one still awaiting first login.

## 3. The new business model (read carefully)
The client sent this message. "ko" is Nepali for "of".

> Abhishek, bank wala capital ra ramro business model is different hai. Hamro ma cahi people hold shares of Sutra Capital, they do not need to do any transaction through our portal. We do not need companies held, we do not need transactions. Sutra Capital holds different companies ko shares, investors hold Sutra Capital ko shares.

Meaning:
```
Investor -> owns shares of -> Sutra Capital -> owns shares of -> other companies
```
- An investor owns **only Sutra Capital shares, as one number**. They do not own shares per company.
- **Sutra Capital** is the one that owns shares in other companies (listed on NEPSE or not).
- Investors never buy or sell inside the portal. The portal is view-only.
- The client does **not** need "companies held" or transactions.

The current prototype assumes the opposite (each investor holds shares per company, with a buy and sell ledger). This needs a rework.

### Planned rework (not started; the user had not yet said "go")
**Remove**
- The investor "Transactions" tab, "Companies held" tile and per-company Investment portfolio table (portal).
- The admin Transactions page and tab, the Add transaction form, the Holdings tab, and the "Companies held", "Net invested" and "Transactions" tiles.
- The transaction ledger (`S.tx`) and per-company investor holdings (`investor.hold`).

**Change**
- Each investor gets one field: number of Sutra Capital shares. The portal shows shares, value of one Sutra share, and total value.
- Bulk upload columns become: name, phone, citizenship, NID (optional), PAN, number of Sutra Capital shares (the company column goes).
- Admin keeps one action to change an investor's share count, with a reason and authenticator code, recorded in the activity log. No transaction history.

**Keep and reuse**
- The Share values page becomes **Sutra Capital's own portfolio**: companies Sutra owns, listed or not listed, shares owned (Sutra allocation), NAV, total value, time stamps. This is `S.companies`, `S.alloc` and `S.hist`.
- Login, profile, photo, KYC, staff, authenticator checks, activity log, lists with search and pages, all the layout work.

### Open questions to ask the client (my suggested defaults)
1. If an investor buys or sells Sutra shares outside the portal, does the admin still update their count? Default: yes, one "Change shares" action plus the activity log.
2. How is the value of one Sutra Capital share set? Default: calculated as the total value of Sutra's companies divided by Sutra's total shares. The alternative is a price typed by the admin.
3. Where does Sutra's total number of shares come from? Default: the admin enters it once.

## 4. What exists now (before the rework)
- **Public site:** single-scroll Home (hero phone mockup, glass principle cards, Investments grid with parallax, Insights magazine with a Mac-style genie video player). Company detail pages. Light and dark theme toggle (public pages only; login, admin and portal stay light).
- **Investor login:** phone, "Request OTP", then six OTP boxes; only registered, active numbers get an OTP ("Phone number not registered, please contact Sutra Capital."); remember device for 30 days, otherwise 15 minutes of inactivity.
- **Investor portal:** profile card, icon tiles, quick signals and links, portfolio table, read-only Transactions and Notices, profile page with masked ID numbers.
- **Admin:** Dashboard, Investors (search, filter, 25 per page, add and edit with photo and KYC validation, verify KYC), investor page laid out like the LifeRishi reference, Bulk upload, Share values (NEPSE listed or not, NAV, Sutra allocation), Transactions, Notices, Website content, Reports, Staff team (add staff by email), Activity log (device ID, Super Admin only), My profile with photo.
- **Security behaviour (prototype only):** staff sign in with password plus authenticator code; share changes, bulk import and allocation changes need the authenticator code; every log entry stores a device ID (not a MAC address: web pages cannot read one).
- **Roles:** Super Admin, Staff, Investor. Only two things differ between the admin roles: the Staff team page and the Activity log are Super Admin only. All checks run in the browser only; real enforcement must be on the server.

## 5. Code map (index.html)
- **State** `S`: `investors` (name, phone, citizen, nid, pan, dob, gender, email, address fields, photo, kycVerified, `hold` per company, active, invited, reg, since, last), `companies` (id, name, sector, desc, `listed`, `site`, `demo`), `hist` (price history per company), `alloc` (Sutra shares per company), `tx` (ledger), `admins`, `log`, `notices`, `insights`, `site`. Migration flags: `demoCo`, `demoInv`, `demoKyc`, `listV`, `txV`. A saved browser keeps old data, so changes to the data model need a migration flag.
- **Routing:** hash routes in `render()`; delegated clicks use `data-act`, forms use `data-form`.
- **Shared helpers:** `vtool`, `vpager`, `VR.*` registry (search, filters, 25 per page lists), `authGate` (authenticator pop-up), `otpBoxes`, `addTx` and `syncHold` (ledger, to be removed), `profCard` and `profTab`, `invTiles` and `invAside` (admin investor page), `myTiles` and `myAside` (portal), `cname` (adds "(Listed in NEPSE)"), `spark` (trend line), `modal`, `toast`, `log`.
- **Design tokens:** navy `#002679`, yellow `#f5c712`, page `#eef1f7`, white cards, Urbanist font, pill buttons and inputs, no card shadows, z-index scale, only `transform` and `opacity` animate, `prefers-reduced-motion` respected.

## 6. How I worked, and pitfalls
- Edit with small Python scripts doing exact string replacement with asserts, keep a backup of `index.html` in `/private/tmp/claude-501/`, run `node --check` on the extracted script, then test in the browser pane (desktop and 375px phone, and a wide 1600px view for two-column layouts).
- Clear test data with `localStorage.removeItem('sutra_proto_v4')` after tests; sessions are in memory, so a reload signs you out (set `session={...}` in the console, or sign in again).
- **Pitfalls hit before:** `const VR` is declared after other helpers, so registering `VR.x=` too early causes a temporal-dead-zone crash; the admin sidebar styles every `<aside>`, so use a `<div>` for side panels; `grep -o` with context fails on text containing non-ASCII characters, so use Python; a browser `reload` inside a test script cuts the script off.
- Commit message trailer: `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. Push to `main` after tests; Vercel redeploys.
- Do not scrape NEPSE or NepseAlpha. Do not handle paid-library keys. Keep the page free of sideways scroll at 375px.

## 7. Not built, or limited
- Live NEPSE prices (needs a licensed feed; the listed list is entered by hand).
- Nepali calendar dates (dates are Gregorian).
- Real authenticator app, SMS codes for staff, real MAC addresses.
- Real backend: passwords are stored unencrypted in the browser, everything is demo data (fictional investors, companies and prices; portrait photos hotlinked from randomuser.me).
- Ideas not started: a permissions screen, a read-only role, second approver for sensitive changes, "Entered by" column, old and new values in the activity log.

## 8. Suggested opening message for the new chat
"Read NEXT-SESSION.md in the sutra project. The client confirmed investors hold only Sutra Capital shares (one number) and Sutra holds the other companies. Rework the prototype as planned in section 3, using my suggested defaults for the open questions unless I say otherwise."
