# Solar Dashboard Project

This project is a solar energy monitoring dashboard with **real-time data visualization**, historical predictions, and system alerts. It consists of a **Vite-powered frontend** and a **FastAPI backend** with a continuous scheduler for storing data and generating predictions.

---

## Project Structure

```
/frontend          # Vite + React frontend
/backend           # FastAPI backend
  ├─ main.py       # API server
  └─ scheduler.py  # Continuous data collection & predictions
```

---

## Features

* Real-time sensor readings: voltage, current, power, energy, solar irradiance, cloud cover, etc.
* Historical charts and predictions for energy production.
* System alerts with advice on what actions to take.
* Next-hour predictions based on historical data.
* Interactive Vite frontend connected to FastAPI backend.

---

## Prerequisites

* Node.js (v18+)
* npm or yarn
* Python 3.11+
* pip or pipenv / poetry
* Optional: virtual environment for Python

---

## Backend Setup

1. Navigate to the backend folder:

```bash
cd backend
```

2. (Optional) Create a virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # Linux / macOS
venv\Scripts\activate     # Windows
```

3. Install dependencies:

```bash
pip install fastapi uvicorn pydantic apscheduler
```

4. Start the FastAPI server:

```bash
uvicorn main:app --reload
```

* The server will run at `http://127.0.0.1:8000`.
* API endpoints can provide sensor data, historical data, and predictions.

5. Start the scheduler to continuously update data and predictions:

```bash
python scheduler.py
```

* This script runs continuously and populates a database or in-memory storage used by `main.py`.

---

## Frontend Setup (Vite)

1. Navigate to the frontend folder:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
# or
yarn install
```

3. Start the development server:

```bash
npm run dev
# or
yarn dev
```

* By default, Vite runs on `http://localhost:5173`.
* Make sure the backend is running so that API requests from the frontend succeed.

---

## Configuration

* Frontend requests can be configured to hit your backend API base URL (in `.env`):

```
VITE_API_URL=http://127.0.0.1:8000
```

* Backend scheduler can be configured with:

  * Data refresh interval
  * Prediction horizon
  * Storage backend (SQLite, JSON file, or database)

---

## Usage

1. Start the backend server:

```bash
uvicorn main:app --reload
```

2. Start the scheduler:

```bash
python scheduler.py
```

3. Start the frontend:

```bash
npm run dev
```

4. Open your browser at `http://localhost:5173` to access the dashboard.

---

## Notes

* The frontend is fully reactive and fetches data from the backend periodically.
* The scheduler runs predictions for each upcoming hour and stores them.
* Error messages and alerts are displayed in the dashboard for any anomalies in energy data.

---

## Optional Deployment

* Backend: can be deployed with **Uvicorn/Gunicorn** on a server.
* Frontend: Vite build can be deployed using **Netlify, Vercel, or any static hosting**.
* Ensure proper **CORS** configuration for frontend-backend communication.