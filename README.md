# FLORASEM (online store and custom admin system for a seed company)

Онлайн магазин за семена, луковици и растения на ФЛОРАСЕМ, със собствена администрация.

FLORASEM OOD is a company from Lyaskovets, Bulgaria, that sells seeds, bulbs and planting material for home and professional gardens. We built its online store and admin system from scratch, without a ready-made CMS: 634 products with packaging photos, a store in Bulgarian and English, ordering with Econt delivery, and a log of every change. The store has been live since 7 December 2026.

**Live:** https://gaiasem.bg · **Case study:** https://saitami.bg/en/florasem-seeds-and-bulbs-online-shop

![FLORASEM store home page](screenshots/home.webp)

## What it does for the client

- **The whole catalogue online.** Vegetable and flower seeds from the FLORASEM, ELIT and Demetra series, spring and autumn bulbs, roses, vines, fruit trees, and Turfline and Masterline grass seed mixes: 634 products in 12 sections and 5 series, 631 of them with a photo of the packaging.
- **Packaging that looks like the shelf.** The packaging print files were CMYK without an embedded profile and showed in the browser with neon greens and purple reds. They are converted to screen colours on import, and every new photo uploaded through the admin system goes through the same conversion. Distorted scans were straightened one by one.
- **Orders straight to Econt.** Buyers choose an Econt office from Econt's list or an address and pay cash on delivery. The company gets an email for every order; the buyer gets a confirmation in their chosen language.
- **The company runs it alone.** Products, photos, prices, categories and text are edited in the admin system, and every change is logged: who, when, the value before and after.

## Key features

- 634 products, 631 with a photo of the packaging
- 12 sections, subgroups for roses and vines, and 5 series
- Latin name, pack size, code and growing information for every product, arranged in a table
- Store in Bulgarian and English, with an English URL for every page
- Econt delivery to an office or address, with cash on delivery
- Minimum quantity for bulbs, enforced in the cart and in the order
- Products that stay in the catalogue with a note, without ordering
- CMYK packaging colours converted for screen, on import and on every upload
- Email to the company and confirmation to the buyer for every order
- Change log for every product, price or photo update

## Architecture

```mermaid
flowchart LR
  buyer["Buyer, BG or EN"] --> store["Online store"]
  staff["Company staff"] --> admin["Admin system"]
  store --> app["Next.js app"]
  admin --> app
  app --> db[("PostgreSQL")]
  app --> econt["Econt API: offices and delivery"]
  app --> mail["Order emails"]
  admin --> colour["CMYK to screen colour conversion"]
  colour --> app
  app --> log["Change log"]
  log --> db
```

## Stack

Next.js 16 · React 19 · TypeScript · PostgreSQL · Drizzle ORM · Econt API

## Screenshots

![Sections with product counts](screenshots/sections.webp)
The sections, each with its number of products.

![Vegetable seeds category](screenshots/category-vegetable-seeds.webp)
Vegetable seeds with filtering by series and sorting by name, price and newest.

![Product page](screenshots/product-page.webp)
A product: the packaging, series, code, Latin name and pack size.

![Checkout with Econt delivery](screenshots/checkout-econt.webp)
The order: Econt delivery to an office or address, with cash on delivery.

![English version of the store](screenshots/home-english.webp)
The same store in English, with a BG and EN switcher in the top corner.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
