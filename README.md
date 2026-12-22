# PrintCraft — Web-to-Print

Early implementation, not a finished assignment. See ROADMAP.md.

## Run locally
Use Node.js 22 LTS or compatible newer LTS.
```sh
npm install
npm run dev
```
Open http://localhost:3000. Copy .env.example to .env.local and configure a new Supabase project. Apply supabase/migrations/001_initial.sql once in the SQL editor. Never commit secrets.

## Implemented source (not runtime verified)
Homepage, six division links, demo configurator, quote API, initial database migration with RLS, customer login/register and basic order list.

## Pending
Full database schema, admin authorization and dashboard, editor, server print/CSV engine, proof approval, payment, invoices, notifications, reorder, tests and deployment. Demo GBP pricing and VAT are illustrative, not business-approved. No real payment is enabled.
```sh
npm run typecheck
npm run build
```
