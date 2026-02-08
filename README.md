# Epstein Files Hub (Netlify + Neon + Stripe) — MVP

Static frontend + Netlify Functions. Reliable deploy (no SSR).

## Netlify
- Build: `npm run build`
- Publish: `site`
- Redirects: `/api/*` -> `/.netlify/functions/*`

## Env vars
See `.env.example`.

## Neon
Run `database/schema.sql`.

## Seed demo docs
POST `/.netlify/functions/seed` with header:
`Authorization: Bearer <ADMIN_SEED_TOKEN>`

## Stripe
Webhook endpoint:
`https://YOUR-SITE.netlify.app/.netlify/functions/stripe-webhook`

Events:
- customer.subscription.created
- customer.subscription.updated
- customer.subscription.deleted
