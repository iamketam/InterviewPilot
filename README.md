# InterviewPilot

InterviewPilot is a full-stack AI interview preparation app. Users can register, upload resume details, add a job description, and generate interview reports, skill-gap analysis, preparation plans, and tailored resume PDFs.

## Project Structure

```text
InterviewPilot/
  Backend/    Express, MongoDB, JWT auth, Google GenAI, PDF generation
  Frontend/   React, Vite, Sass
```

## Prerequisites

- Node.js 20 or newer
- npm
- MongoDB connection string
- Google GenAI API key

## Setup

Install dependencies from the repository root:

```bash
npm run install:all
```

Create the backend environment file:

```bash
cp Backend/.env.example Backend/.env
```

Then update `Backend/.env` with your own values.

## Run Locally

Start the backend API:

```bash
npm run dev:backend
```

Start the frontend in another terminal:

```bash
npm run dev:frontend
```

Open the app at:

```text
http://localhost:5173
```

The backend runs at:

```text
http://localhost:3000
```

## Environment Variables

`Backend/.env` requires:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_google_genai_api_key
```

## Useful Scripts

```bash
npm run dev:backend    # Start Express API with nodemon
npm run dev:frontend   # Start Vite dev server
npm run build          # Build the frontend
npm run lint           # Run frontend linting
```

## Notes

- The frontend API clients currently point to `http://localhost:3000`.
- The backend CORS origin is configured for `http://localhost:5173`.
- Do not commit real `.env` files or API keys.
