# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Artifacts

### LedGer B2B Product Catalog (`artifacts/ledger-showcase`)
- **Type**: React + Vite multi-page app (presentation-first, no backend)
- **Preview path**: `/`
- **Router**: wouter with routes: `/`, `/catalog`, `/catalog/:id`, `/quote`, `/about`, `/contact`
- **Description**: Premium B2B product catalog for LedGer luxury electrical switches and sockets
- **Key Features**:
  - Multi-page architecture with 6 routes (Home, Catalog, Product Detail, Quote, About, Contact)
  - Advanced catalog filtering: Series (Music/Classic), Product Type (Switch/Socket/Dimmer), Finish Color (White/Black/Silver/Gold)
  - Off-canvas mobile filter panel with framer-motion animation
  - Single product detail pages with image gallery, technical specs table, quantity selector
  - B2B "Add to Quote" system with React context + localStorage persistence
  - Request a Quote page with comprehensive B2B form (Company, Contact Person, Country, Project Type)
  - Bilingual support (English LTR / Arabic RTL) with language toggle
  - CSS logical properties for automatic RTL layout mirroring (NO rtl: Tailwind variants)
  - Google Fonts: Inter (English), Cairo (Arabic) — switched via `html[dir="rtl"]`
  - framer-motion animations throughout
  - Mobile-first responsive design
- **Color Palette**: Deep Teal (#0E3D5C), Dark Navy (#08202F), Gold (#C9A84C), Silver (#C0C0C0)
- **Product Data**: 12 products in `src/data/products.ts` — 6 Music Series, 6 Classic Series
- **Key Contexts**: LanguageContext (bilingual), QuoteContext (B2B cart)
- **Generated Images**: All product images in `artifacts/ledger-showcase/public/images/`
- **File Structure**:
  - `src/pages/` — Home, CatalogPage, ProductPage, QuotePage, AboutPage, ContactPage
  - `src/components/catalog/` — FilterSidebar, ProductGrid, ProductCard
  - `src/components/product/` — ImageGallery, ProductInfo, SpecsTable, RelatedProducts
  - `src/components/quote/` — QuoteSummary, QuoteForm
  - `src/components/` — Layout, Navbar, Footer, Hero, BrandStatement, MusicSeries, ClassicSeries
  - `src/context/` — LanguageContext, QuoteContext
  - `src/data/` — products.ts

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
