# Car Dealership - Vehicle Marketplace

A full-stack, multi-role web application where car companies list vehicles and buyers purchase them online. Admins approve car companies before they can list cars, and buyers pay securely with Stripe and receive a PDF invoice.

**Live demo:** [add link] | **Demo video:** [add link]

## Screenshots

| Home / Listings | Car Details |
|---|---|
| ![Listings](screenshots/listings.png) | ![Details](screenshots/details.png) |

| Stripe Checkout | PDF Invoice |
|---|---|
| ![Checkout](screenshots/checkout.png) | ![Invoice](screenshots/invoice.png) |

| Admin Panel | Car Company Dashboard |
|---|---|
| ![Admin](screenshots/admin.png) | ![Company](screenshots/company.png) |

## Features

**Admin**
- Reviews and approves car company registrations
- Only approved companies can post vehicles

**Car Company**
- Registers and waits for admin approval
- Posts vehicles with details and photos

**Buyer**
- Browses available vehicles and views details
- Purchases a vehicle online using Stripe
- Receives a PDF invoice after payment

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Payments | Stripe API |
| Invoices | PDF generation ([library name]) |

## How It Works

1. A car company registers and the admin approves it.
2. The approved company posts vehicles with details and photos.
3. A buyer browses the listings and selects a vehicle.
4. The buyer pays through Stripe.
5. After payment, the app generates a PDF invoice.

## Project Structure

```
car-dealership/
├── frontend/      # Angular app
├── backend/       # Node.js + Express REST API
├── database/      # MySQL schema / SQL script
└── screenshots/
```

(Update the folder names to match your repository.)

## Getting Started

### Prerequisites
- Node.js 18 or later
- Angular CLI (`npm install -g @angular/cli`)
- MySQL 8 or later
- A Stripe account (test mode keys are enough)

### 1. Clone the repository
```bash
git clone https://github.com/vivek-creator/Car-Dealership.git
cd Car-Dealership
```

### 2. Set up the database
```bash
mysql -u root -p
CREATE DATABASE car_dealership;
```
Then import the schema:
```bash
mysql -u root -p car_dealership < database/schema.sql
```

### 3. Configure the backend
Create a `.env` file inside `backend/`:
```
PORT=3000
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=car_dealership
STRIPE_SECRET_KEY=your_stripe_test_secret_key
```
Then install and start:
```bash
cd backend
npm install
npm start
```

### 4. Run the frontend
```bash
cd frontend
npm install
ng serve
```
Open http://localhost:4200 in your browser.

## Testing Payments

Use Stripe's test mode with the test card `4242 4242 4242 4242`, any future expiry date and any CVC.

## Security Notes

- Never commit `.env` files or real keys. `.env` is listed in `.gitignore`.
- Use Stripe test keys for development.

## What I Learned

- Designing a relational schema in MySQL for users, companies, vehicles and orders
- Building role-based flows for admins, companies and buyers
- Integrating Stripe payments and generating PDF invoices
- Building REST APIs with Node.js and Express and connecting them to an Angular frontend

## Future Improvements

- Deploy the app online
- Add search and filters (brand, price, fuel type)
- Add automated tests and a CI pipeline

## Author

**Vivek Tripathi** - Java Full-Stack Developer
GitHub: [vivek-creator](https://github.com/vivek-creator) | Email: tripathivivek898@gmail.com
