# Royal Perfumes — Luxury Perfume Store

## Overview

A full-stack luxury perfume e-commerce store with a customer-facing storefront and a hidden admin panel.

- **Language / direction**: Arabic UI, RTL layout (`<html lang="ar" dir="rtl">`). Brand mark "ROYAL PERFUMES" kept in Latin (Playfair Display) for elegance; all storefront copy, admin UI, product names, validation messages, and toasts are Arabic.
- **Fonts**: Cairo (Arabic sans), Markazi Text (Arabic serif), Playfair Display (Latin brand mark via `.font-brand`).
- **Storefront**: home (hero + featured perfumes), shop with category tabs (للسيدات / للرجال / عروض حصرية), product detail, cart with WhatsApp/Telegram checkout (Arabic message body).
- **Admin panel**: at `/admin` — password login, then product CRUD and store settings (store name, WhatsApp number, Telegram link).

## Stack

- **Monorepo**: pnpm workspaces, TypeScript 5.9
- **Frontend**: React + Vite, TanStack Query, Wouter, Tailwind, Framer Motion
- **Backend**: Express 5 + express-session, Drizzle ORM, PostgreSQL
- **API contract**: OpenAPI in `lib/api-spec/openapi.yaml`, Orval-generated React Query hooks + Zod schemas

## Admin Access

- URL: `/admin`
- Default password: stored in `ADMIN_PASSWORD` environment secret (default `admin123`)
  - Change it via the secrets pane to lock the admin panel down.

## Data Model

- `products` — id, name, price, description, image_url, category (`men` | `women` | `offers`), featured, created_at
- `settings` — store_name, whatsapp_number, telegram_link

Cart state lives client-side in `localStorage` (no DB persistence).

## Key Commands

- `pnpm run typecheck` — full typecheck
- `pnpm --filter @workspace/api-spec run codegen` — regenerate hooks/zod from `openapi.yaml`
- `pnpm --filter @workspace/db run push` — push DB schema
- `cd artifacts/api-server && npx tsx src/seed.ts` — seed demo perfumes + default settings
