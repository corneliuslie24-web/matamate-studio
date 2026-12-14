# Matamate Studio — Responsive Web App

A React + Vite single-page application based on the established Matamate Studio direction: modern beauty commerce, warm pink/cream palette, editorial serif typography, and three services only — Nail Art, Eyelash, and Waxing.

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

## Demo admin access

- Email: `admin@matamate.id`
- Password: `matamate123`

## Features

- Responsive customer-facing website and service catalogue
- Service detail pages and editable gallery favourites
- Three-step appointment request flow
- Browser camera Live Try-On preview (no image upload; no camera frames are uploaded or stored)
- Admin dashboard with reservations, services, model/gallery entries, and customers
- Local persistence through browser `localStorage`
- Netlify / Cloudflare Pages / Vercel static hosting configuration

## Deploy

### Netlify
Build command: `npm run build`  
Publish directory: `dist`

`public/_redirects` is included for SPA routing.

### Cloudflare Pages
Build command: `npm run build`  
Build output directory: `dist`

### Vercel
`vercel.json` is included for SPA routing. Import the project and deploy with the Vite preset.

## Important production notes

This is a front-end application. Booking, admin records, and login are currently stored in the visitor's browser via localStorage. The demo admin credentials are not secure authentication. Before public production use, connect a backend/database, server-side authentication, booking notifications, and payment integration. Live Try-On is a camera preview with a visual guide; it does not perform ML-based nail/eye/body landmark tracking.

Images use externally hosted Unsplash image URLs and require an internet connection.

## Hosting configuration

The included `netlify.toml`, `public/_redirects`, and `vercel.json` configure client-side route fallback for the three common static hosts.
