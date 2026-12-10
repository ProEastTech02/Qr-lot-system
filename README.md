# QR Lot Management System

**Pro East Tech Electroplating Company**

Cloud lot tracking with QR labels, expiry date monitoring and stock movement history.

| Setting | Value |
|---|---|
| Expected users | 1-5 |
| Login | Individual (each person has their own email + password) |
| Expiry tracking | Yes (dashboard alerts, colour badges, filters) |
| Stack | Next.js 14, Supabase (database + auth), Vercel (hosting), GitHub (code) |

## Features

- **Lots**: lot number, item, category, supplier, received date, expiry date, quantity, unit, location, notes
- **QR label** for every lot, printable from the lot page
- **Scan page**: opens a lot using the phone camera (or type the lot number)
- **Stock in / out / count adjustment** with a full history (time-stamped)
- **Expiry tracking**: Expired and Expiring within 30 days shown on the dashboard and as filters
- **Status**: active, quarantine, consumed, disposed (auto-set to consumed when stock reaches 0)
- Staff-only access: every page requires login, enforced by database Row Level Security

To change the 30-day warning, edit `EXPIRY_WARNING_DAYS` in `lib/config.ts`.

---

## Deployment (about 20 minutes)

### 1. Supabase (database and logins)

1. Go to <https://supabase.com>, create a new project (pick the Singapore region for Malaysia). Save the database password.
2. Open **SQL Editor -> New query**, paste the whole of `supabase/schema.sql`, click **Run**.
3. Open **Project Settings -> API** and copy:
   - **Project URL**
   - **anon public** key
4. Create the staff logins: **Authentication -> Users -> Add user -> Create new user**. Enter each person's email and a password, and tick **Auto Confirm User**. Add 1-5 people.
5. Because accounts are created by you, turn off public sign-ups: **Authentication -> Sign In / Providers** (or Settings) -> disable **Allow new users to sign up**.

### 2. GitHub (code)

```bash
cd qr-lot-system
git init
git add .
git commit -m "Initial commit"
git branch -M main
# create an empty PRIVATE repo on github.com first, then:
git remote add origin https://github.com/YOUR-USER/qr-lot-system.git
git push -u origin main
```

`.env.local` is git-ignored, so no secrets are pushed.

### 3. Vercel (hosting)

1. Go to <https://vercel.com> -> **Add New -> Project** -> import the GitHub repo.
2. Framework is detected as Next.js. Under **Environment Variables** add:
   - `NEXT_PUBLIC_SUPABASE_URL` = your Project URL
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = your anon public key
3. Click **Deploy**. You get a URL like `https://qr-lot-system.vercel.app`.
4. Back in Supabase: **Authentication -> URL Configuration** -> set **Site URL** to your Vercel URL.

### 4. First use

1. Open the Vercel URL and sign in.
2. **+ New lot**, fill it in, save. The QR label appears on the lot page; click **Print label**.
3. On a phone, open the site (HTTPS, so the camera works) -> **Scan**.

> QR codes contain the site address (`https://your-site/lots/<id>`). If you later move to a custom domain, reprint labels or keep the old Vercel domain active. Scanning inside the app also accepts a plain lot number.

## Run locally (optional)

```bash
cp .env.example .env.local   # fill in the two values
npm install
npm run dev                  # http://localhost:3000
```

## Notes

- Records cannot be deleted from the app, by design (traceability). Use the Supabase dashboard Table Editor if a mistake must be removed.
- All signed-in users can see and edit all lots (suitable for a 1-5 person team). Separate admin/operator roles can be added later.
- The Supabase free plan pauses a project after 7 days of no activity; open the dashboard to resume, or upgrade for always-on.
