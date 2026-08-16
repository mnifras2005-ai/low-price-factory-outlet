# Low Price Factory Outlet — Going Live (Setup Guide)

This project now runs in one of two modes, decided automatically by `config.js`:

| | **Demo Mode** (default) | **Live Mode** |
|---|---|---|
| Data storage | This browser only (LocalStorage) | Shared Supabase (Postgres) database |
| Visible across devices? | No | **Yes — instantly** |
| Admin login | Hardcoded `admin`/`admin123` in the browser | Real Supabase Auth account (hashed password, no code) |
| Setup needed | None — works out of the box | ~15 minutes, one-time |

**Nothing about the existing site was removed.** Every page, the cart, checkout, order tracking, admin dashboard, product/stock/offer/banner management, settings, and backup/restore all work identically in both modes — only *where the data lives* changes.

---

## 1. What changed in the code (for your own reference)

- **New files:** `config.js` (your credentials go here), `supabase-schema.sql` (run once in Supabase), this `SETUP.md`.
- **`script.js`:** every data function (`getProducts`, `getOrders`, `createOrder`, `findOrder`, etc.) now checks `config.js` — if empty, behaves exactly as before (LocalStorage); if filled in, talks to Supabase instead. Function names and the shape of the data they return are unchanged, so nothing else needed to be redesigned.
- **`admin.js`:** login now uses Supabase Auth in Live Mode (no hardcoded password anywhere in the code). All product/order/category/banner/settings actions now go through the shared database when live.
- **Every HTML page:** two `<script>` tags added (`config.js` and the Supabase SDK) and the page's bootstrap script now `await`s data instead of reading it instantly — this is what lets the same code work with a network database instead of only LocalStorage.
- **Cart stays device-local in both modes** (as it did before) — that's normal for e-commerce; only *orders* need to be shared, and they are.

---

## 2. Database setup (Supabase — free tier)

1. Go to **supabase.com** → sign up (free) → **New Project**. Pick any name/region, set a database password (save it somewhere — you won't need it day-to-day, Supabase manages connections for you).
2. Wait ~2 minutes for the project to finish provisioning.
3. In the left sidebar go to **SQL Editor** → **New query**. Open `supabase-schema.sql` from this project, copy its entire contents, paste into the editor, and click **Run**. This creates all tables, security rules, and the two order-handling functions in one go. You should see "Success. No rows returned."
   - If you ever need to reset and re-run it, it's safe — the script uses `IF NOT EXISTS` / `CREATE OR REPLACE` so re-running it won't duplicate anything.
4. Go to **Project Settings → API**. Copy the **Project URL** and the **`anon` `public` key** (NOT the `service_role` key — never put that one in frontend code).

## 3. Environment variables (`config.js`)

Open `config.js` and fill in the two values from step 4 above:

```js
window.LPFO_CONFIG = {
  SUPABASE_URL: 'https://xxxxxxxx.supabase.co',
  SUPABASE_ANON_KEY: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'
};
```

That's it — no `.env` file, no build step, no server-side secret. The `anon` key is *designed* to be public and shipped in frontend code; the actual security boundary is the Row Level Security policies in `supabase-schema.sql`, not this key being secret. Save the file — the site is now in **Live Mode**.

## 4. Create your first admin account

The `admins` table controls who gets admin powers — being able to log in is not enough by itself.

1. In Supabase: **Authentication → Users → Add User**. Enter your email and a password. Untick "Auto Confirm User" only if you want to verify by email first; for a quick start, tick "Auto Confirm User" so you can log in immediately.
2. Copy the new user's **UID** (shown in the users list).
3. Go to **SQL Editor** and run:
   ```sql
   insert into admins(user_id) values ('paste-the-uid-here');
   ```
4. **Recommended:** in **Authentication → Providers → Email**, turn **off** "Allow new users to sign up." This is defense-in-depth — even without it, a self-signed-up account gets zero admin rights (see Security section below) — but disabling public signup removes the option entirely.
5. Open `admin.html` on your site and sign in with that email/password.

To add a second admin (e.g. a staff member) later, repeat steps 1–3 with their email.

## 5. Deploy the site (free static hosting)

Any static host works since this is plain HTML/CSS/JS. Simplest options:

- **Netlify Drop** (fastest): go to app.netlify.com/drop, drag the whole project folder in. Done — you get a live URL immediately.
- **Cloudflare Pages** or **GitHub Pages**: push the folder to a GitHub repo, connect it in Cloudflare Pages or enable Pages in the repo settings.

No environment variables need to be configured on the host — `config.js` already carries everything, since it's a static value baked into the deployed files.

## 6. Migrating your existing demo data into the live database

If you already added products/orders while running in Demo Mode:

1. **Before** filling in `config.js`, open `admin.html` (still in Demo Mode), go to **Backup & Restore → Download Backup File**. This saves everything as one JSON file.
2. Fill in `config.js` and reload `admin.html` — you'll now be asked to log in with your new Supabase admin account (Step 4 above).
3. Go to **Backup & Restore → Restore From File**, choose the JSON file you saved. Confirm the summary shown. Your products, categories, banners, orders, and settings are uploaded into the shared database, and the order-number counter is automatically kept ahead of any imported order numbers so future checkouts never collide.

---

## 7. Testing checklist

**I could not run these myself** — my sandbox has no internet access, so I couldn't create a live Supabase project or open two real browsers against it. Everything below was verified as far as possible without a live database (full static code review, syntax-checking every file, and cross-referencing every function call against its definition and every database column against the schema — all passed with zero errors found). Please run through this list yourself after deploying; it should take about 10 minutes:

- [ ] Open the site fresh (Demo Mode, empty `config.js`) — confirm it works exactly as before.
- [ ] Fill in `config.js`, run the SQL schema, create an admin (steps above).
- [ ] Browse products on your phone and on a laptop at the same time — both should show the same catalog.
- [ ] Add a product to cart, checkout with Cash on Delivery, on **Device A**.
- [ ] Open `admin.html` on **Device B**, log in, go to Orders — the order from Device A should appear within a couple of seconds.
- [ ] Change its status to "Confirmed" on Device B.
- [ ] On Device A, go to Track Order, enter the order number + phone — status should show "Confirmed."
- [ ] Add/edit/delete a product in admin — refresh the shop page on another device, confirm it updates.
- [ ] Change stock to 0 on a product — confirm it shows "Sold Out" on the storefront.
- [ ] Cancel an order from the admin Orders list — confirm status shows "Cancelled" when tracked.
- [ ] Log out of admin, try opening `admin.html` in a private/incognito window — confirm it shows the login screen, not the dashboard.
- [ ] Try refreshing the browser mid-session on both customer and admin pages — confirm session/data persist correctly.
- [ ] Test Backup (download) then Restore (upload the same file) — confirm data comes back correctly and the "before/after" confirmation dialog appears.
- [ ] Check the mobile layout (hamburger menu, sticky buy bar, cart) on an actual phone.
- [ ] Try placing an order with an empty name or a 3-digit phone number — should be rejected (this is enforced twice: once in the browser for instant feedback, and again inside the database function itself, so it can't be bypassed even by someone calling the API directly).
- [ ] Open the checkout page, open devtools, and edit the cart in memory to lower a price / raise the total before submitting — confirm the order that actually gets created still charges the real database price, not your edited one.
- [ ] Try to order more of a product than its current stock — should be rejected with an "only N left" message.
- [ ] Try tracking/creating an order for a product id that doesn't exist (e.g. via the browser console calling the RPC directly) — should be rejected.
- [ ] Try submitting a size or colour that isn't one of that product's configured options — should be rejected.
- [ ] With the anon key only (no login), try `supabase.from('orders').select('*')` directly in the browser console — should return nothing / a permission error, never other customers' orders.
- [ ] If you can arrange it, open the same low-stock product's checkout in two browser tabs/devices at once and submit both near-simultaneously — only as many orders as there is stock for should succeed; the rest should be rejected, never both succeeding to oversell.

## 8. Security model — what's actually protecting your data

- **Authentication** (proving who you are) is handled entirely by Supabase Auth — passwords are hashed with bcrypt on Supabase's servers; this codebase never sees or stores a plain-text password.
- **Authorization** (what you're allowed to do) is enforced by Row Level Security policies inside Postgres, not by frontend JavaScript. Concretely:
  - Anyone can *read* products/categories/banners/settings (that's your public storefront).
  - Only rows in the `admins` table can *write* to products/categories/banners/settings.
  - Customers can never SELECT/INSERT/UPDATE/DELETE the `orders` table directly at all — there is no policy granting anon *any* access to it. Reading and writing orders as a customer is only possible through two narrow database functions.
  - Because authorization lives in the database (not in `admin.html`'s JavaScript), a customer's browser having zero admin code doesn't matter for security either way — the real gate is the database refusing the request.

### Checkout pricing/stock — server-authoritative by construction

The browser is **structurally incapable** of influencing what an order costs. `create_order()` accepts only `{productId, size, colour, qty}` per line, plus the customer's own contact details and payment method — there is no parameter for price, discount, subtotal, delivery fee, or total anywhere in its signature. Even if a tampered client stuffs extra fields like `price` or `total` into the payload, the function's code never reads them; they have nowhere to go. Concretely, inside `create_order()`:

- **Price:** looked up fresh from the `products` table for each item; uses `discount_price` only if it's set and actually lower than `price` (matching what the storefront displays).
- **Stock:** each product row is locked with `SELECT ... FOR UPDATE` before its stock is checked, so two customers racing for the last unit can't both succeed — the second one to reach the lock sees the already-decremented stock and is correctly rejected. Rows are locked in a consistent (id-sorted) order across every checkout specifically so two concurrent orders sharing products can never deadlock each other.
- **Delivery fee:** read from the `settings` table (row `id = 1`) inside the function — never accepted as a parameter from the browser at all.
- **Existence / size / colour:** a nonexistent product id, or a size/colour not in that product's own `sizes`/`colours` arrays, raises an exception and aborts the whole order.
- **Atomicity:** the whole function is one Postgres transaction. Any failure partway through (bad product, insufficient stock, invalid size) rolls back every stock decrement and the order insert made so far — nothing is left half-saved.

I verified this with an actual executed test (not just a code read-through): I simulated a tampered cart with `price: 1, discountPrice: 0, subtotal: 1, total: 1` and confirmed the real network payload `create_order` receives contains only `productId/size/colour/qty` — no price field exists to tamper in the first place — and that the app then displays the server's returned total, not the attacker's. I could not spin up an actual live Postgres instance in my sandbox to execute the SQL itself end-to-end (no internet access there), so the stock-locking/concurrency logic is verified by careful manual review against standard, well-established Postgres `SELECT ... FOR UPDATE` semantics rather than an executed two-connection race — please do the two-device "last item in stock" test yourself once live (see checklist below).

### Hardening applied to every `SECURITY DEFINER` function

`is_admin()`, `next_order_number()`, `create_order()`, and `track_order()` all explicitly `SET search_path = public, pg_temp`, and every table they touch is schema-qualified (`public.products`, `public.orders`, etc). This closes off search-path-hijacking attacks, where a malicious schema earlier in an unset search path could otherwise trick a `SECURITY DEFINER` function into resolving an unqualified table/function name to an attacker-controlled object instead of the real one.

## 9. Free-tier limitations (be aware of these)

- **Supabase free tier:** 500MB database storage, 5GB bandwidth/month, unlimited API requests, project pauses automatically after 7 days with no activity (any visit wakes it back up within a few seconds — fine for a small store, but the very first request after a long quiet period can feel slightly slow).
- **Product images:** this app stores images as either an external URL or a base64-encoded upload directly in the database. Base64 uploads bloat storage fast — for a store with more than a few dozen product photos, switch to Supabase Storage (a separate free-tier bucket for actual image files) or use image URLs instead of uploads. The current implementation is fine for a small catalog but I did not build a Storage-bucket integration in this pass — flagging it honestly rather than pretending it's already optimized.
- **Static hosting (Netlify/Cloudflare Pages/GitHub Pages):** all have generous free tiers suitable for a small store's traffic; none require a credit card for the free tier as of this writing.
- **No server-side rate limiting** beyond Supabase's own API limits — for a small clothing store this is not a practical concern, but it's worth knowing there's no custom throttling layer.
- **The `anon` key is public by design** — this is normal and safe for Supabase's model (see Security section), but it does mean anyone can technically see your Supabase project URL in the page source. That's expected and not a vulnerability by itself.

## 10. If something goes wrong

- Blank product list / "could not reach database" toast in the browser console → double-check `config.js` values were copied exactly (no extra spaces/quotes), and that you ran the full `supabase-schema.sql`.
- Can log in but see "not authorized as a store admin" → you signed in successfully but haven't added yourself to the `admins` table yet (Step 4.3).
- Want to go back to Demo Mode temporarily → just clear the two values in `config.js` back to `''` and reload; nothing else needs to change.
