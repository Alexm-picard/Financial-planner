# Financial Planner

A personal finance web app for tracking accounts and transactions, with reports, a calendar and a tuition cost calculator. It has a React and TypeScript front end, a Node.js and Express API with MongoDB, and sign-in through Auth0.

## Features

- Accounts
- Transactions: add a transaction and browse the history
- Reports, including total assets and total liabilities
- Calendar
- Tuition cost calculator
- Settings: profile, display name and a custom user ID
- Sign-in through Auth0, including Google sign-in

## Stack

| Part | Tools |
| --- | --- |
| Front end | Vite, React 18, TypeScript, Tailwind CSS, shadcn/ui (Radix UI), TanStack Query, React Router, Recharts, axios |
| Sign-in | Auth0 (`@auth0/auth0-react`) |
| API | Node.js, Express, Mongoose |
| Database | MongoDB |

`firebase.json`, `.firebaserc` and `firestore.rules` are not used by the current code, which signs in with Auth0 and stores data in MongoDB.

Older setup and deployment notes are in [`docs/`](docs/). Several of them describe the earlier Firebase setup.

## How it was built

The initial UI was generated with Lovable.

## Run it locally

You need Node.js, a MongoDB database and an Auth0 application.

1. Start the API:

   ```bash
   cd backend
   npm install
   cp env.template .env
   # In .env: set MONGO_URI, set FRONTEND_URL=http://localhost:8080, and fill in your Auth0 values.
   npm run dev
   ```

   The API listens on http://localhost:5001.

2. In a second terminal, start the front end from the repo root:

   ```bash
   npm install
   cp env.production.template .env.local
   # In .env.local: set VITE_API_URL=http://localhost:5001/api, VITE_AUTH0_DOMAIN,
   # VITE_AUTH0_CLIENT_ID and VITE_AUTH0_AUDIENCE.
   npm run dev
   ```

   The app runs on http://localhost:8080.

3. In your Auth0 application's settings, add `http://localhost:8080/callback` to the allowed callback URLs and `http://localhost:8080` to the allowed logout URLs and web origins.
