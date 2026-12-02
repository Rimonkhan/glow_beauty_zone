# Glow Beauty Zone — Frontend Starter

A responsive React + TypeScript storefront starter for Glow Beauty Zone.
This first phase intentionally uses local sample data and browser LocalStorage.
It is not yet a production backend or a secure multi-user admin system.

## Requirements
- Node.js 20 LTS or newer
- VS Code
- Internet connection for first dependency installation

## Run locally
1. Extract the ZIP.
2. Open the `glow-beauty-zone` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Build for production
```bash
npm run build
npm run preview
```

## Configure order links
Copy `.env.example` to `.env` and replace the placeholders:

```env
VITE_WHATSAPP_NUMBER=8801XXXXXXXXX
VITE_MESSENGER_PAGE_URL=https://m.me/YOUR_PAGE_USERNAME
VITE_FACEBOOK_PAGE_URL=https://facebook.com/YOUR_PAGE
VITE_YOUTUBE_CHANNEL_URL=https://youtube.com/@YOUR_CHANNEL
```

Restart the dev server after changing `.env`.
Use the international WhatsApp number without `+`, spaces or dashes.
Do not put private API keys or database secrets in `VITE_` variables.

## Current features
- Responsive homepage and category navigation
- Product search and category filter
- Product detail modal with image gallery
- Discount display and quantity selection
- LocalStorage cart
- WhatsApp order message generation
- Messenger link placeholder
- Floating FAQ chatbot
- Demo admin panel for editing products in this browser only

## Important limitations
- Products and cart are stored only in this browser.
- Demo admin has no authentication and must not be exposed as a real admin system.
- Orders are sent as a pre-filled message; they are not automatically saved or confirmed.
- Messenger needs a real Facebook Page URL.
- Replace demo product images, prices and stock with verified shop information.
- Do not publish unverified reviews, fake stock counts or invented discounts.

## Suggested next phase
Connect Supabase:
1. Create `products`, `categories`, `orders`, `order_items`, `profiles` and `promotions`.
2. Move product reads/writes to Supabase.
3. Add Supabase Auth and server-side admin authorization.
4. Store product images in Supabase Storage.
5. Save orders before redirecting customers to WhatsApp.
6. Add row-level security (RLS) policies and test them.
See `docs/database-schema.sql` for a starting schema. Review and adapt RLS policies before production.
