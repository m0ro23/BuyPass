<p align="center">
  <img src="BuyPass_Logo.png" alt="BuyPass Logo" width="200"/>
</p>

# BuyPass

---

## Overview

BuyPass is a full-stack e-commerce web application that covers the core shopping experience product browsing, cart management, coupon handling, and user authentication. The project was developed as part of a web application penetration testing assessment, with findings documented across both the frontend and backend layers.

---

## Project Structure

```
buypass1/
├── buypass_react_github/       # React frontend — Vite + Tailwind CSS
└── buypass-node js/            # Node.js backend — Express + MongoDB
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React v19, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT (jsonwebtoken), bcryptjs |
| Email | Nodemailer |
| Config | dotenv, CORS |

---

## Application Features

: User registration and login with JWT-based session management
: Product catalog with category filtering and new arrivals section
: Product detail pages with user comment and rating system
: Shopping cart with coupon application and checkout flow
: Order tracking dashboard
: Password reset via email token
: User coupon management page
: Auto-seeding of products and coupons on first load

---

## Getting Started

### Prerequisites

: Node.js v18+
: MongoDB running locally at `mongodb://localhost:27017`, or a configured MongoDB Atlas connection string

---

### Backend Setup

```bash
cd "buypass-node js"
npm install
npm run dev
```

The API server will start at `http://localhost:5000`.

Create a `.env` file in the backend root directory:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/buypass
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
CLIENT_URL=http://localhost:5173
```

#### Seed the Database

```
POST http://localhost:5000/api/products/seed
POST http://localhost:5000/api/coupons/seed
```

The frontend will attempt to trigger these automatically on first load if the collections are empty.

---

### Frontend Setup

```bash
cd buypass_react_github
npm install
npm run dev
```

The client application will run at `http://localhost:5173`.

---

## Security Assessment Findings

The following vulnerabilities were identified during the penetration testing phase of this project.

### 1. Server-Side Template Injection (SSTI) : Remote Code Execution

**Location:** `commentController.js`

The comment submission handler processes user input through a custom template engine, evaluating Jinja2/Twig-style expressions using `new Function()` and EJS tags via `ejs.render()`. This allows crafted payloads submitted through the comment field to achieve arbitrary remote code execution on the server.

---

### 2. Stored Cross-Site Scripting (XSS)

**Location:** `CommentsSection.jsx`, `commentController.js`

User comments are stored in MongoDB without sanitization and rendered directly as raw HTML in the DOM. A malicious comment executes in the browser of every user who visits the affected product page.

---

### 3. Open Redirect + DOM-Based XSS

**Location:** `App.jsx`, `/redirect` endpoint

The frontend reads the `redirect_url` query parameter on page load and routes it through an `eval()` call, enabling DOM-based XSS via `javascript:` URIs. The backend also exposes a redirect endpoint that accepts arbitrary destination URLs with no allowlist validation, making it usable in phishing attacks.

---

### 4. Password Reset Token Reuse

**Location:** `resetPasswordController.js`

After a successful password reset, the token and its expiry timestamp remain stored in the database without being invalidated. The actual server-side expiration window is 24 hours, while the UI presents it as 15 minutes. An intercepted token can be replayed repeatedly until the window closes.

---

### 5. Business Logic Coupon Stacking Abuse

**Location:** `CartPage.jsx`, `/api/coupons/validate`

The coupon validation endpoint applies no per-user limits, no stacking restrictions, and no expiration enforcement. Multiple discount codes can be applied to a single order simultaneously, reducing the total to $0.00 and allowing checkout to complete without payment.

---

## API Reference

### Authentication

| Endpoint | Method | Access | Description |
|---|---|---|---|
| `/api/auth/register` | POST | Public | Register a new user account |
| `/api/auth/login` | POST | Public | Authenticate and receive JWT |
| `/api/auth/me` | GET | Private | Get current authenticated user |
| `/api/auth/forgot-password` | POST | Public | Initiate email password reset |
| `/api/auth/reset-password/:token` | PUT | Public | Reset password using token |

### Products

| Endpoint | Method | Access | Description |
|---|---|---|---|
| `/api/products` | GET | Public | List all products |
| `/api/products/new-arrivals` | GET | Public | Get new arrival products |
| `/api/products/categories` | GET | Public | Get all product categories |
| `/api/products/:id` | GET | Public | Get single product by ID |
| `/api/products/seed` | POST | Public | Seed product catalog |

### Cart

| Endpoint | Method | Access | Description |
|---|---|---|---|
| `/api/cart` | GET | Private | Get current user's cart |
| `/api/cart` | POST | Private | Add item to cart |
| `/api/cart/:id` | PUT | Private | Update item quantity |
| `/api/cart/:id` | DELETE | Private | Remove item from cart |

### Comments

| Endpoint | Method | Access | Description |
|---|---|---|---|
| `/api/comments/:productId` | GET | Public | Get comments for a product |
| `/api/comments/:productId` | POST | Public | Post a comment |
| `/api/comments/:commentId` | DELETE | Private | Delete a comment |

### Coupons

| Endpoint | Method | Access | Description |
|---|---|---|---|
| `/api/coupons/validate` | POST | Public | Validate a coupon code |
| `/api/coupons/seed` | POST | Public | Seed default coupons |
| `/api/coupons/my-coupons` | GET | Private | Get user's active coupons |

### Redirects

| Endpoint | Method | Access | Description |
|---|---|---|---|
| `/redirect` | GET | Public | Redirect endpoint |

---

## Vulnerability Summary

| # | Vulnerability | Location | Impact |
|---|---|---|---|
| 1 | Server-Side Template Injection | `commentController.js` | Remote Code Execution |
| 2 | Stored XSS | `CommentsSection.jsx` | Session Hijacking |
| 3 | Open Redirect + DOM XSS | `App.jsx`, `/redirect` | Phishing, Cookie Theft |
| 4 | Password Reset Token Reuse | `resetPasswordController.js` | Account Takeover |
| 5 | Coupon Business Logic Abuse | `CartPage.jsx` | Revenue Loss |
| 6 | No Rate Limiting on Login Form | `/api/auth/login` | Brute Force leading to Account Takeover |
| 7 | No Rate Limiting on Password Reset | `/api/auth/forgot-password` | Account Enumeration, Email Bombing |
