
# Universal Booking — Fullstack Demo (Production-like)

## What's included
- backend/ (Express) — serves API & can serve frontend production build from backend/public
- frontend/ (React + Vite) — development server and production build

## Run locally (development)
1. Start backend:
   ```
   cd backend
   npm install
   npm start
   ```
2. Start frontend in another terminal:
   ```
   cd frontend
   npm install
   npm run dev
   ```
Frontend runs at http://localhost:5173 and calls backend at http://localhost:4000

## Production build (serve from backend)
1. Build frontend:
   ```
   cd frontend
   npm install
   npm run build
   ```
   Copy frontend/dist content into backend/public (or run the script to do that).
2. Start backend:
   ```
   cd backend
   npm start
   ```
   Backend will serve static files from /public and APIs.

## Notes
- This is a demo. Security, auth tokens, validation, and payment integrations are mocked/simplified.
