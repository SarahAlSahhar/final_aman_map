# AmanMap

AmanMap is a full-stack, Arabic-language crowdsourced hazard map for the Gaza Strip. It lets users report map locations as active dangers, view reported zones on an interactive map, and confirm or dispute a hazard through community verification.

## Features

- Interactive Leaflet map centered on Gaza
- Hazard zones represented as colored circles and clustered markers
- Report categories for airstrikes, artillery/gunfire, evacuation areas, and other movement restrictions
- Device-based reporting with FingerprintJS and IP address detection
- Community actions to document, report, or mark a hazard as ended
- Crowdsourced verification thresholds for changing hazard status
- MongoDB-backed hazard, report, device, and action log records
- Rate limiting and duplicate-action cooldowns
- RTL Arabic interface with Bootstrap and React Toastify notifications

## Tech Stack

### Frontend

- React 18
- TypeScript
- Vite
- React Leaflet and Leaflet Draw
- Bootstrap
- Axios
- FingerprintJS

### Backend

- Node.js
- Express
- MongoDB and Mongoose
- dotenv
- CORS
- express-rate-limit
- MaxMind GeoIP2

## Project Structure

```text
.
├── backend/
│   ├── config/         # MongoDB connection configuration
│   ├── controllers/    # HTTP request handlers
│   ├── middlewares/    # Logging and error handling
│   ├── models/         # Mongoose models
│   ├── routes/         # Express API routes
│   ├── services/       # Database operations
│   └── validation/     # Request validation
└── frontend/
    ├── public/
    └── src/
        ├── components/ # Map and interface components
        ├── services/   # API and fingerprint services
        ├── types/      # Shared frontend types
        └── utils/      # Session and verification helpers
```

## Prerequisites

- Node.js 18 or later
- npm
- A MongoDB database
- Optional: MaxMind account credentials for GeoIP location validation

## Environment Variables

### Backend

Create `backend/.env`:

```dotenv
DB_CONNECTION_STRING=mongodb://127.0.0.1:27017/amanmap
MAXMIND_ACCOUNT_ID=your_maxmind_account_id
MAXMIND_LICENSE_KEY=your_maxmind_license_key
NODE_ENV=development
```

`DB_CONNECTION_STRING` is required. The MaxMind variables are used for GeoIP validation and may be omitted for local development.

### Frontend

Create or update `frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:5000
```

## Local Development

Install dependencies and start the backend:

```bash
cd backend
npm install
npm run dev
```

The API listens on `http://localhost:5000`.

In a second terminal, install dependencies and start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite, normally `http://localhost:5173`.

## Available Scripts

### Backend

```bash
npm start       # Start the server
npm run dev     # Start with nodemon
```

### Frontend

```bash
npm run dev     # Start the Vite development server
npm run build   # Type-check and create a production build
npm run lint    # Run ESLint
npm run preview # Preview the production build locally
```

## API Overview

The backend exposes the following routes under `/map`:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/map/hazards` | Retrieve active hazards |
| `POST` | `/map/addHazard` | Add a hazard and initial documentation |
| `POST` | `/map/hazardAction` | Document, report, or request an end to a hazard |

Example hazard payload:

```json
{
  "hazard": {
    "geometry": {
      "type": "Point",
      "coordinates": [34.4668, 31.5017]
    },
    "dangerType": "airstrike",
    "colorCode": "#dc2626"
  },
  "device": {
    "ipAddress": "127.0.0.1",
    "visitorId": "device-visitor-id"
  }
}
```

## Verification Behavior

A hazard has three community verification counts:

- **Document**: confirms that the hazard exists
- **Report**: disputes or reports the hazard as false
- **End**: requests that the hazard be marked as ended

Five matching actions reach the verification threshold. End actions require the hazard to have been documented for at least one minute in the current test configuration. The 15-minute cooldown currently enforced by the action controller prevents repeated actions from the same device in rapid succession.
