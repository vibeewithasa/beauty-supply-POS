# Real status, known risks and distribution requirements

The implementation status below is based on the source code and documented automated suites (see `docs/TESTING.md`). The root `README.md` now gives a concise overview of implemented capabilities and remaining hardware-validation work; **this document is the detailed feature and risk inventory**.

Documentation-only corrections do not rerun the test suites. For a new release, perform the checks listed in `docs/TESTING.md` and the laptop-specific manual checks in `docs/DEMO_CHECKLIST.md` before claiming hardware or installation readiness.

## What works (covered by tests that drive the real window and PostgreSQL)

| Area | State |
|---|---|
| Login by PIN, roles (admin/vendor), sessions owned by the Electron main process, revocation | implemented and tested |
| PIN attempt limiter (Sprint 06): ONE installation-wide counter for login AND administrator authorization; a success gives no attempts back (signing in between guesses recovers nothing); serialized (parallel bursts cannot beat it); shared by every window; persisted so a restart does not reset it; sanitized on load; every lock ends by itself (30 s, doubling up to 15 min; failures forgotten after 15 quiet minutes) | implemented and tested (`test:loginsec`, `test:hardening`, `test:refundauth`, unit). Wrong/unknown/inactive/malformed PINs are indistinguishable |
| PostgreSQL credentials (Sprint 06): the password in `config.json` is encrypted with Windows (safeStorage/DPAPI, bound to the Windows user); legacy plain-text files are upgraded in place; no plain-text fallback; first-run setup window (connection test, PostgreSQL version, role privileges, schema version, first administrator, `--reconfigure`), never migrates | implemented and tested with the real DPAPI (`test:setup`, packaged PK-08/PK-15, unit) |
| Backups with a second operator-chosen location (external drive / LAN folder): SHA-256 verified, never overwritten, nothing deleted there, URLs and cloud-synchronized folders refused, dated log, exit code 3 when unavailable, recovery from the copy | implemented and tested (`test:ops` OPS-10..13, pilot) |
| Migration of a COPY of the owner's real data (9 sales, 3 sessions) with 0007-0009 and the packaged app on it | validated (`test:legacy`); `beauty_pos` itself NOT updated (owner's decision) |
| A complete store day on a new database (setup, products, stock, register, cash/card sales, reprint, refunds with PIN, reports, reconciliation, close, restart, backup, restore, compare) and the visual review of the screens at 1024x768 | implemented and tested (`test:pilot`, 25 steps) |
| Sales (cash / card) priced and totalled in the main process, stock-safe under concurrency | implemented and tested. Checkout is **idempotent** (`operationId`), guarded against double submit, and every line stores the product name/SKU as sold |
| Sales history (`/history`): folio/date/method search, server-side pagination, persisted detail with returns, receipt preview and reprint (a vendor sees only their own sales) | implemented and tested |
| Receipts: Estética Leal commercial (non-fiscal) ticket, 80 mm / 58 mm, preview, print and reprint from the main process; commercial settings screen (`/settings`, admin) | implemented and tested without a physical printer (print output checked as a PDF of the real print document) |
| Cash register history (`/cash/history`, from Caja): sessions with filters, closing summary (cash vs card sales apart, manual income/withdrawals, expected, counted, signed difference, related returns), CSV and printable 80/58 mm | implemented and tested (`test:cash`). A vendor sees the open session and the ones they opened/closed |
| Cash register: one shared register, open/close, income/withdrawal without overdraft, status coherent | implemented and tested |
| Catalog admin: create/update product, inventory movements (signed deltas), audited price changes, logical delete | implemented and tested, with screens: **Productos** (`/inventory`: list/search, create with initial price+stock, edit, price change with history, logical delete) and **Recepción** (`/receive`: IN/OUT/ADJUST with reason and history) |
| Returns and refunds (Sprint 05, `docs/REFUNDS.md`): validated against the sale, no over-return, restock; the refund is paid in **cash from the register** or on the **card terminal** with an **administrator PIN** (checked in main, operator's session untouched), explicit confirmation that the money was handed back, atomically with the return; old pending returns can be paid the same way; legacy returns stay legacy | implemented and tested (`test:refunds`, `test:refundauth`, `test:refundui`, unit, migration 0009). Screen `/returns`: **PENDIENTE / PAGADO EN EFECTIVO / PAGADO POR TARJETA / LEGACY**, "Registrar pago pendiente", printable voucher |
| Users: create/update/deactivate, unique PIN, last-admin protection | implemented and tested (existing users page) |
| Dashboard: sales, cash, refunds owed vs paid in cash vs paid by card (by payment date) | implemented and tested |
| Reports (`/reports`, admin): gross sales, by payment method, top products, returns by refund status, local CSV export; dates validated in main (max 366 days). No profit/cost/tax figures (not recorded) | implemented and tested |
| Physical thermal printer, barcode reader, and touch-screen validation | **not yet verified on actual store hardware**. Print-to-PDF, keyboard-wedge and simulated touch tests are not substitutes for device testing. |
| CFDI / fiscal invoicing | **not implemented**; commercial receipts and vouchers are non-fiscal. |
| Backup destinations | An operator-selected **verified second copy on USB or a LAN folder** is implemented for the **external PostgreSQL / source-based** workflow (`test:ops`); this is **not an automatic cloud/off-site backup service**, and the **self-contained managed instance** still requires operator-initiated Maintenance backups and independent copy verification. |
| Packaged Windows app (unpacked build, `npm run package:dir`) | works: window, login, every module, sale/cash/return/report, close and reopen, protected configuration, setup window, verified by `npm run test:packaged` (see `docs/PACKAGING.md`). **The NSIS installer was generated (unsigned) and its payload compared, but NOT installed/uninstalled (no disposable Windows environment); auto-update disabled** |

## Contracts worth knowing

- `users:delete` is a **logical deactivation** (history is never orphaned); `users:getAll` lists active users only.
- `products:update` can no longer change `stock` or `price`: use `inventory:addMovement` / `priceChanges:create`.
- `inventory:addMovement`: `amount` is the signed stock delta (IN > 0, OUT < 0, ADJUST signed); `DELETE` is reserved.
- `returns:create`: amounts come from the sale; a client `unitPrice`/`productId` is only a claim. The refund
  starts as `pending`; **it does not touch the register and does not mark anything as paid**. Paying is a separate, authorized operation:
  `returns:createWithRefund` (new return + payment) and `returns:settleRefund` (pending return), both with an administrator PIN, an explicit
  "money handed back" confirmation and an `operationId` (idempotent). Deleted products are not restocked (no recovery policy).
- Migration 0009 is additive: `refund_settlements` (one row per paid return; cash links its register movement, card never touches cash). It
  starts empty and marks nothing as paid. Cash summaries exclude refund movements from "manual withdrawals".
- Read channels added for the screens: `products:listAdmin` (admin, includes inactive/deleted), `returns:getSaleForReturn`
  (authenticated, informational: `returns:create` re-validates under locks), `reports:getSummary` (admin).
- `sales:list` / `sales:getDetail` / `receipts:preview` / `receipts:print` are authenticated, but an administrator sees every sale and a
  vendor only their own (a sale they may not see is reported as "not found"). `settings:*` and `receipts:listPrinters` are admin-only.
  The renderer sends only a sale id to the receipt channels: the document is built in main from PostgreSQL.
- Printing writes nothing to the database. Print automation (`POS_PRINT_MODE_FILE`) and `POS_DEV_PORT` exist only in
  unpackaged builds.
- Migration 0008 is additive: `cash_movements.sale_id` (NULL for manual movements), filled for old rows only when the sale exists, is in the same register and the amount matches its payment method. Cash summaries use it instead of the movement text.
- Migration 0007 is additive: `sales.operation_id`, `sale_items.product_name/product_sku` (NULL on old sales, never back-filled),
  `business_settings` (one row, name "Estética Leal", everything else empty).
- Unexpected errors reach the UI only as `[ERROR_INTERNO]`; details go to the main-process log, redacted.

## Decisions still pending (product)

- **Who may initiate and inspect returns across sellers:** `returns:getAll`, `returns:getSaleForReturn` and `returns:create` remain accessible to any signed-in user; an administrator PIN is required to **pay** a refund. The newer `sales:list`, `sales:getDetail`, `receipts:preview` and `receipts:print` channels **do restrict vendors to their own sales** (see Contracts above). Do not describe all `sales:*` or `returns:*` channels as universally accessible. The owner must decide whether the remaining cross-seller return access is appropriate.
- (decided in Sprint 05) How a pending refund is settled: cash from the register or card terminal, approved with an administrator PIN. Still open: how to
  resolve `legacy_unspecified` returns (the POS refuses to pay them: it cannot know whether they were already paid).
- Whether each user has their own register (today one shared register).
- Taxes and discounts (deliberately absent).
- Policy for returns of deleted products.

## Known risks (not fixed)

- **PIN security (improved, still a risk):** new and changed PINs have 6 to 8 digits and are stored as **salted scrypt**
  (`scrypt$N$r$p$salt$key`, N=2^14, r=8, p=1, 16-byte random salt per user, constant-time comparison;
  `src/backend/pin-hash.ts`). Existing accounts keep their **4-digit unsalted SHA-256** hash until their first
  successful login, which upgrades it in place (compare-and-swap, never blocks the login). Until each legacy user has
  logged in once, their PIN is still SHA-256 in the database. A 6-8 digit PIN is still a small space: an attacker who
  can read the database can brute-force it offline (scrypt only makes that slower), so the global login limiter and
  protecting the database/host matter more than the hash. Login verifies against every active user (the PIN is the
  only identifier), so its cost grows with the number of users. Logical PIN uniqueness (also for inactive users) is
  enforced by the application under an advisory lock: salted hashes make the unique index on `pin_hash` useless for
  that purpose (it remains as a harmless guard for legacy hashes). *Next steps:* longer passphrases or a username +
  PIN login, force a PIN change for legacy accounts, raise the scrypt cost if the user count stays small.
- **First administrator:** `npm run seed:admin` has no default PIN: type it twice in a terminal (not echoed) or set
  `ADMIN_PIN` for that single command; it is never printed or logged.
- **Packaged build:** fixed (`base: "./"`, `HashRouter`, CSP in the built `index.html`, shell hardening). The CSP is only
  exercised by the packaged tests (the dev server has none).
- **Database configuration in the package:** the self-contained installer architecture introduced in **0.8.0**, refined in **0.8.1**, and retained in **0.8.2** **bundles PostgreSQL executables**, but **does not bundle credentials, live databases or an operator's `DATABASE_URL`**. A fresh self-contained installation provisions its own instance on first run; external-PostgreSQL deployments instead resolve `DATABASE_URL` from the environment or a protected `config.json` in the user-data folder (loopback hosts only unless `POS_ALLOW_REMOTE_DB=1`). The externally configured password is encrypted with Windows (DPAPI), not packaged in the exe. Encryption of that stored secret does **not** replace a low-privilege PostgreSQL role, and processes running as the same Windows user can still use the app's connection. See `docs/PACKAGING.md` and `docs/SELF_CONTAINED_INSTALLER.md`.
- **Installer assets:** the recorded 0.8.1 installer is unsigned (SmartScreen warning; no trusted automatic updates). Although there is no `build/icon.ico`, the packaged app uses the **provisional `assets/brand/icon.png` "EL" icon**, which is not the owner's approved business logo. Treat a signed release and final approved branding as separate deployment requirements; see `docs/PACKAGING.md`.
  Auto-update only runs with an explicit `POS_UPDATE_FEED_URL` (https).
- **Dependencies (Sprint 04):** the 45 findings (2 critical, 32 high) were reduced to **4 moderate, all dev tooling**; `npm audit --omit=dev`
  reports **0**. Applied: `npm audit fix` (semver-compatible: drizzle-orm 0.45.4, electron-updater, vite, postcss and transitives),
  **Electron 39.2.5 -> 45.1.0**, **react-router-dom 6 -> 7.18**, **electron-builder 24 -> 26.18**, drizzle-kit 0.31.11, and the **unused `zod`
  dependency was removed** (nothing imports it). Every upgrade was validated with the full suites and the packaged smoke test. Left: `drizzle-kit`
  (via `@esbuild-kit/*` -> esbuild's dev-server advisory): dev-only generator, and npm's only "fix" is a downgrade to 0.18.1 that this
  project cannot use. Nothing was applied with `--force`. Remaining non-security majors (React 19, Vite plugin 6, lucide 1.x, eslint 10...) were not touched.
- **Operational safety (Sprint 04):** the app never migrates a database (it verifies the schema and refuses to run otherwise); migrations,
  verified backups, restore into a new database and a least-privilege runtime role are explicit commands (`docs/OPERATIONS.md`).
  Open items: the admin commands are Node scripts (a store with only the installer needs them delivered). (Sprint 06 closed: the password at rest, and a second backup location.)
- **Owner decision pending on access:** `returns:getAll`, `returns:getSaleForReturn` and `returns:create` are still open to every signed-in
  user (a vendor can look up, and return against, another seller's sale). Documented and pinned by a test, not changed. Paying a refund is not
  open: it needs an administrator PIN.
- **Refund PIN (Sprint 05, hardened in Sprint 06):** the administrator authorization and the login now share ONE attempt budget that a success never gives back, so the
  "alternate guesses and own logins" evasion no longer exists (it is tested). What remains is the nature of a small PIN space: about 5 guesses per 15 quiet minutes can still be
  made against all PINs together, so long PINs, PostgreSQL's protection and the Windows account matter. The counter file can be deleted by whoever controls the Windows account.
  The system records what the operator confirms about the physical delivery of money; it cannot verify it.
  Cash refunds are taken from the register open at payment time, not necessarily the session of the sale. No physical printer was tested for the voucher.
- **Backups:** verified manual and schedulable (Task Scheduler wrapper) backups with an optional verified second copy on an external/LAN location. Nothing is sent off-site by design.
  Backups hold real data and PIN hashes: keep the media encrypted or controlled. For source-based or externally managed installations, PostgreSQL is provisioned separately; the **0.8.0+ self-contained installer** bundles a dedicated PostgreSQL instance (including 0.8.1 and 0.8.2). That managed instance is not a Windows service and currently needs operator-initiated backups from Maintenance (`docs/SELF_CONTAINED_INSTALLER.md`). Do not assume the source-development backup scheduling instructions apply to it.
- **Pilot readiness (Sprint 06, `docs/PILOT_CHECKLIST.md`):** code is ready to be tried in a controlled pilot; it is NOT ready for a real store until: the installer is installed/uninstalled in a
  disposable environment and signed, the printer, reader and touch screen are tested, the owner's `beauty_pos` is updated deliberately (still 0000-0006 at the last check), and the
  open product questions are decided.
- Lighter-weight leftovers: a legacy unused `drizzle/migrations/0001_initial.sql`,
  the renderer lint is still gentle (warnings only for unused names).

## Demonstration build for the owner's laptop (Sprint 07) and the self-contained installer (Sprint 07.1)

* Sprint 07 made a demonstrable installer plus a fictional dataset and a presentation checklist (`docs/DEMO_CHECKLIST.md`). Sprint 07.1 (version 0.8.0) removed the manual PostgreSQL work: the installer carries a pinned official PostgreSQL
  and the first start prepares a dedicated, loopback-only, SCRAM-only instance with either the demonstration data or a clean database (`docs/SELF_CONTAINED_INSTALLER.md`, `docs/DEMO_INSTALL_LAPTOP.md`).
* **Verdicts (kept separate):** READY FOR MERGE = see the sprint report (critical controls). READY FOR SELF-CONTAINED DEMO = **NOT YET**: it requires a real install on an isolated Windows, which has not been possible (no disposable
  Windows; nothing was installed on the development PC). READY FOR STORE = no (signature, printer/reader/terminal, scheduled backups, product decisions).
* Verified here: everything driven by `npm run test:installer` (29), `test:installer-app` (14), `test:demo` (14) and `test:packaged` (16). **Not verified:** running/uninstalling the NSIS installer, a real Windows restart, the Firewall behavior,
  antivirus interaction, a clean Windows without any PostgreSQL, and physical printer/reader/terminal (manual list, `docs/DEMO_CHECKLIST.md` section D).
* Not a service: the instance starts with the application and stops when it closes. No scheduled backups for it yet (maintenance window only).

## Requirements before distributing to a real store

1. (done) PIN storage is salted scrypt. 2. (done) Packaged renderer and configuration path.
3. (done) Screens for product/inventory/price management, returns and reports.
4. Decide the pending product questions. 5. (done) Dependency upgrade + audit. 6. (done) Backup/restore procedure with a second copy. 7a. (done) Protected credentials and first-run setup.
7. (done) Electron shell hardening. Still open: code signing certificate and a trusted update channel.

## Version 0.8.1: visible fields and a cart that survives navigation

* **Fields.** The edge of every editable field (`border-input`) was 96 % light on a white page: 1.02:1 to 1.25:1, so Devoluciones (sale number, quantity to return, reason), the product search, the payment and cash dialogs,
  inventory, users, settings and the native selects were drawn but invisible. `--input` is now a green-grey with 4.4:1 on white and 4.1:1 on the grey cards (WCAG asks 3:1); fields have a white fill, disabled ones a muted fill, native
  `<select>` share the edge and focus ring. The `aria-invalid:` variant the shared fields already used exists only in Tailwind 4: it is declared for Tailwind 3 so the error state now paints (returns and receive mark their invalid field).
  The cart quantity between the - and + buttons is untouched. Measured by `npm run test:fields` (45 fields before: all under 1.25:1; after: all at or above 4.07:1).
* **Cart.** The cart lives in `lib/cart-context.tsx` above the routes: memory only, no PIN or session data, one per login session. Login, logout, an expired session and a different authenticated user all start empty.
  A checkout keeps its operation id with the exact cart, method and cash session; a payment still running when the operator leaves is tracked above the page, blocks a second one and its result is shown on return.
  Coming back, prices, stock and availability are compared with the catalog just read; differences are listed, nothing changes silently and payment waits for «Actualizar carrito». The Vender link shows the number of lines.
  Not done by design: no persistence to disk (restarting the application empties the cart), no saved or suspended carts. A payment REJECTED with a stale-stock or price code still resynchronizes the cart as in 0.8.0 (that path was not touched).
* **Upgrading from 0.8.0.** No migration, no new instance. `test:installer-app` APP-14 starts the 0.8.1 payload on a folder created and used by the 0.8.0 payload and checks: no wizard, same install id and runtime, same credentials,
  same sales, users, products and migrations. Running the NSIS installer over an installed 0.8.0 is NOT rehearsed here (manual list in `docs/DEMO_CHECKLIST.md`).

## Version 0.8.2: optional numeric keypad and automatic SKU (Sprint 08A)

* **Numeric keypad.** Off by default. An administrator turns it on in Configuración > «Este equipo»; the choice is kept in this computer's Windows profile (localStorage), not in the database, so it applies to every session on that computer and never to another one. On Vender it appears as a «123» button that opens a keypad which can be dragged, minimized and is held inside the window at any size. It types only into fields that opt in with `data-numpad` (the cart quantity: whole numbers; the cash received: up to two decimals), never into the search box (the barcode reader types there) or any PIN field, takes no focus, has no Enter key and its keys are not tab stops (so a reader's Enter can never press one). The physical keyboard keeps working and every existing validation still decides what is accepted. It is a plain element above the page, not an operating-system window. Nothing about sales, cash or inventory changed.
* **Automatic SKU.** Creating a product no longer asks for a SKU. The backend draws the product id from PostgreSQL's own sequence and stores `EL-` plus the id in six digits in the same transaction (no `MAX(id)+1`; the unique constraint is the last guard). An existing SKU is never reused, renamed or reassigned: if an old manual SKU already holds the next text, the sequence moves on. `products:create` refuses a client SKU (`SKU_AUTOMATICO`) and `products:update` refuses to change one (`SKU_NO_MODIFICABLE`); the form shows the SKU as read-only information; the barcode stays optional and independent; searching by SKU or barcode is unchanged. The runtime role needs nothing new (USAGE on the sequence it already has).
* **No schema change** (migrations stay 0000-0009): 0.8.2 installs over 0.8.0/0.8.1 without «Actualizar estructura», and going back is reinstalling 0.8.1. Not done: physical touch screen and barcode reader were not available; touch is simulated with CDP touch events and the reader as a keyboard wedge.

## Evidence for operator acceptance

Keep the automated suite verdict, physical Windows installation result, hardware acceptance and operator training as distinct records. A successful simulated scanner event or CDP touch interaction does not establish that the owner's actual reader or touchscreen is compatible. Record the exact build and device configuration for each manual sign-off; existing release limitations remain in effect.

## Interpreting exported CSV files

Exports from Reports identify the selected date range in `reporte-<from>_<to>.csv`. Cash History exports identify the register session in `corte-de-caja-<id>.csv`. When checking an export, record the source screen along with the date range or session ID, then compare the original CSV's headings and figures with that screen. Keep the original download if opening it in a spreadsheet changes the display of dates or amounts.
