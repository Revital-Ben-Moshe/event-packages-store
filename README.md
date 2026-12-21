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

<div dir="rtl">

**🇮🇱 בעברית:** חנות אונליין לעסק שמוכר חבילות לאירועים. ההזמנות והמחירים נוהלו ידנית ולא הייתה חנות. היום יש חנות בעברית שמותאמת לנייד, עגלה והזמנה, וממשק ניהול שבו בעלת העסק מעדכנת מוצרים ומחירים בלי קוד. נוסף לזה נבנה תהליך שיווק אוטומטי: מעיצוב הפוסט בשפה של העסק, דרך כיתוב בעברית ואישור, ועד פרסום מתוזמן באינסטגרם ובפייסבוק. האתר באוויר.

</div>

## At a glance

| | |
|---|---|
| **Client** | Small business selling branded event packages |
| **My role** | Design, development, database, deployment and marketing automation |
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
- **Marketing on autopilot:** posts are designed, written and scheduled in one flow, ready to publish to Instagram and Facebook

## Marketing automation: from post design to Instagram and Facebook

The business had no social media presence yet. The marketing workflow takes a post from idea to publishing in one flow, in the store's own visual language and built from its event photography.

```mermaid
flowchart LR
    I[Idea or<br/>campaign brief] --> D[Post design<br/>store photos + brand]
    D --> T[Hebrew caption<br/>+ hashtags]
    T --> A{Owner<br/>approval}
    A --> S[Posting<br/>schedule]
    S --> M[Make scenario]
    M --> IG[Instagram<br/>Business]
    M --> FB[Facebook<br/>Page]
```

| Stage | What it does | Status |
|---|---|---|
| **Post design** | Feed posts (4:5) and stories (9:16) generated from HTML templates with the store's photos and brand | Done |
| **Copy** | Hebrew captions, calls to action and hashtags for every post | Done |
| **Schedule** | Two-week launch calendar with posting times | Done |
| **Automatic publishing** | A Make scenario publishes the approved post to Instagram and Facebook at the scheduled time, through the Meta Graph API | Ready to connect once the business opens its Instagram Business account and Facebook Page |

<p align="center"><img src="social-kit/preview.png" alt="Launch kit: four feed posts and two stories" width="90%"></p>

[See the launch kit, captions and schedule](social-kit/README.md)

## Tech stack

HTML · CSS · JavaScript · Supabase (PostgreSQL, Auth, Row Level Security, Edge Functions) · Netlify (hosting and scheduled functions) · Make · Meta Graph API (Instagram, Facebook)

---

**Revital Ben Moshe** · AI Business Solutions · [GitHub](https://github.com/Revital-Ben-Moshe) · revitalbm01@gmail.com
