# Tutoria Salon

A full-stack salon appointment platform. Customers can browse services and stylists, book an available time slot, and manage their bookings. Salon staff use a private admin dashboard to manage bookings and review business analytics.

Built with the MERN stack: MongoDB, Express, React, and Node.js.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Demo Accounts](#demo-accounts)
- [API Reference](#api-reference)
- [How Booking Works](#how-booking-works)
- [Payment](#payment)
- [Deployment](#deployment)
- [License](#license)

---

## Features

### Customer

- **Service menu** for women and men, showing price and duration for each service
- **Stylist directory** showing rating, areas of expertise, and working days
- **Account registration and login**, with the session kept across page refreshes
- **Three-step booking flow**
  1. Personal details (name, email, phone, age, gender)
  2. Service and stylist selection, filtered by gender and expertise
  3. Date and time selection
- **Live availability**, with each time slot marked as free or booked. Breaks are added automatically between appointments.
- **Booking confirmation screen** with a summary of the appointment
- **My bookings page** with Upcoming, Past, and Cancelled tabs
- **Self-service cancellation** for upcoming bookings at least 24 hours before the appointment
- **Automatic status update**: upcoming bookings whose time has passed are marked as completed

### Admin

- **Dashboard** with totals for all bookings, upcoming, today's appointments, cancelled, and revenue (cancelled bookings are excluded from revenue)
- **Top services** summary on the dashboard
- **Booking management** with filters for date, gender, and status
- **Edit booking**: change the date, time, status, or admin note
- **Cancel booking** from the admin panel, with an optional reason saved on the booking
- **WhatsApp message link**: prepares a pre-filled WhatsApp message for the customer, which the admin sends from WhatsApp
- **Statistics page** with charts for:
  - Top services and top stylists
  - Bookings and revenue over the last 30 days
  - Revenue and bookings over the last 6 months
  - Breakdowns by status, gender, and payment method
  - Summary cards for total bookings, revenue, unique customers, and today's bookings
- **Power BI panel** (optional): paste the embed link of a published Power BI report to display it on the Statistics page. The link is saved in that browser only.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite 5, React Router DOM 6, Axios |
| Backend | Node.js, Express 4 |
| Database | MongoDB, Mongoose 8 |
| Authentication | JSON Web Tokens (jsonwebtoken), bcryptjs |
| Development tools | Nodemon, Morgan, dotenv |
| Styling | Plain CSS (`index.css`, `StatisticsPage.css`) and inline style objects |
| Deployment | Vercel (frontend), Render (backend), MongoDB Atlas (database) |

---

## Architecture

```
┌──────────────────────────┐      HTTPS / JSON      ┌──────────────────────────┐
│  React SPA (Vite)        │  ────────────────────▶ │  Express REST API        │
│  Pages · Context · Axios │  Authorization: Bearer │  Routes → Middleware →   │
│                          │  ◀──────────────────── │  Controllers → Models    │
└──────────────────────────┘                        └────────────┬─────────────┘
                                                                 │
                                                    ┌────────────▼─────────────┐
                                                    │  MongoDB                 │
                                                    │  users · stylists ·      │
                                                    │  bookings                │
                                                    └──────────────────────────┘
```

- **Authentication:** a signed JWT is stored in `localStorage` and sent in the `Authorization` header on each request.
- **Authorization:** enforced on the server. The `protect` middleware verifies the token, and the `admin` middleware checks the `isAdmin` flag in the database. Frontend route guards only control what is displayed.
- **Availability:** calculated on the server from the stylist's working hours and existing bookings. The server checks the slot again when a booking is created.

---

## Project Structure

```
tutoria/
├── backend/
│   ├── config/
│   │   └── db.js                    # MongoDB connection
│   ├── controllers/
│   │   ├── adminController.js       # Dashboard, bookings, WhatsApp link, analytics
│   │   ├── authController.js        # Register, login, current user
│   │   ├── bookingController.js     # Slots, create, my bookings, cancel
│   │   └── stylistController.js     # Stylist list and admin management
│   ├── middleware/
│   │   ├── authMiddleware.js        # protect (JWT) and admin (role check)
│   │   └── errorMiddleware.js       # 404 and error handlers
│   ├── models/
│   │   ├── Booking.js
│   │   ├── Stylist.js
│   │   └── User.js
│   ├── routes/
│   │   ├── adminRoutes.js
│   │   ├── authRoutes.js
│   │   ├── bookingRoutes.js
│   │   └── stylistRoutes.js
│   ├── utils/
│   │   ├── generateToken.js
│   │   └── seedData.js              # Seeds stylists and demo accounts
│   ├── .env.example
│   ├── package.json
│   └── server.js                    # Application entry point
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   └── Footer.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx      # Session state and auth actions
│   │   ├── pages/
│   │   │   ├── AboutPage.jsx
│   │   │   ├── AccountPage.jsx      # My bookings and cancellation
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── BookPage.jsx         # Booking wizard
│   │   │   ├── HistoryPage.jsx
│   │   │   ├── HomePage.jsx
│   │   │   ├── LoginPage.jsx        # Login and registration
│   │   │   ├── ServicesPage.jsx
│   │   │   ├── StatisticsPage.jsx   # Admin analytics and Power BI panel
│   │   │   └── StylistsPage.jsx
│   │   ├── utils/
│   │   │   ├── api.js               # Axios instance and API calls
│   │   │   ├── constants.js         # Service menu, colours, weekday names
│   │   │   └── helpers.js           # Date and currency helpers
│   │   ├── App.jsx                  # Routes and guards
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── vite.config.js               # Dev server and /api proxy
│   └── package.json
│
├── DEPLOY.md                        # Hosting guide
└── package.json                     # Root scripts
```

---

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- MongoDB, either a local server or a free MongoDB Atlas cluster

### 1. Clone and install

```bash
git clone <your-repo-url> tutoria
cd tutoria
npm run install:all
```

### 2. Configure the backend

```bash
cd backend
cp .env.example .env
```

Fill in the values in `backend/.env`. See [Environment Variables](#environment-variables).

### 3. Seed the database

From the project root:

```bash
npm run seed
```

This creates 16 stylists, one admin account, and one demo customer.

### 4. Run the application

Open two terminals:

```bash
# Terminal 1: API on http://localhost:5000
npm run dev:backend

# Terminal 2: web app on http://localhost:5173
npm run dev:frontend
```

In development, Vite forwards `/api` requests to the backend, so no extra CORS setup is needed.

---

## Environment Variables

Create `backend/.env` from `backend/.env.example`.

| Variable | Required | Example | Description |
|---|---|---|---|
| `PORT` | No | `5000` | API port. Defaults to 5000. |
| `MONGO_URI` | Yes | `mongodb://localhost:27017/tutoria` | MongoDB connection string |
| `JWT_SECRET` | Yes | `a-long-random-string` | Secret used to sign tokens. Use a long random value. |
| `JWT_EXPIRE` | No | `30d` | Token lifetime |
| `FRONTEND_URL` | Yes | `http://localhost:5173` | Origin allowed by CORS |
| `NODE_ENV` | No | `development` | Set to `production` when deployed |

> **Never commit `.env` to version control.** It is listed in `.gitignore`. If a real `.env` has ever been shared, rotate its secrets.

---

## Available Scripts

**Root** (`package.json`)

| Script | Action |
|---|---|
| `npm run install:all` | Install backend and frontend dependencies |
| `npm run dev:backend` | Start the API with auto-restart (Nodemon) |
| `npm run start:backend` | Start the API without auto-restart |
| `npm run dev:frontend` | Start the Vite development server |
| `npm run seed` | Seed stylists and demo accounts |

**Frontend** (`frontend/`)

| Script | Action |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |

---

## Demo Accounts

Created by `npm run seed`. **Change these passwords before any public deployment.**

| Role | Email | Password |
|---|---|---|
| Admin | `admin@tutoria.in` | `admin123` |
| Customer | `meera@email.com` | `password123` |

Customers can also register through the website.

---

## API Reference

All routes are prefixed with `/api`. Protected routes require the header `Authorization: Bearer <token>`.

**Access levels:** *Public* needs no login · *Private* needs a valid token · *Admin* needs a token from an admin account.

### Auth

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/auth/register` | Public | Create an account. Body: `name`, `email`, `password`, `phone` (optional). Returns a token. |
| POST | `/auth/login` | Public | Log in. Body: `email`, `password`. Returns a token. |
| GET | `/auth/me` | Private | Return the current user |

### Stylists

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/stylists` | Public | List active stylists, sorted by name |
| GET | `/stylists/:id` | Public | Get one stylist |
| POST | `/stylists` | Admin | Create a stylist (API only, no admin screen) |
| PUT | `/stylists/:id` | Admin | Update a stylist (API only, no admin screen) |
| DELETE | `/stylists/:id` | Admin | Deactivate a stylist (soft delete, API only) |

### Bookings

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/bookings/slots?stylistId=&date=&duration=` | Public | Available time slots for a stylist on a date |
| POST | `/bookings` | Private | Create a booking |
| GET | `/bookings/my` | Private | The current user's bookings |
| PUT | `/bookings/:id/cancel` | Private | Cancel the user's own booking, at least 24 hours before the appointment |

### Admin

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/admin/bookings` | Admin | All bookings. Filters: `date`, `gender`, `status`, `stylist`. |
| PUT | `/admin/bookings/:id` | Admin | Edit date, time, status, stylist, or admin note |
| DELETE | `/admin/bookings/:id/cancel` | Admin | Cancel any booking. Body: `message` (optional). |
| POST | `/admin/notify` | Admin | Prepare a WhatsApp message link for a booking. Body: `bookingId`, `channel`, `message`. |
| GET | `/admin/stats` | Admin | Dashboard totals and top services |
| GET | `/admin/analytics` | Admin | Chart data for the Statistics page |

### Example: create a booking

```http
POST /api/bookings
Authorization: Bearer <token>
Content-Type: application/json

{
  "customerName": "Meera Sharma",
  "email": "meera@email.com",
  "phone": "9876543210",
  "age": 28,
  "gender": "female",
  "serviceId": "f1",
  "serviceName": "Hair Cut",
  "duration": 60,
  "price": 350,
  "stylistId": "<stylist-id>",
  "date": "2026-12-15",
  "timeSlot": "10:05",
  "payment": "Cash"
}
```

**Response:** `201 Created` with the saved booking. Errors use the format `{ "message": "..." }`.

---

## How Booking Works

1. **Service menu.** Services are defined in `frontend/src/utils/constants.js`. Each service has an `id`, `name`, `price`, and `duration` in minutes.
2. **Availability.** `GET /bookings/slots` returns the slots for one stylist on one date.
   - The stylist must work on that weekday.
   - Each slot lasts the service duration, followed by a break: 5 minutes for services up to 60 minutes, 10 minutes for 61 to 119 minutes, and 15 minutes for 120 minutes or longer.
   - A slot is marked as booked if it overlaps an existing booking that has not been cancelled, including that booking's break.
3. **Creation.** `POST /bookings` recalculates availability on the server and returns `409 Conflict` if the slot is no longer free.
4. **Cancellation.** Customers can cancel up to 24 hours before the appointment. Admins can cancel at any time. Cancelled bookings are kept in the database with status `cancelled`, and they no longer block their slot.
5. **Status.** An upcoming booking whose time has passed is marked as `completed` the next time the customer opens their bookings page.

---

## Payment

Tutoria currently accepts **cash on delivery only**. Customers pay at the salon when they arrive. The booking page shows this as "Cash (Pay at Salon)", and every booking is saved with `payment: "Cash"`.

No online payment gateway is integrated.

---

## Deployment

The application is designed for the following hosting setup:

- **Database:** MongoDB Atlas. Allow network access from the backend host and put the connection string in `MONGO_URI`.
- **Backend:** Render Web Service. Root directory `backend`, build command `npm install`, start command `node server.js`.
- **Frontend:** Vercel. Root directory `frontend`, framework preset Vite, output directory `dist`.

Full steps are in [DEPLOY.md](./DEPLOY.md). After deploying, set `FRONTEND_URL` on the backend to the Vercel address so CORS allows requests from the frontend.

Make sure the production build of the frontend points to the deployed backend URL and not to `localhost`.

---

## License

This project is for educational and portfolio use. Add a license file before publishing or reusing the code.
