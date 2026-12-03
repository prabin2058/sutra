# Next session brief: Sutra Capital portal

Written 2026-12-02, updated 2026-12-03. Read this first. `HANDOFF.md` is the older, longer log; where the two disagree, this file is newer. Section 3 explains the new business model, which the prototype now follows.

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

### Rework done (2026-12-03)
The prototype now follows this model. Defaults used for the open questions: (1) the admin keeps one "Change shares" action (reason, authenticator code, activity log), no transaction history; (2) the value of one Sutra share is calculated: value of Sutra's companies divided by Sutra's total shares; (3) the admin enters Sutra's total shares once (Share values page, "Change", authenticator code and log). Confirm these three with the client.

- **Removed:** the transaction ledger (`S.tx`), the Transactions page, tab and portal tab, Add transaction, the Holdings tab, per-company investor holdings (`investor.hold`), "Companies held" and "Net invested".
- **Added:** `investor.shares` (one number), `S.sutra.totalShares`, helpers `portVal`, `navNow`, `navHist`, `sharesTot`, `sutraTS`, and a new `totals(inv)` returning shares, value per share, worth, change and ownership %.
- **Share values page** is Sutra's own portfolio (`S.companies`, `S.alloc`, `S.hist`) with a header: portfolio value, total shares, value of one share, shares held by investors.
- **Bulk upload / CSV export** columns: name, phone, citizenship, NID, PAN, shares.
- **Migration** flag `sutraV`: sums old `hold` into `shares`, drops `S.tx`, sets total shares to about 1.25 times what investors hold.

## 4. What exists now
- **Public site:** single-scroll Home (hero phone mockup, glass principle cards, Investments grid with parallax, Insights magazine with a Mac-style genie video player). Company detail pages. Light and dark theme toggle (public pages only; login, admin and portal stay light).
- **Investor login:** phone, "Request OTP", then six OTP boxes; only registered, active numbers get an OTP ("Phone number not registered, please contact Sutra Capital."); remember device for 30 days, otherwise 15 minutes of inactivity.
- **Investor portal:** profile card, icon tiles, quick signals and links, portfolio table, read-only Transactions and Notices, profile page with masked ID numbers.
- **Admin:** Dashboard, Investors (search, filter, 25 per page, add and edit with photo and KYC validation, verify KYC), investor page laid out like the LifeRishi reference, Bulk upload, Share values (NEPSE listed or not, NAV, Sutra allocation), Transactions, Notices, Website content, Reports, Staff team (add staff by email), Activity log (device ID, Super Admin only), My profile with photo.
- **Security behaviour (prototype only):** staff sign in with password plus authenticator code; share changes, bulk import and allocation changes need the authenticator code; every log entry stores a device ID (not a MAC address: web pages cannot read one).
- **Roles:** Super Admin, Staff, Investor. Only two things differ between the admin roles: the Staff team page and the Activity log are Super Admin only. All checks run in the browser only; real enforcement must be on the server.

## 5. Code map (index.html)
- **State** `S`: `investors` (name, phone, citizen, nid, pan, dob, gender, email, address fields, photo, kycVerified, `shares` (Sutra Capital shares, one number), active, invited, reg, since, last), `companies` (id, name, sector, desc, `listed`, `site`, `demo`), `hist` (price history per company), `alloc` (Sutra shares per company), `sutra` (`totalShares`), `admins`, `log`, `notices`, `insights`, `site`. Migration flags: `demoCo`, `demoInv`, `demoKyc`, `listV`, `txV`, `sutraV`. A saved browser keeps old data, so changes to the data model need a migration flag.
- **Routing:** hash routes in `render()`; delegated clicks use `data-act`, forms use `data-form`.
- **Shared helpers:** `vtool`, `vpager`, `VR.*` registry (search, filters, 25 per page lists), `authGate` (authenticator pop-up), `otpBoxes`, `profCard` and `profTab`, `invTiles` and `invAside` (admin investor page), `myTiles` and `myAside` (portal), `cname` (adds "(Listed in NEPSE)"), `spark` (trend line), `modal`, `toast`, `log`.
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
"Read NEXT-SESSION.md in the sutra project. The prototype now follows the new model (investors hold only Sutra Capital shares). Next: <your request>."

## 9. Update: companies per investor
Each investor has `cos` (company ids set in Add/Edit investor). The investor portal and the admin investor Overview show only those companies, in the listed and privately held tables, with Sutra's share count, NAV and total value from Share values. The Share values page still lists all of Sutra's companies. Migration flag `cosV` gave the demo investors sample companies (Sita Sharma: one listed, one private). Bulk upload does not set companies yet.
