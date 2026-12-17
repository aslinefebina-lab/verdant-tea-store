# Verdant & Co. — Tea Store

A responsive premium tea e-commerce frontend built with React, Vite and Tailwind CSS.

## Run locally
1. Install Node.js (LTS).
2. Extract this ZIP and open the `verdant-tea-store` folder in VS Code.
3. Open Terminal in that folder and run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Features
- Home, Shop, Product Detail, Cart, Checkout and Order Success pages
- 12 products stored locally in `src/data/products.js`
- Category, price, search and sort filters
- Product pouch sizes (100g / 250g / 500g), quantity controls and add-to-cart toast
- Cart persists in localStorage
- Checkout validation for name, Indian mobile number and address; no payment integration
- Responsive navigation and layouts for mobile, tablet and desktop

Product photography uses remotely hosted Unsplash images, so an internet connection is needed for photos. This is a frontend demo: orders are confirmed in the browser and are not sent to a backend.
