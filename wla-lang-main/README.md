# CasaBatangueño

Apartment & Dormitory Rental Management System for properties around Alangilan, Batangas City.

CasaBatangueño has two parts in one app:

- **Customer portal (`/`):** A public marketplace where visitors search listings, view them on a map, and send a rental application.
- **Owner portal (`/owner.html`):** A private dashboard where owners, admins, and staff manage properties, rooms, tenants, applications, payments, and expenses, and view financial reports.

## Features

### Customer portal

- Search and filter by location/name, property type, price range, occupants, amenity, and availability
- Interactive map (Leaflet + OpenStreetMap) with a marker for each listing
- Property details: gallery, room table with free beds, amenities, house rules, contact info, and mini map
- Online rental application that returns a reference number (e.g. `APP-2026-1045`)

### Owner portal

- JWT login with three roles: `owner`, `admin`, `staff`
- Dashboard with KPI cards and six Chart.js charts (monthly income, monthly expenses, income vs. expenses, room occupancy, payment status, property performance)
- Date-range filter: today, week, month, year, all time, or custom range
- CRUD pages for properties, buildings, rooms, tenants, payments, and expenses
- Application workflow: review, approve/reserve a room, then convert to a tenant
- Tenant tools: payment history and move-out
- Printable payment receipts
- Financial reports with Print, PDF, and Excel export
- User management (admin only)
- **Reset demo data** button to restore the original sample data

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Backend | Node.js, Express 4 |
| Security | `bcryptjs` (password hashing), `jsonwebtoken` (JWT, 12h expiry) |
| Data | JSON file (`server/db.js`); MySQL schema included separately |
| Libraries (CDN) | Chart.js, Leaflet, jsPDF + AutoTable, SheetJS (`xlsx`) |
| Hosting | Local Node server or Vercel serverless |

## Getting started

**Requirements:** Node.js 18.11 or newer (needed for `npm run dev`) and Git.

```bash
git clone https://github.com/drainedjer/Casa_Batangueno_WebSys.git
cd Casa_Batangueno_WebSys
npm install
npm start
```

Then open:

- **Customer portal:** http://localhost:3000
- **Owner portal:** http://localhost:3000/owner.html

For auto-restart while developing, run:

```bash
npm run dev
```

## Environment variables (optional)

Create a `.env` file in the project root:

```env
PORT=3000
JWT_SECRET=change-this-to-a-long-random-string
```

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Port the server listens on |
| `JWT_SECRET` | built-in demo secret | Secret used to sign login tokens. Always set your own outside of class demos. |

## Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Owner | `owner@casa-bat.com` | `Owner123!` |
| Admin | `admin@casa-bat.com` | `Admin123!` |
| Staff | `staff@casa-bat.com` | `Staff123!` |

## Role permissions

| Action | Staff | Owner | Admin |
| --- | :---: | :---: | :---: |
| View dashboard, reports and all data | ✓ | ✓ | ✓ |
| Add/edit rooms, tenants, payments, expenses, applications | ✓ | ✓ | ✓ |
| Create/edit/delete properties and buildings | | ✓ | ✓ |
| Delete rooms, tenants, expenses | | ✓ | ✓ |
| Reset demo data | | ✓ | ✓ |
| Manage system users | | | ✓ |

## Project structure

```text
├── api/
│   └── index.js          Vercel serverless entry (re-uses server/app.js)
├── database/
│   ├── schema.sql        19-table MySQL/MariaDB schema
│   └── seed.sql          Sample data for the MySQL schema
├── public/
│   ├── index.html        Customer portal
│   ├── owner.html        Owner dashboard
│   ├── css/              style.css (shared), public.css, owner.css
│   ├── js/               common.js (helpers), site.js (customer), owner.js (dashboard)
│   └── images/           Property and room photos
├── server/
│   ├── app.js            Express app: auth, public API, dashboard, CRUD, reports
│   ├── db.js             Data layer (the only file that touches storage)
│   ├── server.js         Starts the server (npm start)
│   ├── seed.json         Original demo data
│   └── data/store.json   Live data, created at runtime
├── vercel.json           Rewrites /api/* to the serverless function
└── package.json
```

## API overview

All endpoints are under `/api`. Everything except `/api/health`, `/api/public/*`, and `/api/auth/login` requires an `Authorization: Bearer <token>` header.

| Area | Endpoints |
| --- | --- |
| Health | `GET /health` |
| Auth | `POST /auth/login`, `GET /auth/me` |
| Public | `GET /public/properties`, `GET /public/properties/:id`, `POST /public/applications` |
| Dashboard | `GET /dashboard/summary?range=today\|week\|month\|year\|all\|custom&start&end` |
| Properties | `GET/POST /properties`, `PUT/DELETE /properties/:id`, `PATCH /properties/:id/publish` |
| Buildings | `GET/POST /buildings`, `PUT/DELETE /buildings/:id` |
| Rooms | `GET/POST /rooms`, `PUT/DELETE /rooms/:id` |
| Tenants | `GET/POST /tenants`, `PUT/DELETE /tenants/:id`, `POST /tenants/:id/move-out` |
| Applications | `GET /applications`, `PATCH /applications/:id/status`, `POST /applications/:id/convert` |
| Payments | `GET/POST /payments`, `PUT /payments/:id` |
| Expenses | `GET/POST /expenses`, `PUT/DELETE /expenses/:id` |
| Reports | `GET /reports/financial` (same range parameters as the dashboard) |
| Users (admin) | `GET/POST /users` |
| Demo | `POST /demo/reset` |

## Business rules worth knowing

- Room status and bed counts are recalculated automatically from active tenants and approved/reserved applications.
- A room cannot be assigned to a tenant if it is full or under maintenance.
- A single-bed room cannot be reserved by two applications at once.
- Payment status (`Paid` / `Partial` / `Pending` / `Overdue`) and remaining balance are derived from the amount due, amount paid, and due date.
- Only one payment record is allowed per tenant per billing month.
- A property with active tenants cannot be deleted; a building with rooms cannot be deleted.

## Resetting demo data

Click **Reset demo data** in the owner portal's top bar to restore `server/seed.json`.

If you edited `server/seed.json` and still see old data, delete `server/data/store.json` and restart the server.

## Using MySQL instead of the JSON file

`database/schema.sql` and `database/seed.sql` are ready to import with phpMyAdmin (XAMPP) or the MySQL CLI:

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed.sql
```

The schema creates the `rental_management_db` database with 19 tables: `users`, `owners`, `properties`, `buildings`, `rooms`, `tenants`, `rental_contracts`, `rental_applications`, `reservations`, `payments`, `expense_categories`, `expenses`, `amenities`, `property_amenities`, `property_images`, `room_images`, `payment_receipts`, `notifications`, and `audit_logs`.

The running app does not use MySQL yet. To switch, rewrite the helpers in `server/db.js` and the `s()` / `db.get()` calls in `server/app.js` using `mysql2/promise` with parameterised (`?`) queries.

## Deploying to Vercel

The project is Vercel-ready: `vercel.json` routes `/api/*` to `api/index.js`, and the `public/` folder is served statically.

Note: on Vercel the filesystem is read-only except `/tmp`, so demo data is stored there and resets whenever the serverless function restarts. For persistent data, migrate to a hosted database (see the MySQL section).

Set `JWT_SECRET` in your Vercel project's environment variables before deploying.

## Known limitations

- Demo data storage is a JSON file: fine for a class project, not for production.
- Login has no rate limiting or password reset.
- The default JWT secret is public in the source; always override it with `JWT_SECRET`.
- Payment receipts open in a pop-up window, so the browser must allow pop-ups.

