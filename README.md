# Fresh Cart

Fresh Cart is a modern e-commerce frontend built with Next.js. It includes product browsing, category filters, shopping cart integration, wishlist support, user account pages, and a checkout flow.

## What’s included

- Next.js 16 with server and client components
- Redux Toolkit for cart, checkout, and wishlist state
- NextAuth for authentication routes and session handling
- Tailwind CSS and shadcn/ui for layout and components
- React Hook Form and Zod for form validation
- Swiper-based slider and product card components

## Project structure

- `src/app/` – main app routes and page components
- `src/components/` – reusable UI components and storefront sections
- `Redux/` – Redux slices, store, and hooks
- `public/` – static assets and images
- `NextAuth/` – authentication configuration

## Setup

1. Install dependencies

```bash
npm install
```

2. Run the development server

```bash
npm run dev
```

3. Open the app

Visit `http://localhost:3000` in your browser.

## Available scripts

- `npm run dev` – start development server
- `npm run build` – build production app
- `npm run start` – run production build
- `npm run lint` – run ESLint

## Notes

- Use `src/app/page.tsx` to adjust the homepage layout and featured sections.
- The app is styled with Tailwind CSS and uses shadcn/ui utility components.
- Authentication and account pages are available under `/auth` and `/account`.

## Deployment

This app can be deployed to any platform that supports Next.js. Vercel is a good option for zero-configuration deployment.

If you want to deploy manually:

```bash
npm run build
npm run start
```


