<h1 align="center">PUB Bus Track</h1>
<p align="center">Live university bus tracking with onboard GPS, mobile data and MongoDB</p>

<!-- Replace screenshots/hero.png with a wide screenshot of the homepage. -->
<img src="Screenshot 2026-09-30 124509.png" width="100%" alt="PUB Bus Track homepage">

<p align="center">
  <a href="#live-bus-tracking">Live map</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#local-setup">Setup</a> ·
  <a href="#gps-device-api">Device API</a> ·
  <a href="#api-reference">API reference</a>
</p>

## Live bus tracking

Students and teachers can sign in to see the latest bus positions, routes and stops on an OpenStreetMap map. The browser checks for updates every three seconds. Each bus sends its location through its own SIM, so tracking works independently of the driver's phone.

<img src="Screenshot 2026-10-01 115800.png" width="100%" alt="Live bus positions, routes and stops">

## Screenshots

<!-- Replace the PNG files in screenshots/ with your own captures. Keep the exact lowercase filenames. Use demo data and hide private details. -->

| Sign in | Email verification |
| :---: | :---: |
| ![Sign-in page](Screenshot 2026-10-01 104348.png) | ![Six-digit verification code screen](screenshots/verify-email.png) |
| **Student dashboard** | **Teacher dashboard** |
| ![Student dashboard](screenshots/student.png) | ![Teacher dashboard](screenshots/teacher.png) |
| **Driver trip controls** | **Admin dashboard** |
| ![Driver trip controls](screenshots/driver.png) | ![Admin dashboard](screenshots/admin.png) |
| **Fleet management** | **Routes and stops** |
| ![Bus management](screenshots/buses.png) | ![Route management](screenshots/routes.png) |
| **Reported issues** | **Configuration** |
| ![Issue management](screenshots/issues.png) | ![System settings](screenshots/settings.png) |

## User roles

| Role | Main tasks |
| --- | --- |
| Student or teacher | Find a bus on the live map and check its route and stops. |
| Driver | Start trips, update trip status and occupancy, and send an SOS alert. |
| Admin | Manage buses, routes, issues and system settings. |

Open dashboards and live maps automatically refresh when an admin changes bus, route or configuration data.

## How tracking works

```mermaid
flowchart TD
    GPS["Onboard GPS tracker"] -->|HTTPS over mobile data| API["Node.js and Express"]
    API -->|Latest position| B["MongoDB · buses"]
    API -->|Active trip| T["MongoDB · trips"]
    API -->|Location history| P["MongoDB · gpspoints"]
    UI["React live map"] -->|Authenticated request every 3 seconds| API
    API -->|Latest positions and route data| UI
```

The API authenticates each device. If its bus has an assigned route and no active trip, the server starts one automatically. It updates the bus position and saves the GPS reading for trip history.

## Local setup

Install Node.js and npm, then start MongoDB locally or supply a MongoDB connection string. Run each terminal's commands from the repository root.

### 1. Configure the backend

```bash
cd backend
npm install
```

Copy `backend/.env.example` to `backend/.env` and set these values. Replace the JWT placeholder with a long random secret.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/pub_bus_track
JWT_SECRET=replace_with_a_long_random_secret
PORT=5000
CLIENT_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173
RESEND_API_KEY=
EMAIL_FROM=PUB Bus Track <onboarding@resend.dev>
```

### 2. Seed the database and start the API

In the same backend terminal, run the seed command for initial setup.

```bash
npm run seed
npm run dev
```

The seed creates ten buses with device IDs from `GPS-PUB-01` through `GPS-PUB-10`. **Save each token privately when it appears.** The seed prints each generated token once.

Check [API health](http://localhost:5000/api/health).

### 3. Start the frontend

Open a second terminal.

```bash
cd frontend
npm install
npm run dev
```

Open [PUB Bus Track](http://localhost:5173). To override the API address, add this line to `frontend/.env` before starting Vite.

```dotenv
VITE_API_URL=http://localhost:5000/api
```

The core live map uses OpenStreetMap tiles and needs no Google Maps API key.

### 4. Verify a new account

Sign up and enter the six-digit code at `/verify-email`. The account starts with `email_verified=false`. Successful verification sets it to `true`, issues a JWT session and opens the dashboard.

During local development, leave `RESEND_API_KEY` empty to read the code in the backend terminal. For production, configure the Resend HTTP API with a real key and a sender on your verified domain.

```dotenv
RESEND_API_KEY=re_replace_with_your_key
EMAIL_FROM=PUB Bus Track <no-reply@your-verified-domain.com>
```

## GPS simulator

With the API running, open a third terminal. In PowerShell, select a seeded device and enter its matching token when prompted.

```powershell
cd backend
$env:DEVICE_ID = "GPS-PUB-01"
$env:DEVICE_TOKEN = Read-Host "Enter the device token"
npm run simulate:gps
```

If the device credentials are already configured, run `npm run simulate:gps` from `backend/`. Sign in and open the live map to check for position updates. If a trip does not start, check the bus's route assignment.

## GPS device API

Use `Content-Type: application/json` for both requests. Replace the sample credentials and send the actual GPS fix time in UTC.

### POST /api/device/gps

Send a position whenever the tracker obtains a new fix.

```json
{
  "device_id": "GPS-PUB-01",
  "device_token": "YOUR_DEVICE_TOKEN",
  "latitude": 24.9223067,
  "longitude": 89.3490259,
  "speed_kmh": 32.5,
  "bearing": 90,
  "accuracy_m": 8,
  "satellites": 9,
  "device_time": "2026-09-29T08:00:00.000Z"
}
```

### POST /api/device/heartbeat

Send a heartbeat when mobile data is available but the tracker has no new GPS fix.

```json
{
  "device_id": "GPS-PUB-01",
  "device_token": "YOUR_DEVICE_TOKEN"
}
```

## API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Check API availability |
| POST | `/api/auth/signup` | Register an account |
| POST | `/api/auth/verify-email` | Verify a code |
| POST | `/api/auth/resend-verification` | Request another code |
| POST | `/api/auth/login` | Sign in |
| GET | `/api/auth/session` | Check the current session |
| GET | `/api/tracking/live` | Read live tracking data |
| POST | `/api/tracking/start` | Start a trip |
| PATCH | `/api/tracking/:tripId/location` | Update trip location |
| PATCH | `/api/tracking/:tripId/status` | Change trip status |
| PATCH | `/api/tracking/:tripId/occupancy` | Update occupancy |
| POST | `/api/tracking/sos` | Send an SOS alert |
| GET | `/api/tracking/bus/:busId/history` | Retrieve bus GPS history |
| POST | `/api/device/gps` | Submit a GPS fix |
| POST | `/api/device/heartbeat` | Report device connectivity |
| PUT | `/api/admin/routes/sync` | Synchronize routes |

## Hardware and deployment

Each bus needs a GNSS/GPS receiver, a GSM/4G module with a data SIM, a tracker board or microcontroller and a protected vehicle power supply.

- Configure the tracker with the deployed API's HTTPS address. On the tracker, `localhost` points to the device itself.
- Store each device token in its matching tracker configuration.
- Keep real `.env` files, seed output, MongoDB credentials, JWT secrets, Resend keys and device tokens out of Git and frontend bundles.
- Use a strong JWT secret and a verified production email sender.
- Review screenshots for personal information, private locations and credentials before publishing.
