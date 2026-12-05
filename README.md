# NextShop — online store on Next.js

[Русская версия](README.ru.md) · **Live demo:** https://gev566.github.io/nextjs-shop/

A storefront for an electronics shop: catalog with filters, product pages, cart and checkout.

![Catalog](docs/catalog.png)

## Stack

- **Next.js 15** (App Router) and **React 19**
- **TypeScript** (strict)
- **Tailwind CSS 4**
- **Zustand** — cart persisted to `localStorage`
- **Vitest** + **Testing Library** — 40 tests
- **GitHub Actions** — lint, type check, tests, build and deploy to GitHub Pages

## Features

- Catalog: categories, search, sorting, "in stock only". Filters live in the URL, so a filtered list can be shared.
- Product pages are pre-rendered with `generateStaticParams`, each with its own `title` and `description` (`generateMetadata`).
- Cart: quantity limited by stock, totals recalculated, free shipping above a threshold, survives page reloads.
- Checkout: field validation, focus moves to the first invalid field, `aria-invalid` for screen readers. The order is not sent anywhere — it is a demo.
- Responsive layout, 404 page, checked with axe for WCAG AA issues (contrast, headings, links).

![Product page](docs/product.png)

## How it works

```
src/
  app/            pages (App Router): catalog, product, cart, checkout, 404
  components/     Catalog, ProductCard, CartView, CheckoutForm, Header …
  lib/            UI-free logic: catalog filters, cart, validation, formatting
  data/           demo product catalog (names are made up)
```

Business logic lives in `src/lib` and is unit-tested separately from components.
The site is built as static files (`output: "export"`), so there are no server functions: catalog filters run on the client via `useSearchParams`, and the cart renders after hydration so server HTML matches the client.

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
npm test           # tests
npm run build      # static build to out/
```

## Author

Gevorg Babloyan — [gev566.github.io](https://gev566.github.io/) · Telegram [@Gevorg_Babloyan](https://t.me/Gevorg_Babloyan)
