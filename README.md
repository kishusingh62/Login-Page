# Login-Page
well structured Login page with MERN stack structure to be used directly in any kind of project

## Full Stack Auth (React + Express + MongoDB)

Simple email/password authentication with a React frontend, Express API, and MongoDB persistence. Users can sign up, log in, receive a JWT, and the client stores the token in `localStorage`.

### Features
- Email/password signup with hashed passwords (bcrypt)
- Login returns a JWT; stored on the client in `localStorage`
- Duplicate-email protection with clear 409 response
- CORS enabled so the Vite dev server can call the API
- Basic client-side routing (`/login`, `/signup`) via React Router

### Tech Stack
- Frontend: React 19, React Router 7, Vite
- Backend: Node.js, Express 5, Mongoose 9, bcryptjs, jsonwebtoken, cors, dotenv
- Database: MongoDB (local or Atlas)

### Project Structure
```
backend/
	server.js           # Express app, Mongo connection, CORS, auth routes
	routes/authRoutes.js # /signup and /login handlers with bcrypt + JWT
	models/User.js      # User schema: email (unique), password (hashed)
frontend/
	src/
		App.jsx           # Routes and nav
		pages/Login.jsx   # Login form, stores JWT on success
		pages/Signup.jsx  # Signup form with error handling
```

### Prerequisites
- Node.js 18+ recommended
- MongoDB running (local or remote URI)

### Backend Setup
1) Copy `.env` in `backend/` with:
```
MONGO_URI=mongodb://localhost:27017/your-db
PORT=5000
```
The JWT secret is currently hardcoded as `secretkey` in `routes/authRoutes.js`; change it there (and restart) for real use.

2) Install and start:
```
cd backend
npm install
npm start
```

### Frontend Setup
```
cd frontend
npm install
npm run dev
```
By default Vite runs on http://localhost:5173 and talks to the API at http://localhost:5000.

### API Endpoints (JSON)
- POST `/api/auth/signup`
	- Body: `{ "email": "user@example.com", "password": "secret" }`
	- 201: `{ message: "User created" }`
	- 409: `{ error: "Email already exists" }`

- POST `/api/auth/login`
	- Body: `{ "email": "user@example.com", "password": "secret" }`
	- 200: `{ token: "<jwt>" }`
	- 400: `{ error: "User not found" }` or `{ error: "Invalid password" }`

### Frontend Behavior
- Successful login stores the JWT in `localStorage` under `token`.
- Error states are shown inline below the form on failures.

### Troubleshooting
- CORS issues: ensure backend is running with `cors()` enabled (already configured in `server.js`).
- Mongo errors: verify `MONGO_URI` and that Mongo is reachable; duplicate emails return 409.
- Port conflicts: change `PORT` in `.env` for backend or `--port` for Vite if needed.

