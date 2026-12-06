# Web Scraper – MERN Application
MongoDB + Express.js + React.js + Node.js. Features: register/login (JWT), scrape a URL (Axios + Cheerio),
store in MongoDB (database `webscraper`, collection `scraped_data`), view and delete records.

## Run locally
Requirements: Node.js 18+, MongoDB running locally (or an Atlas URI).

Backend:
    cd backend
    npm install
    # edit .env if needed (default: mongodb://localhost:27017/webscraper)
    npm run dev          # http://localhost:5000

Frontend (new terminal):
    cd frontend
    npm install
    npm run dev          # http://localhost:5173

## API
POST /api/auth/register   { name, email, password }
POST /api/auth/login      { email, password } -> { token, user }
POST /api/scrape          { url }            (Bearer token)
GET  /api/scrape                             (Bearer token)
DELETE /api/scrape/:id                       (Bearer token)

## Deployment
1. MongoDB Atlas: create cluster, DB user, allow network access, copy the mongodb+srv URI (use database name `webscraper`).
2. Render (backend): Root Directory `backend`, Build `npm install`, Start `node server.js`.
   Env vars: MONGODB_URI, JWT_SECRET, CLIENT_URL (frontend URL, no trailing slash).
3. Vercel/Netlify (frontend): Root Directory `frontend`, Build `npm run build`, Output `dist`.
   Env var: VITE_API_URL = your Render backend URL (no trailing slash).
