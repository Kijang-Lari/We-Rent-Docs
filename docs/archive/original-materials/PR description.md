feat(products): product details, demo seed and public product API

## Summary

Adds the product display fields from the PRD to the existing `Product` model,
fills them for the six existing demo products, and exposes two public,
read-only endpoints for the Next.js frontend. The Review model, its data and
`GET /products/:productId/review-summary` are unchanged.

## Changes

**Database (additive migration `20261211140000_add_product_details`)**
- `Product` gains `name`, `description`, `rentalPrice` (Int, rupiah),
  `rentalDurationDays`, `imageUrl` (all nullable) and `createdAt`
  (default `now()`).
- No new tables, enums or constraints. The Review foreign key, its index and
  the existing RLS setup are untouched.

**Demo seed (`prisma/seed.ts`)**
- Still a dry run by default; `--apply` writes.
- Fills product details only where every detail field is empty, so values the
  team has edited are never overwritten. A second run changes nothing.
- The six product IDs and twenty reviews are preserved.

**Product API (`src/products`, Controller → Service → Repository)**
- `GET /products?page=1&limit=20`: newest first; returns
  `{ data, meta: { page, limit, total, totalPages } }`. `page` must be ≥ 1 and
  `limit` must be between 1 and 50, otherwise 400.
- `GET /products/:id`: product detail; 400 for a non-UUID, 404 if not found.
- Both are public and ignore any `Authorization` header a shopper sends.

**Docs (`docs/database.md`)**
- Product fields, seed behaviour, the demo collection with image credits,
  the Product API, and a CORS note for the team.

## Demo collection

Six model-worn, full-length studio photos that follow the PRD Product Detail
Page reference. This is demo data, not WeRent's full catalogue. Rp300.000 / 4
days is the PRD's example; the other prices are demo values, not approved
pricing.

| Product | Price / 4 days |
|---|---:|
| Lilac Embroidered Maxi Dress | Rp250.000 |
| Blush Pink Ruffle Kaftan | Rp300.000 |
| Maroon Embroidered Maxi Dress | Rp325.000 |
| Sky Blue Embellished Maxi Dress | Rp275.000 |
| Navy Cape Maxi Dress | Rp350.000 |
| White Embroidered Maxi Dress | Rp250.000 |

Images: Threads Atelier (@thethreadsatelier) on Unsplash, free to use under the
Unsplash License. They are hotlinked from `images.unsplash.com`; source links
are in `docs/database.md`.

## Testing

- `npx prisma validate` / `generate`: <!-- paste result -->
- `npm run build`: <!-- paste result -->
- `npm test`: <!-- paste result -->
- `npm run lint`: <!-- paste result -->
- Migration and seed were checked on a local PostgreSQL 16 database: reviews
  unchanged, a second seed run writes nothing, an edited product is not
  overwritten, RLS still on.

## For discussion

- **CORS** is not enabled. The frontend origin(s) need to be agreed before it
  is added to `src/main.ts`.
- **Images** depend on Unsplash staying available. Moving them to Supabase
  Storage is a possible follow-up, not part of this PR.

## Deployment (after approval)

1. `npx prisma migrate deploy --config prisma7.config.ts`
2. `npm run seed` (dry run), then `npm run seed -- --apply`

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Rr2vvCut8BZrQwpErBkCTT
