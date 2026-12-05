# RouterX — Connect Beyond Limits

A responsive Next.js storefront starter based on the supplied RouterX brief.

## Included
- Responsive storefront homepage with RouterX visual identity
- Category navigation, product search/filter and demo product cards
- Interactive cart drawer (client-side demonstration state)
- Fiber availability inquiry form (demo confirmation only)
- Newsletter interaction (demo confirmation only)
- English / Sinhala language toggle for key homepage copy
- WhatsApp action that activates only after a real business number is configured
- Supabase/PostgreSQL starter schema with conservative RLS defaults
- Environment variable template

## Run locally

Requirements: Node.js 18.17+ and npm.

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## Before production

This repository is a polished frontend and backend-integration foundation, **not yet a production-ready commerce system**. The following require business credentials, decisions and implementation:

1. Create a Supabase project, review `database/schema.sql`, apply migrations, configure Auth, Storage and admin role claims.
2. Replace demo form handlers with server-side API routes, validation, abuse protection and database writes. The current Fiber form does not persist submissions.
3. Add product CRUD and inventory management behind verified admin authorization.
4. Implement order creation, server-side pricing, shipping rules, coupon validation and customer order tracking.
5. Integrate a Sri Lanka-supported payment gateway. Verify payment using signed server-to-server callbacks; never trust a browser redirect as proof of payment and never store card data.
6. Configure `NEXT_PUBLIC_WHATSAPP_NUMBER` in international digits-only format. Do not publish until the number is verified.
7. Configure real email delivery, analytics, legal policies, privacy consent and operational support contacts.
8. Verify reseller authorization and obtain permission for any SLT-MOBITEL trademarks, logos, product photography or claims before publishing.
9. Replace sample catalogue entries with verified SKUs, specifications, stock and approved prices. No real SLT-MOBITEL prices/offers are invented in this starter.
10. Add Sinhala translations for every page and form, then test with native speakers.

## Deployment

Deploy to Vercel by importing this project, setting environment variables, and running the production build. Configure Supabase URL/keys in the Vercel project settings. Use a separate server-only secret for privileged database operations. Add a custom domain only after the business identity and required disclosures are finalized.

## Notes

- The product prices are intentionally marked “Inquire for price”.
- Cart state is in-memory and resets on refresh; persistence and checkout are not connected.
- Inquiry and newsletter submissions are demo-only and are not transmitted or stored.
- Admin dashboard, authentication and payment processing are not represented as live features.
# router-x
