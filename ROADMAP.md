# Web-to-Print — Development Roadmap

Status: Planned; implementation not started. Proposed brand: PrintCraft.

## Architecture
Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui, Supabase PostgreSQL/Auth/private Storage, Fabric.js, Zustand, Zod, React Hook Form, Stripe, PDF-lib, Papa Parse, Recharts, Lucide and Playwright. Use Node server APIs and a server-side rendering worker where necessary; PDF-lib alone does not render canvas artwork. Keep secrets server-side. Public visitor, customer and administrator permissions must be distinct.

## Design
Premium boutique-industrial storefront, mobile-first, subtle motion, product gallery and six equal-weight category tiles. Proposed palette: #0F172A, #6366F1, #8B5CF6, #F8FAFC, #10B981. Plus Jakarta Sans and Inter.

## Phases
### 1. Initialization (1–2h)
- [ ] Initialize Next.js, TypeScript, Tailwind, ESLint and shadcn/ui.
- [ ] Configure Git, modular directories, environment example and new Supabase project.
- [ ] Verify local development and production build.
### 2. Database and auth (3–5h)
- [ ] SQL migrations, seed data, customer signup/login, admin authorization.
- [ ] RLS policies and private storage; test cross-account isolation.
### 3. Storefront (4–6h)
- [ ] Navbar, homepage, footer, gallery, search and filters.
- [ ] Six divisions: labels/stickers, race/event numbers, MTB boards, stamps, trophies, laser-cut work.
- [ ] Dynamic product pages and responsive layouts.
### 4. Configuration and pricing (3–5h)
- [ ] Parameter-driven size, material, orientation, finish and quantity; no SKU per dimension.
- [ ] Database-driven per-unit pricing, volume discounts and VAT-inclusive totals.
- [ ] Server-side validation and integer minor-unit currency calculations.
### 5. Design studio (8–14h)
- [ ] Fabric.js templates, text/fonts/colours/shapes, logos, move/resize/rotate, layers, undo/redo.
- [ ] Print-area constraints, bleed guides, zoom, placeholder fitting and real-time proof.
- [ ] Save canvas JSON and support finished PDF/SVG/AI/PNG upload with validation.
### 6. Print engine (5–8h)
- [ ] Server-side high-resolution PDF/PNG generation with physical dimensions, DPI and bleed.
- [ ] CSV mapping and per-row artwork generation; shrink-to-fit, tracking and font limits.
- [ ] Order-based output directories and predictable names.
- [ ] Versioned proofs, change requests, approval identity/time and immutable approved revision; gate production downloads on approval.
### 7. Checkout (4–6h)
- [ ] Cart, shipping/billing, Stripe test checkout, verified idempotent webhooks.
- [ ] Transactional order capture, invoices and accounting-ready export; no subscription billing.
### 8. Customer dashboard (3–5h)
- [ ] Profile, saved designs, proofs, order tracking, invoices and one-click reorder.
- [ ] Order/proof/completion email notifications; no customer access to production files.
### 9. Admin dashboard (5–8h)
- [ ] Users, products, templates, pricing, orders, proofs, analytics.
- [ ] Search/filter jobs, readiness indicators, approved file downloads, archive.
- [ ] Pipeline: Quote → Order → Artwork → Proof → Production → Completed.
### 10. Testing (4–6h)
- [ ] End-to-end customer/admin journeys, RLS, pricing, discount, upload, CSV, proof gate, reorder, payment success/failure.
- [ ] Responsive/accessibility, error handling, performance, production build.
### 11. Deployment (2–3h)
- [ ] New Vercel account and new Supabase project; HTTPS and secure environment configuration.
- [ ] Public deployed URL, limited customer/admin demo credentials shared privately, source code and documented database.
- [ ] README, demo, requirement traceability and final verification.

## Proposed data model
profiles, categories, products, product_options, pricing_rules, designs, design_versions, design_assets, proofs, cart_items, orders, order_items, payments, print_files, production_jobs, addresses. Add template, notification and audit structures as needed. Use foreign keys, indexes, RLS, immutable order pricing snapshots and approval logs. Support future divisions, corporate accounts, mobile clients and accounting integrations.

## Structure
src/app (storefront, auth, products, editor, cart, checkout, dashboard, admin, api); src/components (ui, layout, products, editor); src/features (pricing, print-engine, payments, orders); src/lib (supabase, validations); src/hooks; src/stores; src/types; public; supabase/migrations; tests; docs.

## Routes
Customer: /, /products, /products/[slug], /editor/[id], /cart, /checkout, /login, /register, /dashboard/orders, /dashboard/designs, /dashboard/profile, /dashboard/proofs.
Admin: /admin, /admin/products, /admin/categories, /admin/orders, /admin/customers, /admin/pricing, /admin/production, /admin/proofs, /admin/analytics, /admin/settings.

## Git and schedule
main = stable; develop = integration; feature/auth, feature/storefront, feature/pricing, feature/design-editor, feature/print-engine, feature/checkout, feature/admin. Use small commits and tests before merging.
Estimated phase total: 42–68 hours, aggressive 7–10 day plan, not a delivery guarantee. Prioritize a working end-to-end MVP if time constrained and explicitly document missing features. Do not claim full completion until verified.

## Security and open decisions
Never commit .env files, credentials, private artwork or confidential source documents. Confirm currency, VAT rate, material pricing, print dimensions/bleed/DPI, shipping and supported artwork conversion before production use. Demo rates must be labelled. Document architectural decisions and limitations.
