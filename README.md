# Lavka — Russian Marketplace Jordan

A multilingual marketplace prototype connecting Jordanian customers with small businesses selling Russian products.

## Run locally

Open `index.html` in a browser, or serve this directory with any static file server:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Prototype features

- Arabic, English, and Russian interface with RTL layout for Arabic.
- Customer storefront with nearby shop cards, product search, category filters, and a persistent cart.
- Each project has its own shop page. The cart groups items by project and prepares a separate WhatsApp order for each seller, including the buyer's contact and delivery details.
- Seller application form with Russian-product eligibility, proposed monthly plans, and admin review.
- Seller demo dashboard can add products with photos and prices.
- Each shop is associated with a Jordan country/city and JOD currency configuration, ready for later market expansion.
- Side navigation provides pages and category shortcuts, plus country, governorate, and area selection across all 22 Arab League countries represented in the prototype.
- Account sign-up prevents duplicate email and phone registrations.
- Store applications prevent duplicate normalized store names and duplicate store-logo image data.
- Store subscription checkout includes popular payment choices and a payment-proof upload. The submitted application remains pending until admin approval.
- Seller product additions and changes remain in an admin moderation queue until approved.
- Demo sign-in routes buyer, seller, and admin accounts to their corresponding views.
- Seller and admin dashboard previews, with a mobile bottom navigation.

## Before launch

This is a front-end prototype. Sign-in is simulated in the browser and is not secure authentication; applications, seller products, and product photos are stored only in local browser storage. Real multi-user accounts, authorization, shared product/order data, subscription billing, and admin actions need a backend. Use only these demo accounts (password for each: `lavka2026`):

- `buyer@lavka.demo`
- `seller@lavka.demo`
- `admin@lavka.demo`

Product listings and WhatsApp numbers are demo data and must be replaced with approved seller information.
Subscription prices (5, 10, and 20 JOD/month) are proposed pilot prices, not validated market rates. WhatsApp messages are order requests; sellers must confirm availability, delivery, and payment directly with the customer.
