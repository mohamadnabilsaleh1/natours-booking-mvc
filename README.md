# natours-booking-mvc

A complete **RESTful API** built with **Node.js, Express, MongoDB, and Stripe** for managing tours, bookings, payments, reviews, and authentication.  
This project demonstrates **production-ready best practices** such as API versioning, JWT authentication, secure password handling, and MVC architecture.

---

## 🚀 Features

- **User Authentication & Authorization**
  - Signup, Login, Logout with JWT
  - Role-based access (`user`, `guide`, `lead-guide`, `admin`)
  - Secure password reset via email
  - Update user profile, upload profile photo

- **Tour Management**
  - CRUD operations for tours
  - Image upload & processing
  - Advanced filtering, sorting, and pagination
  - Geospatial queries (find tours within radius)

- **Booking Management**
  - Book tours with **Stripe Checkout**
  - Manage bookings (CRUD)
  - Restrict access for admins & guides

- **Review Management**
  - Users can add reviews and ratings for tours
  - CRUD operations for reviews

- **Secure Payments**
  - Integrated with **Stripe**
  - Testable with sandbox keys

- **Email Notifications**
  - Mailtrap for dev
  - SendGrid for production

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express
- **Database:** MongoDB (Mongoose)
- **Authentication:** JWT, Cookies
- **Payments:** Stripe
- **Email:** Mailtrap (dev), SendGrid (prod)
- **Deployment Ready:** Environment variables, production configs

---

## 📂 Project Structure


project-root/
│── controllers/ # Route handlers (business logic)
│── models/ # Mongoose models
│── routes/ # Express route definitions
│── utils/ # Helper functions (email, error handling)
│── public/ # Static assets
│── views/ # 
Pug templates (if using SSR)
│── app.js # Main Express app
│── server.js # Entry point
│── config.env # Environment variables


---

## ⚙️ Installation


1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/tour-booking-api.git
   cd tour-booking-api


Install dependencies:

npm install


Setup environment variables (config.env):

NODE_ENV=development
PORT=3000

DATABASE=<your-mongodb-uri>
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=<your-db-password>

JWT_SECRET=<your-secret>
JWT_EXPIRES_IN=90d
JWT_COOKIE_EXPIRES_IN=90

EMAIL_USERNAME=<mailtrap-username>
EMAIL_PASSWORD=<mailtrap-password>
EMAIL_HOST=smtp.mailtrap.io
EMAIL_PORT=25
EMAIL_FROM=hello@example.com

SENDGRID_USERNAME=apikey
SENDGRID_PASSWORD=<your-sendgrid-api-key>

STRIPE_SECRET_KEY=<your-stripe-secret>


Run the app:

npm run dev

📖 API Documentation
Authentication

POST /api/v1/users/signup → Create account

POST /api/v1/users/login → Login

POST /api/v1/users/forgotPassword → Reset password

PATCH /api/v1/users/resetPassword/:token → Set new password

Tours

GET /api/v1/tours → Get all tours

POST /api/v1/tours → Create new tour (admin/guide only)

GET /api/v1/tours/:id → Get tour details

Bookings

GET /api/v1/bookings → Get all bookings (admin/guide)

POST /api/v1/bookings/checkout-session/:tourId → Create Stripe checkout

Reviews

POST /api/v1/tours/:tourId/reviews → Create review

GET /api/v1/reviews → Get all reviews

💳 Payments with Stripe

Use the following test card numbers:

4242 4242 4242 4242 → Success

4000 0000 0000 9995 → Declined