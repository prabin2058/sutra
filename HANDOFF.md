> **Update 2026-12-03:** the business model changed. Investors hold only Sutra Capital shares (one number) and the transaction ledger and per-company holdings were removed. Where this log mentions transactions, holdings or the Transactions page, it is out of date. See `NEXT-SESSION.md`.

# Sutra Capital Investor Portal: project handoff

Paste this file (or tell Claude to read it) at the start of a new chat so it has the full context.

## 1. What this is
A clickable prototype of the **Sutra Capital(s) Investor Portal**, built by DarviLab from `Proposal.pdf` and `Storyboard Sutra Capital.pdf`.
- Public website: Home, Investments (+ company detail pages), Insights (articles and videos).
- Investor login and portal (private holdings, notices, profile).
- Admin panel with Super Admin and Staff roles.
- The real product will use Next.js, NestJS and PostgreSQL (Django + DRF was recommended if the stack is free to choose). This prototype is **one HTML file with vanilla JS, no build step**.

## 2. Files and how to run
- **`sutra-prototype.html`**: the whole prototype (HTML, CSS, JS in one file, ~1,000 lines, long lines).
- `.claude/launch.json`: preview server named `sutra-proto`, `python3 -m http.server 4173`. Open `http://localhost:4173/sutra-prototype.html`.
- `screenshots/`: four Insights page screenshots.
- Backups of earlier states sit in `/private/tmp/claude-501/` (`s_backup_*.html`); may be cleared on reboot.
- Edit tip: macOS `sed -i` needs `''`; Python string replacement was used for most edits.

## 3. Architecture
- **Hash routing** in `render()`: `#/home` (single scroll: hero, principles, Investments, Insights), `#/home/investments` and `#/home/insights` (scroll to those sections; old `#/investments` and `#/insights` redirect), `#/investments/{companyId}`, `#/login`, `#/portal/{overview|notices}`, `#/admin-login`, `#/admin/{dash|investors|upload|prices|notices|content|reports|activity|profile}`, `#/admin/investors/{id}`.
- **State** object `S`, saved to `localStorage` key `sutra_proto_v4`. Investor "remember device" key `sutra_dev`. Session is in memory only (a reload signs you out, except remembered investors).
- **Events:** delegation on `data-act` (clicks) and `data-form` (submits). Helpers: `modal()`, `mclose()`, `confirmBox()`, `toast()`, `log()`, `save()`, `render()`, `esc()`, `ic(name,size)`.
- **Seed data** has companies c1 to c3, insights i1 to i5, investors, notices. Sample extras are merged into saved data on load without overwriting admin edits (`CO_DEF`, `INS_DEF`).
- Admin check helper: `isStaff()`. URL check: `safeUrl()`.

## 3. Demo accounts
- **Admin:** `admin@sutracapitals.com` / `admin123` (Super Admin); `staff@sutracapitals.com` / `staff123` (Staff). Old usernames `admin` and `staff` still work.
- **Investor login (OTP only, no passwords):** phone `9800000001` (Sita Sharma) or `9811111111` (Kiran Joshi, awaiting first login); demo OTP always `123456`.

## 4. Design system
- Colours: primary navy `#002679`; secondary yellow `#f5c712`; ink `#181818`, `#4a5164`, `#666d82`; page background `#eef1f7`; cards white; soft blue `#e9edf6`; admin sidebar `#001a5c`; success `#1f7a4d`; error `#b3382c`.
- Font: **Urbanist** (Google Fonts), weights 400 to 800. Body 16px; h1 up to 56px; pill buttons and inputs (999px); cards 12px corners, no shadows.
- **Light and dark (public pages only):** the landing page and company pages have a sun/moon toggle in the navbar. The choice is saved in `localStorage` (`sutra_theme`); the first visit follows the visitor's system setting. Colours are tokens on `:root`, dark values live in `:root[data-theme="dark"]`, and `applyTheme(route)` forces light on login, admin and the investor portal. A small script in `<head>` sets the theme before first paint (no flash). Glass, spotlight and blob colours are tokens (`--glass*`, `--pillar*`, `--gb*`).
- **Sample data for lists:** 97 fictional listed companies (`demo:true`, `site:false`) a sample investor Maya Shrestha (`9800000005`, ~60 holdings) and 54 more fictional investors (60 in total, so the Investors list has 3 pages) are added once on first load (`S.demoCo`, `S.demoInv`). Only companies with `site !== false` appear on the public website; the admin tick box "Show on the public website" (company form) publishes one.
- **Lists (search, filters, 25 per page):** shared helper `vtool`/`vpager`/`VR.*` powers admin Share values (search, sector, price movement; unsaved edits kept across pages in `PD`), an investor's Holdings tab in admin, and the investor portal portfolio. Admin investors list is paged too. Holdings modals (Edit shares, Add investor) show held companies and a search to add more.
- **Investor form (Add/Edit):** photo (JPG/PNG/WebP, 5 MB max, min 200x200, cropped to 480x600 JPEG), full name, date of birth (18+), gender, mobile (96/97/98 + 8 digits, unique), email, occupation, citizenship number (unique) with issue district and date (not before age 16), NID (10 digits, optional, unique), PAN (9 digits, optional), BOID/Demat (16 digits, optional), permanent address (province, district, municipality, ward 1-35, tole). Inline errors under each field via `invCheck`/`invShow`. Required for new investors; investors added before this change (no `citizen`) can be edited without the new fields. On the investor page: a profile card (photo, status, KYC progress with the missing items, mobile, email, location) above the KPI cards, and a "Profile & account" tab with four cards (Personal, Identity documents, Permanent address, Account and sign-in). Identity numbers are masked by default; "Show numbers" reveals them and writes "Viewed identity numbers of NAME" to the activity log. The photo is also the avatar in the investors list. NID/PAN/BOID formats are assumptions; adjust the regexes in `invCheck` if the real formats differ.
- **Random demo details:** every sample investor (u1-u6, u10-u63) gets random but valid details (gender, date of birth, email at example.com, occupation, citizenship/NID/PAN/BOID, address, registered and sign-in dates) and a placeholder portrait hotlinked from randomuser.me (`/api/portraits/men|women/N.jpg`), added once (`S.demoKyc`). Photos are round everywhere; if an image cannot load, the initial shows instead.
- Light look: grey-blue page, white cards, white navbar. Glass effects are used on purpose (floating navbar, principle cards).
- UI rules from ibelick/ui-skills were applied: tabular numbers, dvh, z-index scale, only animate transform and opacity, `prefers-reduced-motion` support, focus trap and restore in dialogs, accessible names, noindex meta for staging.

## 5. What has been built

### Auth and security (decisions)
- Investor login is **OTP only (no passwords)**: the admin registers the phone number; on the login page the investor enters the mobile number, taps **Request OTP**, then enters the 6-digit code below (the OTP boxes, Remember device and Sign in are hidden until a code is requested; then the number locks with a Change number link). Resend after 30s, 5 wrong tries lock the device (demo). Unregistered or inactive numbers get the same generic message (no user enumeration). "Awaiting first login" clears at the first successful OTP sign-in. Removed: activation page, password set-up, investor change-password, forgot-password, Reset access.
- OTP entry is **6 separate boxes**: auto-advance, backspace, arrow keys, paste (also from anywhere on the page), `one-time-code` autofill, auto-submit on the sixth digit, shake on error.
- Production notes given: hashed 6-digit CSPRNG OTP, 5-minute expiry, limited tries and resends, Argon2id, lockout, HttpOnly secure cookies, audit log, MFA for admins.
- Login pages (investor, admin) have **no navbar**; a full-height navy side panel with the logo. Admin login (email + password, footer link "Staff sign in") is unchanged.
- Admin **My profile** page: email, role, change password (current, new, confirm; rules enforced). The admin can add, change or remove a profile photo there (square 400x400 JPEG, up to 5 MB; shown round in the top bar). Investors have a read-only profile page and no password.

### Share values and valuation
- Worth = shares x share value; total = sum; top card "Average value per share" is the weighted average (total worth / total shares). Prices are set manually by the admin (Share values page, bulk CSV). Production advice: append-only price history, maker-checker, exact decimals, "Price not available" not 0, disclaimer.
- NEPSE / NepseAlpha data: **not scraped**. NEPSE's API returns 401 and NepseAlpha has Cloudflare bot protection plus robots rules. Agreed approach: official/licensed feed, or an "Import prices" CSV (not built yet).

### Admin panel
- Every admin page shows its title and a one-line description (`titles` and `subs` in `pAdmin`) in the white top bar, on the same row as the profile menu; the page's action buttons (Add investor, Add company, ...) sit in that same row between the title and the profile menu. Below 1100px they wrap to a second row inside the bar. Exception: on Investors and Share values, Add investor / Add company sit at the right end of the search and filter row (`.tbadd`, passed to `vtool` as its last argument); on phones they are the round floating + button.
- Dashboard "Welcome, {name}", KPI cards, worth-by-company donut, recent activity. White top bar with profile menu; no search.
- Investors list: filters (Active / Awaiting first login / Inactive), horizontally scrolling table on mobile with sticky first column. Status is two flags: `active` and `invited`. Investor detail page: holdings (with reason log), account (reset access), activity.
- Share values page with **Add company** button; Website content page for company, insight, home text and home picture editing.
- Website content: Home picture upload, Home headline and philosophy text, Companies (Edit/Remove/Add with photo, about, location, founded, with-Sutra-since, employees, website, highlights), Insights (Edit/Remove/Add: type, title, summary, length, date, link, cover photo).
- Editing insights also works from the public Insights page via a small Edit button when an admin is signed in.

### Public site
- **Home:** staggered headline with hand-drawn underline; hero is a **floating phone mockup** of the investor app (no card border) with orbit rings, travelling dots, floating labels, mouse tilt, count-up number. Feature strip. **Three principles** as frosted-glass cards with a pointer spotlight (port of React Bits SpotlightCard, blue light, yellow edge). **Where we invest:** parallax photo carousel (drag, arrows, progress bar; photos shift on hover, page scroll and horizontal scroll). "Already an investor?" white card. Footer navy.
- **Navbar:** white at the top, turns into a floating glass pill when scrolled. Active link = underline only (no colour or background change); hover shows a faint underline.
- **Single scroll Home:** hero, principles, **Investments** section, **Insights** section, CTA, footer. Navbar links smooth-scroll to the sections (`#/home/investments`, `#/home/insights`), the underline follows the section in view (`spyInit`), anchors keep a 92px offset below the glass navbar, and in-page filters/search/edits keep the scroll position (same-route renders restore `scrollY`).
- **Investments section:** grid of the same photo cards with parallax (the old carousel was removed from Home). Clicking a card opens **company detail page** (banner, about, contribution, highlights, key facts, investor-login box, more investments).
- Company photos: sector-matched free **Unsplash** photos until the admin uploads one (`STOCK`, `stockImg`).
- **Insights section:** magazine layout (featured story, second story, Latest grid with All/Videos/Articles filters, sidebar with search, popular reads, videos, investor box).
- **Video player modal:** fixed 16:9 (max 960px), YouTube/Vimeo embeds (nocookie), no tilt. Opens and closes with a **Mac-style genie**: the video area maps exactly onto the clicked thumbnail, spring easing on open, curved funnel clip, live iframe swapped for a poster before closing, no page jump, nav blur off while open.

### Investor portal
- Investor profile: the portal overview starts with a profile card (photo, status, KYC progress, mobile, email, location) with a View full profile link; `#/portal/profile` (menu: My profile) shows the same four read-only cards as the admin page (shared `profCard`/`profTab`), identity numbers masked with Show numbers. The menu avatar uses the photo. Investors cannot edit their details; they contact Sutra Capitals.
- Overview: Total share worth, Your shares, Average value per share, investment portfolio table (mobile shows Share value and Worth). Notices tab. No profile page. Watermark removed; blur on window blur and idle timeout kept.

## 6. Rules and constraints worth remembering
- Do not scrape sites that block bots (NEPSE, NepseAlpha). Do not handle paid-library licence keys (React Bits Pro, Framer): recreate the effect in plain code instead.
- Keep motion transform/opacity only and respect reduced motion.
- Keep the page free of sideways scroll at 375px (check `document.documentElement.scrollWidth`). Test desktop 1440 and phone 375/390.
- Browser pane tips: after `localStorage` clear or reload the in-memory session is lost (set `session={role:'investor',id,name}` or log in again); preview server may need `preview_start name sutra-proto`.

## 7. Known limits and open ideas
- Prototype only: passwords in plain text in localStorage, photos stored in the browser, demo OTP, forgot-password and remember-me are not real.
- Not verified: real devices, screen readers, contrast tooling, 1920px+ monitors.
- Open ideas: draft/publish for website content and prices; alt-text fields; Import NEPSE prices CSV and a sample Market snapshot card; admin bottom nav on mobile; Share values and Activity tables scrolling sideways on mobile; reorder or "feature this" for insights; replace "Sutra Capitals" text with "Sutra Capital" everywhere (logo already says Sutra Capital; waiting for the user's yes); real backend (NestJS or Django) and a Security and Authentication spec.


## Requirements applied (latest round)
- **Investor OTP:** only a registered, active phone number gets an OTP. An unregistered number shows "Phone number not registered, please contact Sutra Capital." (this replaces the old generic message, so the number list is visible to anyone trying numbers).
- **Sessions:** "Remember this device for 30 days" keeps the investor signed in for 30 days and turns off the 15-minute inactivity logout. Without it, the session ends after 15 minutes with no click, key press, mouse move or touch (`resetIdle`).
- **Companies:** `listed` flag (checkbox in the company form). Listed names show "(Listed in NEPSE)" everywhere. Share values has one list with a Listing dropdown (All companies / Listed in NEPSE / Not listed), next to the sector and movement filters with total shares owned, NAV per share, total value, trend and a time stamp under each list. Listed prices are entered by hand in the prototype; the live NEPSE feed is not connected. Time stamps are in Gregorian dates, not the Nepali calendar.
- **Bulk upload:** columns name, phone, citizenship, NID (optional), PAN (optional), company, shares. Rows are validated; valid rows need the authenticator code to import.
- **Share allocation changes:** any change to an investor's holdings or a bulk import asks for the authenticator code first (demo code 123456). Cancelling changes nothing.
- **Device record:** every log entry stores a device ID (random per browser, not a MAC address: web pages cannot read a MAC address). The Activity log shows it; that page is Super Admin only.
- **KYC:** "Verify KYC" appears once all required details are recorded. Editing an investor clears the verification.
- **Staff:** Super Admin adds staff by name and work email; a temporary password is shown once. Staff and admins sign in with password + authenticator code (demo 123456). SMS OTP is not built.
- **Watermark:** on for the investor portal (name, phone, time).
- **Not built:** NEPSE live prices, Nepali calendar dates, transaction records, a real authenticator app, real MAC addresses.

## Transactions and Sutra allocation
- **Ledger:** `S.tx` holds every record: date, investor, company, type (`buy`, `sell`, `open` = opening balance), shares, price, amount, note, who entered it and the device ID. Holdings (`investor.hold`) are always moved through `addTx` / `syncHold`, so the ledger and holdings never drift. Existing holdings became "Opening balance" records on first load (`S.txV`). Records cannot be edited or deleted; a mistake is fixed with a correcting record.
- **Admin:** Transactions page (search, type filter, 25 per page) and a Transactions tab on each investor. Add transaction: investor and company by name, shares, price, date, note; sells are blocked above the shares held, buys above Sutra's allocation left; the authenticator code (demo 123456) is required. Edit shares, edit investor and bulk upload also write records (price blank, note says why).
- **Investor:** read-only Transactions tab in the portal (own records only).
- **Sutra allocation:** `S.alloc[companyId]` = Sutra's total shares in a company. Share values shows "Total shares owned (Sutra)" with a Change link (cannot go below what investors hold; reason and authenticator code required; logged with the device), "Held by investors", NAV and total value (= allocation x NAV).
- **Not built:** profit/loss, importing past transactions in bulk, transaction CSV export.

## Investor detail page (admin)
Laid out like the LifeRishi user detail reference: breadcrumb (Investors / name), a header card (photo, status and KYC pills, mobile, email, location, registered date, with Edit and Activate/Deactivate on the right), six icon tiles (share worth, shares, companies held, net invested from recorded transactions, transaction count, last sign-in), tabs Overview (default) / Holdings / Transactions / Activity, and a right column with Quick signals (last transaction, last sign-in, KYC status, risk/alerts) and Quick actions (add transaction, edit shares, verify KYC or complete details, sign out all devices). Below 1100px the right column moves under the content; on phones the tiles are two per row. There is no Delete: removing an investor would break the transaction history.

## Investor portal overview
Same look as the admin investor page: the profile card, six icon tiles (share worth, shares, companies held, average value per share, net invested, transactions), the unchanged Investment portfolio table (search and sector filter, 25 per page), and a right column with Quick signals (change since last price update, last transaction, share values updated, KYC status) and read-only Quick links (View transactions, Notices with the unread count, Full profile). Nothing in the portal can change data. Below 1100px the right column goes under the content; on phones the tiles are two per row.

## One OTP component everywhere
Every code field uses the same six boxes (`otpBoxes()`, class `.otpd`): the investor OTP login, the admin and staff authenticator step after the password, and the "Confirm change" pop-up for share changes and bulk imports. Shared behaviour: auto-advance, backspace and arrow keys, paste from anywhere on the page (ignored while the boxes are hidden), one-time-code autofill, auto-submit on the sixth digit, shake and clear on a wrong code (`otpFail()`), focus on the first box when shown.
