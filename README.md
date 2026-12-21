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

<p align="center"><a href="#he"><b>עברית</b></a> · <a href="#english"><b>English</b></a></p>

<a id="he"></a>
<div dir="rtl">

## בקצרה

| | |
|---|---|
| **הלקוח** | עסק קטן שמוכר חבילות ממותגות לאירועים |
| **התפקיד שלי** | עיצוב, פיתוח, מסד נתונים, העלאה לאוויר ואוטומציה שיווקית |
| **האתר** | [simcha-store.netlify.app](https://simcha-store.netlify.app/) |
| **סטטוס** | החנות באוויר. הפרסום האוטומטי ברשתות ממתין לחיבור חשבונות Meta של העסק |

## האתגר העסקי

העסק מוכר חבילות מותאמות אישית לאירועים. ההזמנות, המחירים ואפשרויות המוצר נוהלו ידנית, ולא הייתה חנות אונליין שבה לקוחות בוחרים חבילה ומזמינים בעצמם.

## הפתרון

חנות אונליין בעברית שמותאמת לנייד, עם חבילות לאירועים ומוצרים בודדים, עגלה ותהליך הזמנה, ו**ממשק ניהול** שבו בעלת העסק מנהלת את הקטלוג, המחירים וההזמנות בלי לגעת בקוד.

## יכולות מרכזיות

- **חנות:** חבילות לפי סוג אירוע, מוצרים בודדים, עגלה וטופס הזמנה, ועמוד "איך זה עובד"
- **ממשק ניהול:** בעלת העסק מעדכנת מוצרים ומחירים ועוקבת אחרי ההזמנות
- **בדיקת מחיר בצד השרת:** לפני כל הזמנה חדשה מסד הנתונים מחשב מחדש את המחיר מהמחירון השמור ומתעלם מהמחיר שהדפדפן שלח. הזמנה עם פער נשמרת במחיר הנכון ומסומנת לבעלת העסק
- **אבטחה:** הרשאות ברמת השורה בכל טבלה, רשימת מנהלים מורשים, והרשמה פתוחה חסומה
- **הזמנת מנהלים** דרך פונקציה בענן
- **משימה מתוזמנת** ששומרת על מסד הנתונים החינמי פעיל

## איך זה עובד

```mermaid
flowchart LR
    A[לקוח<br/>בחנות] --> B[(Supabase<br/>PostgreSQL)]
    B --> G{בדיקת מחיר<br/>בצד השרת}
    G --> O[הזמנה נשמרת<br/>במחיר הנכון]
    O --> D[ממשק ניהול<br/>בעלת העסק]
    D -->|מוצרים ומחירים| B
    N[Netlify<br/>אחסון + משימה מתוזמנת] --> A
```

## הערך העסקי

- העסק **מוכר אונליין 24/7** בחנות ממותגת משלו
- בעלת העסק **מעדכנת מחירים ומוצרים לבד**, בלי מפתח
- **אי אפשר להזמין במחיר נמוך** על ידי שינוי בדפדפן
- **שיווק בתהליך אחד:** הפוסטים מעוצבים, נכתבים ומתוזמנים במקום אחד. הפרסום האוטומטי לאינסטגרם ולפייסבוק מוכן, ויופעל אחרי שחשבונות העסק יחוברו ל-Meta

## אוטומציה שיווקית: מעיצוב הפוסט ועד אינסטגרם ופייסבוק

לעסק עוד לא הייתה נוכחות ברשתות. תהליך השיווק לוקח פוסט מרעיון ועד פרסום בתהליך אחד, בשפה החזותית של החנות ומתוך צילומי האירועים שלה.

```mermaid
flowchart LR
    I[רעיון או<br/>תדריך קמפיין] --> D[עיצוב פוסט<br/>תמונות החנות + מיתוג]
    D --> T[כיתוב בעברית<br/>+ האשטגים]
    T --> A{אישור<br/>בעלת העסק}
    A --> S[לוח<br/>פרסום]
    S --> M[תרחיש Make]
    M --> IG[אינסטגרם<br/>עסקי]
    M --> FB[עמוד<br/>פייסבוק]
```

| שלב | מה הוא עושה | סטטוס |
|---|---|---|
| **עיצוב פוסטים** | פוסטים לפיד (4:5) וסטוריז (9:16) שנוצרים מתבניות HTML עם התמונות והמיתוג של החנות | הושלם |
| **כיתוב** | כיתובים בעברית, קריאות לפעולה והאשטגים לכל פוסט | הושלם |
| **לוח פרסום** | לוח השקה לשבועיים עם שעות פרסום | הושלם |
| **פרסום אוטומטי** | תרחיש Make מפרסם את הפוסט המאושר באינסטגרם ובפייסבוק בשעה שנקבעה, דרך Meta Graph API | מוכן לחיבור ברגע שהעסק יפתח חשבון אינסטגרם עסקי ועמוד פייסבוק |

<p align="center"><img src="social-kit/preview.png" alt="ערכת השקה: ארבעה פוסטים ושני סטוריז" width="90%"></p>

[לערכת ההשקה, הכיתובים ולוח הפרסום](social-kit/README.md)

## טכנולוגיות

HTML · CSS · JavaScript · Supabase (PostgreSQL, Auth, Row Level Security, Edge Functions) · Netlify (אחסון ופונקציות מתוזמנות) · Make · Meta Graph API (Instagram, Facebook)

</div>

---

<a id="english"></a>

## At a glance

| | |
|---|---|
| **Client** | Small business selling branded event packages |
| **My role** | Design, development, database, deployment and marketing automation |
| **Live site** | [simcha-store.netlify.app](https://simcha-store.netlify.app/) |
| **Status** | Store live. Automatic social publishing waits for the business's Meta accounts to be connected |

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
- **Marketing in one flow:** posts are designed, written and scheduled in one place. Automatic publishing to Instagram and Facebook is ready and starts once the business's accounts are connected to Meta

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
