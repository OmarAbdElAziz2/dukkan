# Dukkan

A console for a WooCommerce store that runs entirely in the browser, plus a small WordPress plugin that gives it a way in.

Your store is the master copy. Dukkan reads it, writes to it, and keeps a copy of what it read in your own browser so the screens open instantly. There is no Dukkan server anywhere: nothing is relayed, stored or counted on our side.

---

## What is in this folder

```
app/                 the console (React + TypeScript + Vite). Builds to one static index.html
plugin/dukkan-store-bridge.zip   the WordPress plugin, ready to upload in wp-admin
plugin/dukkan-store-bridge/      the same plugin as source
store-setup/         a script that builds a complete WooCommerce store on your machine, with demo data
screenshots/         the screens from the verification run, next to the store's own admin
TESTED.md            what was tested against a real store, how, and what was not
```

---

## Requirements

**For the console:** Node 18 or newer to build it. The built app is a single HTML file and needs nothing else, on any static host or a local server.

**For the test store:** PHP 8.0 or newer on the command line, with these extensions:

`pdo_sqlite`, `sqlite3`, `gd`, `mbstring`, `curl`, `zip`, `json`, `openssl`, `dom`, `xml`, `fileinfo`, `exif`

plus `curl` and `unzip`. No MySQL and no Apache: WordPress runs on the official SQLite drop-in and on PHP's own built-in web server. Check your PHP with `php -m`. The verification run used PHP 8.3.32.

**On a real store:** WordPress 6.4 or newer and WooCommerce 7.0 or newer (verified on WordPress 7.2 and WooCommerce 11.4.1).

---

## 1. Build the console

```bash
cd app
npm install
npm run build      # writes dist/index.html, one self-contained file
npm run preview    # serves it on http://127.0.0.1:4173
```

`npm run preview` is the right way to open it while you set things up. Opening `dist/index.html` straight from disk will not connect: a `file://` page has no address a store can allow.

To put it online, upload `dist/index.html` to any static host. Whatever address it ends up on is the address you allow in the plugin in step 3.

---

## 2. Build a test store (optional, but this is how it was verified)

```bash
cd store-setup
./setup-store.sh
```

The script downloads WordPress, the SQLite drop-in, WP-CLI and WooCommerce into `store-setup/store/`, installs them, seeds 24 products, 6 customers and 46 orders across every status, installs the Dukkan plugin, allows the app's local address, and prints a connection token. It is safe to run again: it skips anything that already exists.

You get:

```
Shop     http://127.0.0.1:8123
Admin    http://127.0.0.1:8123/wp-admin     (admin / admin123)
Bridge   http://127.0.0.1:8123/wp-json/dukkan/v1/ping
Token    printed at the end, also saved in store-setup/store/token.txt
```

Stop the store with `./setup-store.sh stop`.

---

## 3. Install the plugin on the store

On a real store, and also on the test store if you are not using the script:

1. In WordPress: **Plugins → Add New → Upload Plugin**, choose `plugin/dukkan-store-bridge.zip`, **Install Now**, **Activate**.
2. Open the new **Dukkan** menu in the admin sidebar.
3. Under **Which address may connect**, paste the address the console shows you on its connect screen. That is the scheme and host only, for example `https://app.example.com`. Save.
4. Under **Create a connection**, give it a label ("Omar's laptop"), tick **Allow changes** if the app should edit products and orders, and create it.
5. Copy the token. It is shown once and cannot be shown again. Paste it into the console with the store's address.

Revoke a connection at any time in the same screen; the device using it is cut off on its next request. Deleting the plugin removes the tokens and the allowed addresses with it.

---

## 4. What the console does

**Products.** Search, filter by status and stock, edit price and stock inline by clicking the number, open a product to change its name, prices, stock and status, upload an image into the store's media library, or select several and change them together with a confirmation list first.

**New and import.** Add one product, or drop a `.xlsx` or `.csv`. You match the columns, the app checks every row, and then shows exactly what it will create and what it will update, with the reason on any row it will not touch. Nothing is written until you press the write button. Progress and a per-row result follow, and an unfinished import survives a reload.

**Orders.** Filter by status, search by order number, customer email or name, open an order to see its items and address, and change its status. Each order has a WhatsApp button that opens `wa.me` with a message ready for that customer's number. WhatsApp opens on your device and you press send; Dukkan never sends a message.

**Stock.** What is out and what is running low, on one screen, from WooCommerce's own product lookup table. Type a new quantity and save it straight to the store.

**Reports.** Revenue, orders, average order value, refunds and best sellers over any date range, with revenue by day. Counted by the plugin from your own orders when you press Run. If a range holds more orders than can be read reliably, the screen says so and shows no number rather than an estimate.

**Everything is kept on your device.** Products and orders live in the browser's IndexedDB. The sync pill in the corner says when the copy was last read, and Settings can export it as JSON or clear it. When the store cannot be reached, the screen says so plainly and marks whatever it is showing as an older copy.

---

## 5. How the connection works, and why it needs a plugin

A page on one site cannot write to a WooCommerce store on another site. The browser blocks the request before it leaves the page unless the store answers the preflight with the right permission lines, and WooCommerce only accepts its own API keys over HTTPS from a server-side client.

The plugin is the piece that runs on the store instead. It:

- issues a token you can revoke, one per device, instead of putting your WooCommerce key in a browser;
- allows the browser permission lines for the app's address only, and for no other route on the site;
- answers a small JSON surface: products, media uploads, orders, stock and reports.

It stores two things: the token records, and the list of addresses you allowed. It has no analytics, no cron jobs, no database tables, no phoning home. `uninstall.php` removes everything it saved.

---

## 6. What it does not do

- No refunds, no payment capture, no shipping labels. Change status; the rest stays in wp-admin.
- No customer editing, no coupons, no variations editing. Variable products are listed, and their parent price and stock can be changed.
- No WhatsApp API messaging. Click-to-chat only, because receiving replies needs a public server.
- No multi-user accounts and no shared state between devices. Two devices are two independent copies with two tokens.
- No Arabic interface yet. The layout uses logical CSS properties so right-to-left is a translation job, not a rebuild.
- No image import inside the spreadsheet flow. Images are uploaded per product.

---

## 7. Troubleshooting

**"This browser could not reach the store."** Either the address is wrong, the store is offline, the plugin is not active, or the app's address is not in the plugin's allowed list. The plugin's settings screen has a self-test button that tells you which: if the self-test works in wp-admin but the app still fails, it is the allowed-address line.

**"The store rejected this connection token."** The token was revoked, or it belongs to another store. Create a new connection in the plugin.

**"The store answered with something that is not JSON."** Usually a login page or a firewall in front of the REST API, not the plugin. Check that `/wp-json/dukkan/v1/ping` returns JSON in a browser on the store itself.

**The host blocks the REST API.** Some security plugins turn it off. The plugin asks WordPress to let its own namespace through, which covers most cases. If the host blocks `/wp-json/` above WordPress, in the web server or a firewall, nothing inside WordPress can help.

---

## 8. A correction worth knowing

An earlier feasibility study for this product claimed that WordPress never sends `Access-Control-Allow-Headers`, so a browser can never call `/wp-json/wc/v3/` with an `Authorization` header or POST to it. That is not true on current WordPress: core sends that header with `Authorization` and `Content-Type` allowed, and lists POST, PUT, PATCH and DELETE in `Access-Control-Allow-Methods` (`wp-includes/rest-api/class-wp-rest-server.php`). What actually stops a key-only browser app is that WooCommerce performs key authentication only over HTTPS (`wp-content/plugins/woocommerce/includes/class-wc-rest-authentication.php`).

The plugin is still the right design, for better reasons: the media library and server-side counting that API keys cannot reach, a scoped revocable token per device instead of the store's read/write key sitting in a browser profile, and an origin allowlist that narrows what core leaves wide open (core echoes any origin back). See TESTED.md for how this was checked.
