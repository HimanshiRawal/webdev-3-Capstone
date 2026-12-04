# WebDev 3 Capstone — Haven Hotel Management System

A full-stack Hotel Management & Room Reservation Web Application built with **Node.js, Express, MongoDB (via Mongoose), HTML5, CSS3, and JavaScript**.

**Author:** [Himanshi Rawal](https://github.com/HimanshiRawal)  
**Repository:** [HimanshiRawal/webdev-3-Capstone](https://github.com/HimanshiRawal/webdev-3-Capstone)  
**Live Demo (GitHub Pages):** [https://himanshirawal.github.io/webdev-3-Capstone/](https://himanshirawal.github.io/webdev-3-Capstone/)

---

## 🌟 Haven Hotel Management System Overview

Haven Hotel is an end-to-end hotel operations and reservation platform featuring both a customer-facing booking portal and a protected administrative management dashboard.

### 🛎️ Customer Website & Guest Portal
- **Guest Authentication**: Sign in and registration with password hashing (`bcryptjs`) at `/auth` (`auth.html`).
- **Suite Showcase**: Real-time room viewing across Standard Non-AC, Standard AC, Deluxe AC, and Family Room categories.
- **Date-Wise Availability**: Dynamic check-in and check-out date filtering with automated double-booking prevention.
- **Direct Reservation**: Instant booking workflow with guest contact details.
- **Simulated Payment Gateway**: Dynamic UPI QR code generation, Credit/Debit card validation, and Cash on Arrival options.
- **Reservation Lookup**: Lookup, verify, and cancel active bookings using Reservation ID and registered email.

### 🛡️ Protected Administrative Dashboard
- **Role-Based Access**: Session-backed admin authentication with timing-safe verification.
- **Live Statistics Overview**: Real-time counter of total rooms, registered guests, active reservations, and pending payments.
- **Reservation Management**: Update booking statuses (`Confirmed`, `Checked In`, `Checked Out`, `Cancelled`).
- **Room Management**: Add rooms, update pricing, and toggle maintenance states (`Available`, `Maintenance`, `Unavailable`).
- **Service Catalog**: Manage amenities and pricing (Room Service, Laundry, Airport Transfer, Travel Assistance).
- **Payment Auditing**: Track transaction records, methods, and update settlement status.

---

## 📂 Repository Structure

```text
webdev-3-Capstone/
├── Haven_Hotel_Complete_Project/   # Complete full-stack web application
│   ├── admin/                      # Admin dashboard frontend (HTML/CSS/JS)
│   ├── config/                     # Database connection configuration
│   ├── database/                   # MongoDB seeding script & SQL schema reference
│   ├── models/                     # Mongoose data schemas (Room, Guest, Reservation, etc.)
│   ├── public/                     # Customer portal frontend (Booking, Auth, Payment)
│   ├── test/                       # Automated test suite
│   ├── .env.example                # Environment variables template
│   ├── package.json                # Project dependencies & scripts
│   ├── README.md                   # Application-specific documentation
│   └── server.js                   # Express server & REST API endpoints
├── .github/workflows/              # GitHub Pages CI/CD deployment workflow
├── index.html                      # Live static storefront entry point
├── admin-login.html                # Admin portal login entry point
├── admin.html                      # Admin dashboard entry point
├── auth.html                       # Guest & staff authentication entry point
├── payment.html                    # Payment checkout entry point
├── START_HAVEN_HOTEL.bat           # 1-click Windows local server launcher
├── .gitignore                      # Git ignore rules
├── .nojekyll                       # Disables Jekyll on GitHub Pages
├── package.json                    # Root workspace package runner
└── README.md                       # Project documentation
```

---

## 🍃 Database Architecture (MongoDB Schemas)

1. **Room (`rooms`)**: `room_id`, `room_number`, `room_type`, `price_per_night`, `capacity`, `room_status`
2. **Guest (`guests`)**: `guest_id`, `full_name`, `email` (unique index), `phone`, `password_hash`
3. **Reservation (`reservations`)**: `reservation_id`, `guest_id`, `room_id`, `check_in`, `check_out`, `booking_date`, `booking_status`
4. **Payment (`payments`)**: `payment_id`, `reservation_id`, `amount`, `payment_method`, `payment_status`, `payment_date`
5. **Service (`services`)**: `service_id`, `service_name`, `description`, `service_price`
6. **Counter (`counters`)**: Atomic sequence counters for human-readable numeric identifiers.

---

## 🚀 Quickstart Guide (Local Full-Stack)

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)
- [MongoDB](https://www.mongodb.com/) (Local Community Server or MongoDB Atlas URI)

### 1. Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/HimanshiRawal/webdev-3-Capstone.git
cd webdev-3-Capstone/Haven_Hotel_Complete_Project
npm install
```

### 2. Environment Setup
Create a `.env` file inside `Haven_Hotel_Complete_Project/` (reference `.env.example`):
```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/HotelManagement
SESSION_SECRET=haven-hotel-secret-key-production
ADMIN_USERNAME=admin
ADMIN_PASSWORD=ChangeThisPassword123!
```

### 3. Database Seeding (Optional)
The server auto-seeds initial rooms and services upon first boot. You can also seed manually:
```bash
npm run seed
```

### 4. Running the Application
Start the server:
```bash
npm start
```
Or double-click `START_HAVEN_HOTEL.bat` on Windows.

---

## 🔗 Portals & Default Credentials

| Portal | Local URL | Live GitHub Pages URL | Credentials |
| :--- | :--- | :--- | :--- |
| **Customer Booking** | `http://localhost:3000/` | `https://himanshirawal.github.io/webdev-3-Capstone/` | Public Access |
| **Guest Login** | `http://localhost:3000/auth` | `https://himanshirawal.github.io/webdev-3-Capstone/auth.html` | **Email:** `guest@havenhotel.in`<br>**Password:** `Guest1234!` |
| **Admin Login** | `http://localhost:3000/admin-login` | `https://himanshirawal.github.io/webdev-3-Capstone/admin-login.html` | **Username:** `admin`<br>**Password:** `ChangeThisPassword123!` |
| **Admin Dashboard** | `http://localhost:3000/admin` | `https://himanshirawal.github.io/webdev-3-Capstone/admin.html` | Requires Admin Login |
