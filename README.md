# Pumpstore.in storefront

React + Vite storefront for **Pumpstore.in / Younus**, Bengaluru. Built as a GitHub Pages project site at https://nullinam.github.io/pumps/.

## Stack and local development

- React 19 and Vite
- Hash-based client routing, so page routes work on GitHub Pages without a server rewrite
- Lucide icons and responsive CSS
- Node.js 22 in the GitHub Actions build workflow

Run locally:

```sh
npm install
npm run dev
```

Create and preview a production build:

```sh
npm run build
npm run preview
```

GitHub Actions builds `dist/` and publishes it to GitHub Pages after pushes to `main`.

## Pages included

Storefront: home, shop all, categories, brands, new arrivals, best sellers, offers.

Discovery: search results, category and brand listings, product details, compare, recently viewed.

Shopping: cart, checkout demo, order confirmation demo, order tracking form, shipping and delivery, returns and refunds.

Accounts: login, registration, account, profile and addresses, orders, wishlist, invoices, support requests.

Business: about, contact, store location, quote request, bulk and institutional enquiry.

Help and content: FAQs, selection guide, warranty, privacy, terms, blog, buying guides, pump FAQs.

System: 404, empty search, payment failed, maintenance.

## Demo behaviour

- Twenty illustrative product cards use simple numbers from 1 to 20 and have no product photographs. Prices and specifications are samples.
- Supplied photographs are used only in storefront visual areas; the logo is shown as the Pumpstore wordmark. Product cards use numbered placeholders and no product photos.
- Cart, wishlist, compare list and recently viewed products persist in the visitor's browser using local storage. A demo account is required before adding items or opening account-only checkout and order pages; the demo stores only an account-created flag, not profile details.
- Quote requests open a prefilled WhatsApp message to +91 99640 71974.
- Contact links use the supplied phone +91 99640 71974, email younus@pumpstore.in and Bengaluru address.
- The language selector supports English, Kannada, Hindi, Tamil and Telugu across the storefront. The shared translator applies to page text and accessible labels, including content rendered after navigation; add a matching entry to `extraLocaleCopy` for any new product name or custom phrase to guarantee a complete translation.
- Sample product prices, product specs and cards are illustrative. Confirm all commercial details before publishing real inventory.

## Production integration still required

GitHub Pages serves static files. The login/register screens, checkout/order confirmation, tracking, invoices, support and account pages are front-end demonstrations only. They do not create secure accounts, transmit or save orders, manage inventory, issue invoices, or provide live tracking. Before taking real orders, connect a secure backend and an appropriate commerce/order service. No Razorpay integration is included. Do not put API secrets in this repository or client-side code.

The policy pages currently direct visitors to contact Pumpstore for details; replace these with approved business policies before production use.
