<div align="center">

# Chennai Bus Crowding

Community-powered live bus crowding reports for Chennai

</div>

## Overview

Chennai Bus Crowding is a responsive web application for sharing and viewing recent crowding reports on Chennai bus routes. Users can:

- Browse a live report feed
- View reports by route, direction, and time period
- Submit crowding reports at 20%, 50%, or 90%
- Report that a bus has just left a boarding stop
- Mark reports as AC or non-AC
- Add an optional reporter name
- Mark a report as helpful
- Open a demo admin panel through `?admin=true`

The application is built with React and Vite, with an Express API and PostgreSQL database.

## Tech Stack

- Frontend: React 19, Vite 8
- Styling: CSS and Tailwind CSS
- Backend: Node.js, Express 5
- Database: PostgreSQL
- HTTP/database packages: CORS, dotenv, `pg`
- Backend development: Nodemon

## Repository Structure

```text
bus-crowding-app/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
├── post.sql
└── README.md
```

## Features

- Route-family and individual-route selection
- Forward and return directions
- Boarding-stop selection
- Crowding levels of 20%, 50%, and 90%
- AC/non-AC selection
- Optional reporter names
- Helpful-report voting stored as `helpful_count`
- Live feed with automatic 10-second refresh
- Morning/evening report filtering
- Stale-report warning for reports older than 15 minutes
- Automatic deletion of reports older than one hour
- Demo admin table showing reports from the last 24 hours
- A large route and stop dataset in the React frontend

## API Routes

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Basic backend status response |
| `GET` | `/ping` | Uptime/alive check |
| `GET` | `/api/health` | JSON health response |
| `POST` | `/api/reports` | Submit a crowding or just-left report |
| `GET` | `/api/reports/:busRoute` | Get the 10 most recent reports for a route from the last 30 minutes |
| `POST` | `/api/reports/:id/helpful` | Increment a report's helpful count |
| `GET` | `/api/admin/reports` | Get up to 200 reports from the last 24 hours |

## Database Schema

Create the database table before starting the backend:

```sql
CREATE TABLE crowding_reports (
  id SERIAL PRIMARY KEY,
  bus_route VARCHAR(50) NOT NULL,
  crowding_level INTEGER NOT NULL,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  timestamp TIMESTAMP DEFAULT NOW(),
  boarding_stop VARCHAR(255),
  just_left BOOLEAN DEFAULT FALSE,
  reporter_name VARCHAR(50),
  is_ac BOOLEAN DEFAULT FALSE,
  helpful_count INTEGER DEFAULT 0
);
```

The repository's `post.sql` currently contains the initial/basic four-column table. The backend `INSERT` uses additional columns, so the migration above should be used or an equivalent migration should be applied to keep the schema compatible.

## Local Setup

### Prerequisites

- Node.js 18 or newer
- npm
- PostgreSQL

### 1. Configure PostgreSQL

Create a PostgreSQL database and apply the schema shown above.

### 2. Start the backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
PORT=5000
```

Do not commit real database credentials or `.env` files.

Start the server:

```bash
npm run dev
```

Or run it without Nodemon:

```bash
npm start
```

The API listens on `http://localhost:5000` by default.

### 3. Start the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite normally starts the frontend at `http://localhost:5173`.

To point the frontend at a different backend, create `frontend/.env.local`:

```env
VITE_API_URL=http://localhost:5000
```

The frontend defaults to `http://localhost:5000` when `VITE_API_URL` is not set.

### 4. Build the frontend

```bash
cd frontend
npm run build
npm run preview
```

## Admin Demo

Open:

```text
http://localhost:5173/?admin=true
```

The current admin panel is protected only by a password embedded in the frontend. It is a demo interface, not production authentication. Replace this approach with server-side authentication and authorization before any public deployment.

## Security Notes

- Never commit database credentials or secrets.
- Remove or replace hardcoded demo credentials.
- Add server-side authorization to all admin endpoints.
- Validate and sanitize incoming route, stop, name, and crowding data.
- Restrict CORS to trusted origins in production.
- Use HTTPS and secure environment variables when deploying.
- Review duplicate-report and repeat-vote behavior before public use.

## Limitations

- Data is community-submitted and may be stale or inaccurate.
- The current app is a work in progress.
- The route and stop information is stored in frontend code.
- The backend cleanup interval deletes reports older than one hour every 30 minutes.
- The route feed displays reports from the last 30 minutes.
- Admin access in the current implementation is a frontend demo and is not secure.

## License

No license is currently specified in this repository.
