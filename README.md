# BKS & Co EarthMovers

Full-stack MERN starter with React (Vite) frontend and Express + MongoDB backend.

## Project Structure

- `client` - React + Vite frontend
- `server` - Express + Mongoose backend
- `docker-compose.yml` - One-command local orchestration

## Prerequisites

- Node.js 20+
- npm 10+
- Docker Desktop (optional, recommended)

## Environment Setup

### Server

Copy `server/.env.example` to `server/.env` and update values as needed.

### Client

Copy `client/.env.example` to `client/.env` and update values as needed.

## Run Locally (without Docker)

1. Install dependencies

```bash
npm install
npm install --prefix server
npm install --prefix client
```

2. Start both apps

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:5000
- Health check: http://localhost:5000/api/health

## Run with Docker (recommended)

```bash
npm run docker:up
```

This starts:
- MongoDB on port 27017
- Express API on port 5000
- React app on port 5173

Stop containers:

```bash
npm run docker:down
```

Stop and remove volumes:

```bash
npm run docker:down:volumes
```

## Installed Core Dependencies

### Backend

- express
- mongoose
- cors
- dotenv
- jsonwebtoken
- bcryptjs
- multer
- socket.io
- nodemailer

### Frontend

- react-router-dom
- axios
- tailwindcss
- framer-motion
- react-icons
- recharts

## API Endpoints

### Public

- `GET /api/health` - Service health and DB connection state

### Auth

- `POST /api/auth/register` - Create user and return JWT
- `POST /api/auth/login` - Login and return JWT
- `GET /api/auth/me` - Get current user (Bearer token required)
- `GET /api/auth/login-history` - Get recent login attempts for current user
- `POST /api/auth/forgot-password` - Send password reset email link
- `POST /api/auth/reset-password/:token` - Reset password using token
- `PATCH /api/auth/approve/:userId` - Admin-only approval/rejection for high-privilege roles

### Protected Dashboard

- `GET /api/dashboard/summary` - Example protected dashboard payload
- `GET /api/dashboard/admin` - Admin only
- `GET /api/dashboard/manager` - Manager or Admin
- `GET /api/dashboard/operator` - Operator, Manager, or Admin
- `GET /api/dashboard/accountant` - Accountant or Admin

If MongoDB is unavailable, auth and protected endpoints return `503` with a clear message.

## Authentication Rules

- Role options: `admin`, `manager`, `operator`, `accountant`
- `operator` is auto-approved at signup
- `admin`, `manager`, and `accountant` require approval before login
- Login returns JWT plus user role for role-based frontend redirection
- Login attempts are stored in each user record as login history

## Frontend Auth UX

- Animated Login and Signup pages with floating inputs and validation
- Forgot Password and Reset Password pages
- Role-based redirect after login:
	- `admin` -> `/dashboard/admin`
	- `manager` -> `/dashboard/manager`
	- `operator` -> `/dashboard/operator`
	- `accountant` -> `/dashboard/accountant`
