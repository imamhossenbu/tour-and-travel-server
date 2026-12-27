<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Tour and Travel API cover with a sample of its code">

# Tour and Travel API

**Packages, bookings, reviews and payments for a tour company**

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">

<a href="https://tour-and-travel-server-sigma.vercel.app"><b>Live API</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/tour_and_travel_management_sysytem"><b>tour_and_travel_management_sysytem</b></a>

</div>

---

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
