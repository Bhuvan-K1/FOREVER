# FOREVER MERN E-Commerce Project

FOREVER is a full-stack clothing e-commerce project built with React, Express, MongoDB, and Node.js. It has three separate parts:

- A customer-facing storefront
- An admin panel for managing products and orders
- A backend API that connects the two parts to MongoDB and external payment and image services

This project is a learning and portfolio project. It is not claimed to be production-ready.

## About the Project

The storefront lets a customer browse clothing products, filter and sort them, add selected sizes to a cart, create an account, log in, place orders, and view order history.

The admin panel lets an admin log in, add products with images, view and remove products, view customer orders, and change order status.

The backend stores users, products, and orders in MongoDB. It also handles login tokens, cart data, product image uploads, and three order payment choices:

- Cash on Delivery
- Stripe Checkout
- Razorpay Checkout

## Main Features

### Customer Storefront

- Browse the home page, collection, about, and contact pages
- View latest products and bestseller products
- Search products on the collection page
- Filter products by category and subcategory
- Sort products by price
- Open a product page and select a size
- Add products to a cart
- Increase, decrease, or remove cart quantities
- Save cart data for a logged-in customer
- Register and log in with email and password
- Enter delivery details
- Place an order with:
  - Cash on Delivery
  - Stripe
  - Razorpay
- View order history and order status

### Admin Panel

- Log in with admin email and password from backend environment variables
- Add a product with:
  - Name
  - Description
  - Price
  - Category
  - Subcategory
  - Available sizes
  - Bestseller choice
  - Up to four images
- View all products
- Remove a product
- View all customer orders
- Change order status to:
  - Order Placed
  - Packing
  - Shipped
  - Out for delivery
  - Delivered

### Backend API

- Register and log in customers
- Create JWT login tokens
- Protect customer cart and order routes with a token
- Protect admin product and order routes with a token
- Store and read product, user, and order data
- Upload product images to Cloudinary
- Create Stripe Checkout sessions
- Create and verify Razorpay orders
- Update payment status and clear the customer cart after successful payment

## Technologies Used

### Frontend and Admin

- React 19
- React DOM 19
- Vite 8
- React Router DOM 7
- Tailwind CSS 4 with the Tailwind Vite plugin
- Axios
- React Toastify
- Oxlint

### Backend

- Node.js
- Express 5
- MongoDB
- Mongoose 9
- JSON Web Token (`jsonwebtoken`)
- `bcryptjs` for password hashing
- `validator` for email validation
- Multer for uploaded files
- Cloudinary
- Stripe
- Razorpay
- CORS
- dotenv
- Nodemon

## Project Structure

The repository has three main folders. There is no root `package.json`, so each folder must be installed and run separately.

```text
FOREVER/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── admin/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── config/
│   │   ├── cloudinary.js
│   │   └── mongodb.js
│   ├── controllers/
│   │   ├── cartController.js
│   │   ├── orderController.js
│   │   ├── productController.js
│   │   └── userController.js
│   ├── middleware/
│   │   ├── adminAuth.js
│   │   ├── auth.js
│   │   └── multer.js
│   ├── models/
│   │   ├── orderModel.js
│   │   ├── productModel.js
│   │   └── userModel.js
│   ├── routes/
│   │   ├── cartRoute.js
│   │   ├── orderRoute.js
│   │   ├── productRoute.js
│   │   └── userRoute.js
│   ├── .env
│   ├── package.json
│   └── server.js
├── .gitignore
└── README.md
```

## How the Application Works

1. The frontend and admin apps run in the browser.
2. They send HTTP requests to the backend API.
3. The backend reads and writes data in MongoDB.
4. The frontend uses `VITE_BACKEND_URL` to find the backend.
5. The admin app uses the same backend URL value.
6. A customer receives a JWT token after registration or login.
7. The frontend stores that token in browser `localStorage`.
8. The frontend sends the token in the `token` request header for protected cart and order routes.
9. The admin panel stores its admin token in browser `localStorage`.
10. The backend checks the token for protected routes.

### Customer Flow

The customer opens the storefront, loads products from the backend, and can browse, search, filter, and sort them. When a product is selected, the customer chooses a size and adds it to the cart.

For a logged-in customer, cart changes are also stored in the user document in MongoDB. The customer enters delivery details and chooses COD, Stripe, or Razorpay.

For Stripe, the backend creates a Stripe Checkout session and sends the customer to the returned checkout URL. After returning to the storefront, the frontend calls the backend verification route.

For Razorpay, the backend creates a Razorpay order. The frontend opens the Razorpay checkout window and sends the payment response to the backend verification route.

### Admin Flow

The admin logs in through the admin panel. The backend compares the entered email and password with `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

The admin can upload product images. Multer receives the files, and the backend uploads them to Cloudinary. Cloudinary image URLs are saved in the product document.

The admin can view all orders and change the order status.

## Database Information

The project uses MongoDB with Mongoose.

The backend connects with:

```text
MONGODB_URI + "/e-commerce"
```

The code adds `/e-commerce` to the `MONGODB_URI` value. You should configure `MONGODB_URI` as the base MongoDB connection string, without adding `/e-commerce` yourself.

The database has three main Mongoose models:

### User

- Name
- Email
- Hashed password
- Cart data

### Product

- Name
- Description
- Price
- Product images
- Category
- Subcategory
- Available sizes
- Bestseller flag
- Date

### Order

- User ID
- Ordered items
- Delivery address
- Total amount
- Order status
- Payment method
- Payment status
- Date

The exact MongoDB server, database access, and network settings are not included in this repository. You must provide your own MongoDB connection details.

## External Services

### Cloudinary

The backend uses Cloudinary to upload product images.

The backend requires:

- `CLOUDINARY_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_SECRET_KEY`

The admin panel sends up to four image files. The backend uploads each file and stores the returned secure image URL in MongoDB.

### Stripe

The backend uses Stripe Checkout for online card payments.

The backend requires:

- `STRIPE_SECRET_KEY`

The backend creates a Stripe Checkout session with a success URL and a cancel URL based on the storefront origin. The storefront then calls the Stripe verification route when the customer returns.

### Razorpay

The backend creates Razorpay orders. The frontend opens the Razorpay checkout window.

The backend requires:

- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`

The frontend requires:

- `VITE_RAZORPAY_KEY_ID`

The frontend loads the Razorpay checkout script from `https://checkout.razorpay.com/v1/checkout.js` in `frontend/index.html`.

You must create and configure your own external service accounts. This README does not include or verify any account credentials.

## Installation and Setup Instructions

### Requirements

You need:

- Node.js with npm
- A MongoDB connection string
- A Cloudinary account for product image uploads
- A Stripe account if you want to use Stripe payments
- A Razorpay account if you want to use Razorpay payments

The repository does not specify an exact Node.js version. The exact supported Node.js version is not verified here.

### 1. Download the Project

Clone the repository or download it as a ZIP file.

```bash
git clone <your-repository-url>
cd FOREVER
```

### 2. Install Packages

Install packages in each app folder:

```bash
cd frontend
npm install

cd ../admin
npm install

cd ../backend
npm install
```

The repository includes `package-lock.json` files, so `npm ci` can also be used if you want a clean install from the lock files.

### 3. Configure Environment Variables

Create or update the `.env` files in the `frontend`, `admin`, and `backend` folders.

Do not commit real secrets or API keys.

## Environment Variables Required

### Backend: `backend/.env`

```env
PORT=
MONGODB_URI=
JWT_SECRET=
ADMIN_EMAIL=
ADMIN_PASSWORD=
CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_SECRET_KEY=
STRIPE_SECRET_KEY=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
```

Variable meanings:

- `PORT`: Optional backend port. The code uses `4000` when this value is not set.
- `MONGODB_URI`: Base MongoDB connection string. The code adds `/e-commerce`.
- `JWT_SECRET`: Secret used to create and verify JWT tokens.
- `ADMIN_EMAIL`: Email accepted by the admin login.
- `ADMIN_PASSWORD`: Password accepted by the admin login.
- `CLOUDINARY_NAME`: Cloudinary cloud name.
- `CLOUDINARY_API_KEY`: Cloudinary API key.
- `CLOUDINARY_SECRET_KEY`: Cloudinary API secret.
- `STRIPE_SECRET_KEY`: Stripe secret key used by the backend.
- `RAZORPAY_KEY_ID`: Razorpay key ID used by the backend.
- `RAZORPAY_KEY_SECRET`: Razorpay key secret used by the backend.

The code requires the MongoDB, JWT, admin, and Cloudinary values for the related features. Stripe and Razorpay values are needed only for their payment methods.

### Customer Frontend: `frontend/.env`

```env
VITE_BACKEND_URL=
VITE_RAZORPAY_KEY_ID=
```

- `VITE_BACKEND_URL`: Complete backend base URL, for example a local URL such as `http://localhost:4000`.
- `VITE_RAZORPAY_KEY_ID`: Razorpay key ID used by the frontend checkout window.

The frontend needs `VITE_BACKEND_URL` to load products and call backend APIs. `VITE_RAZORPAY_KEY_ID` is needed for Razorpay checkout.

### Admin Panel: `admin/.env`

```env
VITE_BACKEND_URL=
```

- `VITE_BACKEND_URL`: Complete backend base URL, such as `http://localhost:4000`.

The frontend and admin use Vite environment variables. Restart their dev servers after changing `.env` files.

## How to Run the Frontend, Admin Panel, and Backend

Open three terminals. Make sure each terminal is in the correct folder.

### Terminal 1: Backend

```bash
cd backend
npm run server
```

This runs `nodemon server.js` and restarts the backend when backend files change.

For a normal Node.js start without Nodemon:

```bash
npm start
```

The backend uses port `4000` when `PORT` is not set.

### Terminal 2: Customer Frontend

```bash
cd frontend
npm run dev
```

The frontend Vite config uses port `5173`.

Open:

```text
http://localhost:5173
```

### Terminal 3: Admin Panel

```bash
cd admin
npm run dev
```

The admin Vite config uses port `5174`.

Open:

```text
http://localhost:5174
```

Use the `ADMIN_EMAIL` and `ADMIN_PASSWORD` values from `backend/.env` to log in to the admin panel.

### Build Commands

The frontend and admin have the same build commands:

```bash
npm run build
npm run preview
```

They also have:

```bash
npm run lint
```

The backend does not have a build or lint script.



## License

The backend `package.json` lists the ISC license. No separate root license file is present in the repository.
