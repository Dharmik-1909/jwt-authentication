# JWT-Based Login + Profile REST API
React + Node.js + Express + MongoDB. Needs Node 18+ and MongoDB (local or Atlas).

## Run
    cd backend && npm install && cp .env.example .env   # set JWT_SECRET
    npm run dev
    # second terminal
    cd frontend && npm install && npm run dev           # http://localhost:5173

Secret: `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`

## Environment (backend/.env)
PORT, MONGO_URI, JWT_SECRET, JWT_EXPIRES_IN, CLIENT_ORIGIN

## API (http://localhost:5000)
| Method | Endpoint | Body / header | Responses |
|---|---|---|---|
| POST | /api/auth/register | name, email, password | 201, 400, 409 |
| POST | /api/auth/login | email, password | 200 + token, 400, 401 |
| GET | /api/auth/profile | Authorization: Bearer TOKEN | 200, 401 |

Register and login share one rate limit: 30 requests per 15 minutes per IP (429).

## Testing (Postman)
Import `postman/collection.json`; run Register, Login, then the profile requests.
For expiry, set JWT_EXPIRES_IN=10s, restart, log in, wait, call profile (401).
Check in MongoDB that `password` is a bcrypt hash.

## Limitations
- Logout only clears the client; a copied token works until it expires.
- The token is in sessionStorage, which XSS can read. For production use HttpOnly cookies with CSRF protection, and HTTPS.

## Screenshots
Add UI and Postman screenshots here.
