# SupplyDesk

A supplier directory for a single administrator. Track contact details, filter active suppliers and export a CSV for follow-up.

**Node.js · Express · PostgreSQL · Vanilla JavaScript**

## What the dashboard counts

The [overview](index.js) counts **all suppliers** in PostgreSQL. The [directory query](models/supplierModel.js) returns the **50 highest supplier IDs**. Search, filters and CSV export operate on that list. A dashboard total of 80 with 50 directory rows is expected. Server-side pagination would let users search older records.

## Run locally

Use Node.js 24 and PostgreSQL. Create a development database named `supplier_management` and a login role that can create tables in its public schema. The app creates the [suppliers table](supplier_db.sql) on startup.

```powershell
git clone https://github.com/pheaktra365/SupplyDesk-PostgreSQL.git
cd SupplyDesk-PostgreSQL
npm ci
if (!(Test-Path .env.local)) { Copy-Item .env.example .env.local }
```

For a fresh checkout, edit [the example settings](.env.example) in your local copy `.env.local`. Set the PostgreSQL user, password and port, then choose a separate, unique `ADMIN_PASSWORD` of at least 16 characters. The example uses port 5433. If you set `DATABASE_URL`, it takes precedence over the individual database fields. Keep credentials out of Git.

```sh
npm test
npm run dev
```

Open [SupplyDesk](http://127.0.0.1:5000) and sign in with the administrator credentials. Use fictional records for testing.

## Verify the workflow

1. Open [the health check](http://127.0.0.1:5000/health). A successful database query returns `OK`.
2. Add a test supplier, edit its status and check the overview counts.
3. Filter the directory and check the CSV. Delete only the test row.
4. Sign out and open [the suppliers endpoint](http://127.0.0.1:5000/api/suppliers). Expect `401`.

`npm test` checks JavaScript syntax. The steps above exercise the running application.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/login`, `/api/logout` | Start or end a session |
| GET | `/api/overview` | Read totals |
| GET, POST | `/api/suppliers` | List or create suppliers |
| GET, PUT, DELETE | `/api/suppliers/:id` | Read, replace or delete one supplier |

API clients must keep the session cookie and send `X-SupplyDesk: 1` with writes, including login. See the [routes](routes/supplierRoutes.js), [controller](controllers/supplierController.js) and [database settings](utils/config.js).

## Hosting limits

This is a single-admin demo. Sessions live in memory and expire after eight hours or a restart. Use a single instance. The [Render blueprint](render.yaml) describes the web and database services. Review costs and retention before deploying. Configure a separate admin secret and hosted database connection, use HTTPS and verify `/health`. A fresh database starts empty.

Based on [the original supplier project](https://github.com/pheaktra365/supplier-management-system-main).
