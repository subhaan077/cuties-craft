# Cutie’s Craft

A storefront and order management system for a handmade crochet studio in Quetta, Pakistan.

[Visit the shop ↗](https://cutiescraft-next.vercel.app) · [Build a gift box](https://cutiescraft-next.vercel.app/gift-box) · [Browse screenshots](GALLERY.md) · [Developer profile](https://github.com/subhaan077)

[![Cutie’s Craft homepage with a handmade crochet piece in progress](screenshots/craft-desktop-home.jpg)](https://cutiescraft-next.vercel.app)

[Technical case study](https://subhaan077.github.io/craft.html) · [Watch the 30-second walkthrough](https://subhaan077.github.io/craft.html#demo)

## From a single bookmark to a custom order

A customer can browse the catalog, choose a handmade piece and check delivery costs before signing in. In the example below, a **Rs. 200 bookmark** with **Rs. 250 delivery** brings the cart to **Rs. 450**.

<p align="center">
  <a href="screenshots/craft-phone-product.jpg"><img src="screenshots/craft-phone-product.jpg" width="31%" alt="Floral bookmarks on a phone"></a>
  <a href="screenshots/craft-phone-detail.jpg"><img src="screenshots/craft-phone-detail.jpg" width="31%" alt="Product details and delivery terms"></a>
  <a href="screenshots/craft-phone-cart.jpg"><img src="screenshots/craft-phone-cart.jpg" width="31%" alt="One bookmark and its delivery fee in the cart"></a>
</p>

| Customer need | What the store does |
| --- | --- |
| Find a gift by category | Search the catalog, filter by category or sort by price. |
| Put several pieces in one box | Pick one to five items, choose a ribbon and add a personal note. |
| Request a different size or colour | Send specifications and an optional reference image through the custom order form. |
| Review a purchase | Sign in to see order history. Customers can review a piece after delivery. |

## Inside the studio

The studio team manages its catalog from a separate dashboard. A product can carry its own price, delivery terms and availability. The [catalog screenshot](screenshots/studio-catalog.jpg) shows the management interface using the project's earlier demo catalog. Customer records and order reports are excluded.

## How it fits together

```mermaid
flowchart LR
  Shopper --> Store[Next.js storefront]
  Staff --> Studio[Studio dashboard]
  Store --> Server[Server-side checks]
  Studio --> Server
  Server --> Clerk[Clerk identity]
  Server --> Data[(Supabase / PostgreSQL)]
```

**Stack** · Next.js, React, JavaScript, Supabase, Clerk and Vercel.

The storefront keeps browsing open to guests. Signing in connects the cart to an account and gives the customer access to past purchases. The studio uses separate staff controls to manage orders and products.

This public showcase contains documentation and screenshots. The application source stays private.
