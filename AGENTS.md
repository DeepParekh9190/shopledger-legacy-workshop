# AGENTS.md

ShopLedger is an internal wholesale and retail POS with inventory, a Khata credit ledger, and GST invoicing.

## Stack

- Node.js, CommonJS, no build step
- Express 4 and body-parser; vanilla HTML, CSS, and JavaScript in `public/`
- `data/db.json` is the app's database
- Tests can use Node's built-in `node:test`; no test files are currently present

## Commands

- `npm start` — run `node server.js` at `http://localhost:3000`
- `node --test` — run Node's built-in test discovery; there are currently no test files
- `npm test` — currently a placeholder script that exits with an error

## Module map

- `server.js` — Express app, static files, API mounts, printable invoice route
- `config.js` — port, shop details, HSN GST slabs, coupons, admin key
- `routes/products.js` — product and coupon endpoints
- `routes/orders.js` — order listing, lookup, placement, and cancellation
- `routes/customers.js` — customer listing and Khata settlements
- `routes/reports.js` — dashboard, GST reconciliation, pricing preview, data export
- `lib/store.js` — reads and writes `data/db.json`; appends audit entries
- `lib/orders.js` — add, get, list, and cancel orders
- `lib/inventory.js` — product lookup, sellable stock, checks, stock changes, summary
- `lib/pricing.js`, `lib/tax.js`, `lib/coupons.js` — order totals, GST rates/splits, coupon handling
- `lib/ledger.js` — Khata balances, order charges/reversals, settlements
- `lib/invoice.js` — invoice figures and printable HTML
- `lib/reports.js` — dashboard summary and GST reconciliation
- `lib/dates.js` — Indian DD/MM/YYYY date helpers
- `public/index.html`, `public/css/style.css`, `public/js/app.js` — four-tab browser UI
- `data/db.json` — products, orders, customers, settlements, audit log, and ID counters

## Rules

- Write characterization tests before changing behaviour.
- Change only the module the ticket is about.
- Tests never touch `data/db.json`.
- Add no dependencies.
