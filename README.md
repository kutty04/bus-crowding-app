<div align="center">

# Chennai Bus Crowding

### Community-powered live bus crowding reports for Chennai

A responsive React interface backed by Express and PostgreSQL for reporting and viewing bus crowding, route stops, bus direction, and AC/non-AC status.

[![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![Express](https://img.shields.io/badge/Backend-Express-000000?logo=express&logoColor=white)](https://expressjs.com)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org)
[![Status](https://img.shields.io/badge/Status-WIP-orange)](#status)

</div>

## Overview

Chennai Bus Crowding helps commuters share and review current crowding conditions on selected Chennai bus routes. Reports are grouped by morning and evening periods and can include:

- bus route and direction
- boarding stop
- crowding level
- AC or non-AC bus type
- optional reporter name
- helpful votes
- recent timestamp

The project is designed for quick mobile use and provides a global live feed plus route-specific reports.

## Features

- More than 30 route keys and route-family selectors
- Forward and return direction support
- Stops included for supported routes
- Three crowding levels: 20%, 50%, and 90%
- AC/non-AC selection
- Optional bus-just-left report mode
- Morning/evening report filtering
- Ten-second live refresh countdown
- Helpful-vote interaction
- Stale-report warning
- Admin report table behind a demo password query parameter
- Express/PostgreSQL backend
- Automatic deletion of reports older than one hour

## Repository Structure

```text
bus-crowding-app/
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
├── post.sql
└── .env / local files
```

## Backend API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Basic backend status |
| `GET` | `/ping` | Uptime ping |
| `GET` | `/api/health` | JSON health response |
| `POST` | `/api/reports` | Submit a crowding or just-left report |
| `GET` | `/api/reports/:busRoute` | Fetch recent reports for a route |
| `POST` | `/api/reports/:id/helpful` | Increment a report's helpful count |
| `GET` | `/api/admin/reports` | Fetch recent reports for the demo admin panel |

## Database Setup

The repository includes `post.sql` with an initial `crowding_reports` table.

```sql
CREATE TABLE crowding_reports (
    id SERIAL PRIMARY KEY,
    bus_route VARCHAR(50) NOT NULL,
    crowding_level INTEGER NOT NULL,
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    timestamp TIMESTAMP DEFAULT NOW()
);
```

> The current backend inserts additional columns such as `boarding_stop`, `just_left`, `reporter_name`, `is_ac`, and `helpful_count`. Create or migrate the table to match `backend/server.js` before running the app.

## Local Setup

### Prerequisites

- Node.js 18 or newer
- npm
- PostgreSQL

### 1. Configure the backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
DATABASE_URL=postgresql://user:password@host:5432/database
PORT=5000
```

Start the API:

```bash
npm run dev
```

The backend listens on `http://localhost:5000` by default.

### 2. Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite normally starts at `http://localhost:5173`.

You can configure the frontend API URL:

```env
VITE_API_URL=http://localhost:5000
```

### 3. Database migration

Apply `post.sql`, then ensure the following fields are available to the backend:

- `boarding_stop`
- `just_left`
- `reporter_name`
- `is_ac`
- `helpful_count`

## Status

This project is **work in progress**. The frontend contains a large route registry and live-reporting interface, while the backend provides report storage and retrieval.

Before deployment, review:

- the hardcoded demo admin password
- database schema migrations
- secrets in `backend/.env`
- CORS and production API configuration
- stale data and duplicate helpful-vote behavior
- committed dependencies and generated folders

## Security Notes

- Do not expose real database credentials or service secrets in GitHub.
- The current `?admin=true` password flow is a demo, not secure authentication.
- Add real server-side authorization before public deployment.
- Restrict CORS origins in production.

## License

No license is currently declared.
