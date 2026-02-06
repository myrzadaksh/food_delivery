# Food Delivery Project

https://food-delivery-three-pied.vercel.app/

A small food delivery SPA to browse dishes by category, manage a cart with live totals, and place orders. Includes a sign-in modal and client-side routing.

## Features
- Browse a menu and filter by category
- Add/remove items in a cart with real-time totals
- Checkout form with delivery details
- Sign-in / sign-up modal
- Responsive UI layout

## Tech Stack
- React (Vite)
- React Router
- Context API
- CSS

## Project Structure
- `src/components` — UI components (Navbar, FoodItem, etc.)
- `src/pages` — routed pages (Home, Cart, PlaceOrder)
- `src/context` — app state (cart logic)
- `src/assets` — images and mock data

## Getting Started

Install dependencies:

```bash
npm install
```

Run the dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the build:

```bash
npm run preview
```

## Notes
- This project uses mock data from `src/assets/assets.js`.
- Cart state is managed in `src/context/StoreContext.jsx`.
