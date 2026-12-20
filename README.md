<p align="center"><img src="assets/banner.png" alt="Event Packages Online Store" width="100%"></p>

<p align="center"><b>A complete online store for a small business: storefront, admin panel and a secure cloud database.</b></p>

<p align="center">
<a href="https://simcha-store.netlify.app/"><img src="https://img.shields.io/badge/live%20site-visit-2ea44f" alt="live site"></a>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white" alt="Supabase">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Netlify-00C7B7?logo=netlify&logoColor=white" alt="Netlify">
</p>

<p align="center"><img src="screenshots/storefront.png" alt="Storefront home page" width="90%"></p>

## At a glance

| | |
|---|---|
| **Client** | Small business selling branded event packages |
| **My role** | Design, development, database, deployment and social media launch kit |
| **Live site** | [simcha-store.netlify.app](https://simcha-store.netlify.app/) |
| **Status** | Live |

## The business challenge

The business sells customized packages for events. Orders, prices and product options were managed by hand, and there was no online storefront where customers could choose a package and order it themselves.

## The solution

A Hebrew, mobile-friendly online store with event packages and single products, a cart and an order flow, and an **admin panel** where the owner manages the catalog, prices and orders without touching code.

## Key capabilities

- **Storefront:** packages by event type, single products, cart and order form, "how it works" page
- **Admin panel:** the owner edits catalog items and prices and follows orders
- **Server-side price check:** before every new order, the database recalculates the price from the saved price list and ignores the price the browser sent. A mismatch is saved at the correct price and flagged to the owner
- **Security:** row-level security on every table, an admin allowlist, and open sign-up disabled
- **Admin invitations** through a serverless function
- **Keep-alive job** so the free database tier never pauses

## How it works

```mermaid
flowchart LR
    A[Customer<br/>storefront] --> B[(Supabase<br/>PostgreSQL)]
    B --> G{Server-side<br/>price check}
    G --> O[Order saved<br/>correct price]
    O --> D[Admin panel<br/>owner]
    D -->|catalog & prices| B
    N[Netlify<br/>hosting + scheduled job] --> A
```

## Business value

- The business **sells online 24/7** with its own branded store
- The owner **updates prices and products alone**, with no developer
- **Orders cannot be underpriced** by tampering with the browser
- **Ready for launch on social media** from day one, with a consistent brand

## Social media launch kit

The business had no Instagram or Facebook presence yet, so the store shipped with a **ready-to-post launch kit** in the store's own visual language: four 4:5 feed posts built from the store's event photography, two 9:16 stories, Hebrew captions, hashtags and a two-week posting schedule. Every design is built from HTML and CSS, so the owner can change the text and export again without design software.

<p align="center"><img src="social-kit/preview.png" alt="Social media launch kit: four feed posts and two stories" width="90%"></p>

[See the full kit, captions and schedule](social-kit/README.md)

## Tech stack

HTML · CSS · JavaScript · Supabase (PostgreSQL, Auth, Row Level Security, Edge Functions) · Netlify (hosting and scheduled functions)

---

**Revital Ben Moshe** · AI Business Solutions · [GitHub](https://github.com/Revital-Ben-Moshe) · revitalbm01@gmail.com
