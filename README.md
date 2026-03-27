# Forever Full Stack

Full-stack e-commerce project with three apps:
- `frontend`: customer storefront (React + Vite + Tailwind)
- `admin`: admin dashboard (React + Vite + Tailwind)
- `backend`: REST API (Node.js + Express + MongoDB)

## Project Structure

```text
forever-full-stack/
  frontend/   # customer site
  admin/      # admin panel
  backend/    # API server
```

## Tech Stack

- Frontend/Admin: React 18, React Router, Axios, Tailwind CSS, Vite
- Backend: Node.js, Express, MongoDB (Mongoose), JWT, Cloudinary, Stripe, Razorpay

## Prerequisites

- Node.js 18+
- npm
- MongoDB Atlas (or local MongoDB)
- Cloudinary account (for product images)
- Stripe and/or Razorpay account (for payments)

## Environment Variables

Create these files:
- `backend/.env`
- `frontend/.env`
- `admin/.env`

### backend/.env

```env
PORT=4000
MONGODB_URI=<your_mongodb_connection_string_without_db_name>
JWT_SECRET=<your_jwt_secret>
ADMIN_EMAIL=<admin_login_email>
ADMIN_PASSWORD=<admin_login_password>

CLOUDINARY_NAME=<cloudinary_cloud_name>
CLOUDINARY_API_KEY=<cloudinary_api_key>
CLOUDINARY_SECRET_KEY=<cloudinary_secret_key>

STRIPE_SECRET_KEY=<stripe_secret_key>
RAZORPAY_KEY_ID=<razorpay_key_id>
RAZORPAY_KEY_SECRET=<razorpay_key_secret>
```

Note: The backend appends `/e-commerce` internally when connecting to MongoDB.

### frontend/.env

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=<razorpay_key_id>
```

### admin/.env

```env
VITE_BACKEND_URL=http://localhost:4000
```

## Install Dependencies

Run once in each app:

```bash
cd backend
npm install

cd ../frontend
npm install

cd ../admin
npm install
```

## Run Locally

Use three terminals:

### Terminal 1 (Backend)

```bash
cd backend
npm start
```

### Terminal 2 (Frontend)

```bash
cd frontend
npm run dev
```

### Terminal 3 (Admin)

```bash
cd admin
npm run dev
```

Default local URLs:
- API: `http://localhost:4000`
- Frontend: Vite dev server output (usually `http://localhost:5173`)
- Admin: Vite dev server output (usually next available port)

## Available Scripts

### backend
- `npm start` - Start backend server
- `npm run server` - Start backend with nodemon

### frontend/admin
- `npm run dev` - Start Vite dev server
- `npm run build` - Build production bundle
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## API Summary

Main backend route groups:
- `/api/user`
- `/api/product`
- `/api/cart`
- `/api/order`

## Deployment Notes

- Set all env variables in your hosting platform.
- Keep `VITE_BACKEND_URL` pointed to your deployed backend URL.
- Do not commit secrets.

## License

This project is for learning and portfolio purposes.
