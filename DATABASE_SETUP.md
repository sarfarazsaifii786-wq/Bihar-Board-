# DATABASE & PAYMENT SETUP GUIDE (Mobile Friendly — 3 Minutes)

This website uses **Netlify Functions** (`netlify/functions/`) so that:
- Payment submissions, UTR duplicate checks, and admin approvals are **NEVER** stored only in `localStorage`.
- Coupon codes (including your private coupon) are **NEVER** hardcoded in frontend JavaScript.
- Exam questions, answers, and grading stay **server-side** (`netlify/functions/_data/questions.json`).

---

## Step 1: Set Up a Free Persistent Database (Choose ONE)

### Option A — Upstash Redis (Recommended, Free Tier, Easiest on Mobile)
1. Go to [https://console.upstash.com/](https://console.upstash.com/) and sign in.
2. Click **Create Database** → choose any nearby region (e.g. `ap-south-1` Mumbai).
3. Copy **UPSTASH_REDIS_REST_URL** and **UPSTASH_REDIS_REST_TOKEN**.

### Option B — JSONBin.io v3 (Alternative Free Tier)
1. Go to [https://jsonbin.io/](https://jsonbin.io/) and create a free account.
2. Create an empty bin with content `{}` and copy the **Bin ID**.
3. Go to API Keys and copy your **Master Key**.

---

## Step 2: Add Environment Variables in Netlify

Go to **Netlify Dashboard → Your Site → Site configuration → Environment variables** and add:

| Variable | Value |
|---|---|
| `ADMIN_USERNAME` | `admin` (or your chosen username) |
| `ADMIN_PASSWORD` | Strong private password (NEVER share or put in frontend!) |
| `SESSION_SECRET` | Any random 32–64 character secret string |
| `PRIVATE_COUPON_SEEDS` | Example: `CASHFREE20:all:100:2027-12-31` *(format: `CODE:program:maxUses:YYYY-MM-DD`)* |
| `UPSTASH_REDIS_REST_URL` | From Step 1 (Option A) |
| `UPSTASH_REDIS_REST_TOKEN` | From Step 1 (Option A) |

> **Program values for coupons**: `all`, `basic_champions` (₹9), or `premium_champions` (₹19).  
> You can also create, edit, disable, or delete coupons anytime inside **`/challenge-admin`**.

---

## Step 3: Upload Your PhonePe QR Code Image

1. Name your actual PhonePe QR screenshot **`phonepe-qr.png`**.
2. Place it at:
   ```
   /public/images/phonepe-qr.png
   ```
3. Redeploy on Netlify. The payment page automatically displays it — **zero code changes required!**
   *(If `phonepe-qr.png` is missing, the website displays a clear placeholder instead of a fake QR code.)*

---

## Step 4: Admin Workflow

1. Open `https://your-site.netlify.app/challenge-admin`
2. Log in with your `ADMIN_USERNAME` and `ADMIN_PASSWORD`.
3. Under **Payments**, inspect each student's UTR & PhonePe screenshot, then click **Approve** or **Reject**.
4. Once approved, the student clicks **Check Status** on `/entry` using their `PAY_...` ID to launch their verified exam immediately!
5. Under **Coupons**, create/edit/delete coupon codes with expiry dates & usage limits.
6. Under **Students & Scores**, view scores, separate leaderboards, and export CSV records.
