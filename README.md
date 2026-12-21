# Jar of Secrets PK

This is the code for my Jar of Secrets PK store: a storefront with cart and
checkout, plus an admin dashboard for products, orders and settings.

I kept it dependency-free. It runs on Node.js built-in modules only
(`http`, `fs`, `path`, `crypto`, `node:sqlite`), so there is no
`npm install` step. You need Node 22.13 or newer (see `engines` in
`package.json`).

The colours follow the shop logo — blush pink (`#FDF2F3` / `#F4B8C1`) and
gold (`#A8872A` / `#B9975B`) — with a plain sans-serif font stack. No
external fonts or CDN files, so nothing outside the server can block the
page from loading.

## Running it

```bash
node server.js
```

- Store: http://localhost:3000
- Admin: http://localhost:3000/admin

Another port works too: `PORT=8080 node server.js`

## First admin account

There is no default password. On first start the server prints a one-time
setup code in its console (on Render, look in the service Logs). Open
`/admin`, enter that code, and choose a username and password (8+
characters). Once an admin exists, the setup form and code stop working.

After logging in, fill in **Admin → Settings** before taking online-transfer
orders. Bank details, the WhatsApp number/token and the notification email
all live there — none of them are hardcoded in this repo.

If you lose the admin password, `npm run admin:reset` replaces the admin
account and signs everyone out.

## How it is put together

```
server.js          backend: static files, REST API, admin auth, orders, notifications
lib/db.js          SQLite database (data/store.sqlite), schema and migrations
lib/util.js        small shared helpers (ids, file checks, password hashing)
lib/muse-catalog.js  product list used once by a migration; edit products in Admin
public/index.html  storefront page
public/store.js    storefront logic: catalogue, cart, checkout
public/admin.html  admin dashboard page
public/admin.js    admin logic
public/styles.css  theme
docs/API.md        API routes and payloads
scripts/backup.js  database backup (npm run backup)
data/db.json       old seed file, imported once into SQLite if present
uploads/           product files and private payment screenshots
```

A few things worth knowing:

- The cart is kept in `localStorage`, with an in-memory fallback if the
  browser blocks storage.
- Payment screenshots are saved under `uploads/screenshots/`, which is not
  served publicly. An admin fetches one through
  `GET /api/admin/orders/:id/screenshot` with a valid token.
- Product images uploaded in Admin are stored as data URLs, up to 4 per
  product.

## Shop rules

- **Karachi only.** Checkout lists Karachi, Lahore, Islamabad, Rawalpindi,
  Faisalabad, Multan, Peshawar, Quetta, Hyderabad, Sialkot and Other. Any
  city other than Karachi is blocked, in the page and again on the server,
  with: *"Sorry! We currently provide delivery services only within Karachi.
  Delivery to your selected city is not available."*
- **Online Bank Transfer:** the bank details shown at checkout come from
  Admin → Settings. A payment screenshot (JPG/JPEG/PNG/PDF, max 5 MB) is
  required, and the order starts as **Payment Verification Pending** until
  I verify or reject it in Admin. Bank details are only shown to customers
  who pick this payment method.
- **Cash on Delivery:** no bank details, no screenshot.
- Prices are never taken from the browser. The server recomputes totals
  from database prices, checks and reduces stock, and uses an idempotency
  key per checkout so a double click does not create two orders.
- `/api/settings/public` only returns the store name, delivery city and
  fee. WhatsApp tokens and admin data are never sent to the storefront.

## Settings

Everything below is set in **Admin → Settings**:

| Setting | Used for |
|---|---|
| Bank Name / Account Title / Account Number / IBAN / Payment Instructions | Shown to customers who choose Online Bank Transfer |
| Admin WhatsApp Number | Where order notifications go (with country code, e.g. `92300xxxxxxx`) |
| WhatsApp Phone Number ID + API Token | Meta WhatsApp Cloud API credentials |
| Gmail / Notification Email | Address order-notification emails are prepared for |
| Delivery Fee | Added to every order total |

### WhatsApp notifications

This uses the official Meta WhatsApp Business Cloud API:

1. On https://developers.facebook.com create an app and add the
   **WhatsApp** product.
2. In *WhatsApp → API Setup*, note the **Phone Number ID** and generate an
   access token (a permanent System User token for production).
3. Paste the Phone Number ID, token and admin WhatsApp number into
   Admin → Settings.
4. Each new order then sends the order details to that WhatsApp number. If
   the API is not set up or a send fails, the order still saves and the full
   message is kept in **Admin → Notifications**.

### Email notifications

Every order also writes a complete email entry into
**Admin → Notifications**, separately from WhatsApp, so the order is always
readable there even if sending fails.

Real SMTP sending is not built in — Node's built-ins have no SMTP client,
and I did not want to add a dependency for it. To send for real, either add
`nodemailer` with a Gmail App Password, or POST the logged email body to a
service like Resend or SendGrid from `notifyOrder()` in `server.js`.

## Products

The seed data has a few sample products. Upload real photos in
**Admin → Products** (up to 4 per product) and they replace the placeholder
artwork on the cards and detail pages.

## Hosting

`HOSTING-GUIDE.md` walks through deploying on Render in simple words, and
`render.yaml` is already in the repo.

Two things to keep in mind on free/ephemeral hosting: the service sleeps
when idle, and without a persistent disk the database and uploads can reset
on restart or redeploy. For a real shop, use a plan with a disk (or a VPS)
and back up regularly — `npm run backup` copies the database, and
`uploads/screenshots/` holds the payment screenshots.

Use HTTPS in production so admin logins and screenshots travel encrypted.

## Security notes

- Admin passwords are hashed with `crypto.scrypt` and a per-user salt.
- `/api/admin/*` endpoints (except setup/login/status) need a server-side
  session token (`Authorization: Bearer …`).
- Screenshots are checked by type and size, kept outside the public
  folder, and only served to a logged-in admin.
- Customer input, Karachi-only delivery, stock and totals are all checked
  on the server, not just in the browser.
