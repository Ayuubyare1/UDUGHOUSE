# UDUGHOUSE

Premium Somali storefront built with Vite and Supabase.

## Features
- Live product catalogue from Supabase
- Persistent cart (browser storage)
- Somali checkout with server-side price calculation through `place_order`
- WhatsApp order handoff / cash on delivery
- Admin login for the configured owner email only
- Admin product management and order status management

## Cloudflare Pages
Build command: `npm run build`
Build output directory: `dist`
Production branch: `main`

Set these environment variables in Cloudflare Pages for both production and preview:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` (the Supabase publishable key)

## Netlify (legacy)
Build command: `npm run build`
Publish directory: `dist`

## Admin
The owner must create/confirm the Supabase Auth user for `cadeayuub310@gmail.com` in the Supabase dashboard. The site deliberately has no public admin registration or default password. Row Level Security restricts product/order management to that exact authenticated email.

Product images can be managed by pasting a public image URL in the admin panel. Supabase Storage is not required for the current implementation.

## Database
The project uses the existing `products`, `orders`, and `order_items` tables plus the `place_order` RPC. The secure checkout function calculates prices from the database and ignores client-supplied prices.
