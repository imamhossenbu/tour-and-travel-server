# Tour and Travel API

API for a tour and travel booking system: packages, bookings, reviews and SSLCommerz payments. Built with Express.

**Live:** https://tour-and-travel-server-sigma.vercel.app

## Features

- Packages and destinations
- Bookings and wishlist
- Reviews and messages
- Online payment through SSLCommerz

## Tech stack

Node.js, Express, MongoDB (Mongoose), SSLCommerz

## Run locally

```bash
git clone https://github.com/imamhossenbu/tour-and-travel-server.git
cd tour-and-travel-server
npm install
```

Create a `.env` file with your own values:

```env
PORT=
MONGO_URI=
STORE_ID=
STORE_PASSWORD=
```

Then start it:

```bash
npm run dev
```

## API routes

Under `/api`: `users`, `packages`, `destinations`, `bookings`, `payments`, `reviews`, `wishlist` and `messages`.

## Related repositories

- [tour_and_travel_management_sysytem](https://github.com/imamhossenbu/tour_and_travel_management_sysytem): Tour and travel booking web app with packages, wishlist, payments, reviews and user and admin dashboards. Built with React.
