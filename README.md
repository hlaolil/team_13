# Handcrafted Haven

A marketplace where artisans sell handmade goods. Buyers browse and search products, open a product's page with photos and reviews, and see the seller's other work. Sellers get a dashboard for their products, orders, earnings, messages and reviews.

This was a team project (Team 13) for WDD 430 (Web Full-Stack Development) at BYU–Pathway Worldwide. This repository is my fork of the team repository, [McWise02/team_13_handcrafted_haven](https://github.com/McWise02/team_13_handcrafted_haven).

**Live:** https://team-13-handcrafted-haven.vercel.app

## Built with

- **Next.js** (App Router) with TypeScript and Tailwind CSS
- **Auth.js (NextAuth)** for login and registration, with bcrypt password hashing
- **Prisma** with PostgreSQL. The models are `User`, `Product` and `Review` (`prisma/schema.prisma`)
- **Supabase** for product image storage
- **Zod** for form validation

## Pages

| Route | What it is |
| --- | --- |
| `/` | Home |
| `/browse` | Product list with search and pagination |
| `/browse/product/view/[id]` | Product page with an image carousel, reviews and more from the seller |
| `/login`, `/register` | Accounts |
| `/dashboard/...` | Seller dashboard: overview, my products (add and edit), orders, live orders, earnings, sales and order-status charts, top products, messages, reviews and ratings, notifications, profile and account settings, help |
| `/api/products` | Product API |

## Run it locally

```bash
npm install
npx prisma generate
npm run dev        # http://localhost:3000
```

Create `.env` with:

| Variable | What |
| --- | --- |
| `DB_CONNECT_URL` | PostgreSQL connection string (used by Prisma) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous key |
| `AUTH_SECRET` | Secret used by Auth.js to sign sessions |
