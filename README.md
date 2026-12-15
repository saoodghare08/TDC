# The Diet Cascade

Live: https://thedietcascade.com

A full-stack healthcare platform for a nutrition brand, migrated from a static site to Next.js (App Router) + Supabase (PostgreSQL, Auth, Storage).

## What it does

- **Public site** — GSAP/Lenis scroll animations, route-level SEO metadata, JSON-LD medical schema, and dynamic XML sitemaps.
- **CMS** — full blog, recipe, and testimonial management backed by Supabase.
- **Dietitian operations** — branded diet-plan PDFs and UPI QR-enabled invoices with partial-payment balance tracking (generated with @react-pdf/renderer), plus Web Push client-reminder crons.
- **Client portal** — authenticated access to diet plans, Chart.js weight tracking, and transformation photo logs.

## Stack

Next.js (App Router) · React · Supabase (PostgreSQL, Auth, Storage) · Tailwind CSS · GSAP

Database schema lives in `supabase/migrations/`; the app is in `app/` with shared UI in `components/` and helpers in `utils/`.

## Running locally

npm install, then npm run dev. Requires a Supabase project — set the Supabase environment variables the app expects (see `utils/`) before starting the dev server, then open http://localhost:3000.

## Role

Lead developer (freelance) — design, build, and deployment.
