# HealthConnect

**An AI-powered doctor appointment booking platform built with React, Node.js, MongoDB, FastAPI, LangGraph, and Razorpay.**

HealthConnect lets patients describe symptoms in natural language, get matched with the right specialist, view real-time availability, book a slot, and pay online. Doctors get a focused dashboard for their upcoming and past appointments.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-8-47A248?logo=mongodb&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111%2B-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent-1C3C3C)
![Razorpay](https://img.shields.io/badge/Razorpay-Checkout-0C2451?logo=razorpay&logoColor=white)

---

## Table of Contents

- [Overview](#overview)
- [Feature Highlights](#feature-highlights)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Seed Doctors and Demo Login](#seed-doctors-and-demo-login)
- [API Reference](#api-reference)
- [Data Model](#data-model)
- [How Booking Works](#how-booking-works)
- [AI Assistant Design](#ai-assistant-design)
- [Design Decisions](#design-decisions)
- [Security and Production Notes](#security-and-production-notes)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview

HealthConnect is split into three independently runnable applications:

| Application | Stack | Responsibility |
| --- | --- | --- |
| **Frontend** | React 19, Vite, Tailwind CSS, React Router, Axios, Framer Motion | Patient and doctor interfaces, AI chat widget, Razorpay Checkout |
| **Backend API** | Node.js, Express 5, Mongoose, JWT, bcrypt | Authentication, doctors, appointments, payments, AI proxy |
| **AI Service** | Python, FastAPI, LangGraph, LangChain, Groq | Symptom-to-specialist matching, slot lookup, booking-draft creation |

MongoDB is the shared source of truth. Razorpay handles payments, and Groq hosts the LLM used by the assistant.

---

## Feature Highlights

### For patients

- Register with Aadhaar ID, contact details, and optional medical history
- Log in with a JWT stored in an `httpOnly` cookie
- Chat with an AI assistant using plain language such as *"I have chest pain"*
- Get specialist recommendations based on symptoms
- See only genuinely free slots for the selected doctor and date
- Book and pay for an appointment in one flow
- View upcoming appointments and booking history

### For doctors

- Log in with seeded doctor credentials
- See upcoming appointments
- Browse past appointment history
- View patient names for booked slots

### For the AI assistant

- Maps symptom keywords to specializations
- Uses LangGraph tool calling with three tools: `recommend_doctors`, `get_free_slots`, and `prepare_booking`
- Keeps per-conversation state with a thread ID
- Returns a structured `PAYMENT_REQUIRED` action and booking draft ready for checkout
- Restricts bookings to today through the next three days
- Refuses to diagnose and redirects urgent symptoms to immediate medical care

### Engineering details

- Database-level double-booking protection with a unique compound index
- Atomic slot uniqueness plus a fast pre-check for good UX
- Shared MongoDB between the API and the AI service
- Payment-first appointment confirmation
- Configurable API base URL for local and deployed frontends

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 7, Tailwind CSS 3, React Router 7, Context API, Axios, Framer Motion, Lucide icons |
| Backend | Node.js, Express 5, Mongoose 8, JSON Web Tokens, bcrypt, cookie-parser, CORS, Razorpay SDK |
| AI service | Python 3.11+, FastAPI, LangGraph, LangChain, `langchain-groq`, PyMongo, Pydantic Settings |
| Database | MongoDB |
| LLM | Groq `llama-3.3-70b-versatile` |
| Payments | Razorpay Orders API and Checkout SDK |
| Tooling | npm, uv, ESLint, Vite build, Docker (backend) |

---

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        SPA["React SPA<br/>Vite + Tailwind"]
    end

    subgraph Services
        API["Express API<br/>localhost:5000"]
        AI["FastAPI AI Service<br/>localhost:8000"]
    end

    DB[("MongoDB")]
    GROQ["Groq API"]
    RZP["Razorpay"]

    SPA -->|"REST / JSON"| API
    SPA -->|"Checkout SDK"| RZP
    API -->|"Mongoose"| DB
    API -->|"POST /patient-assistant"| AI
    API -->|"Orders API"| RZP
    AI -->|"PyMongo"| DB
    AI -->|"LLM calls"| GROQ
```

### Chat-to-payment flow

```mermaid
sequenceDiagram
    actor Patient
    participant UI as React SPA
    participant API as Express API
    participant AI as FastAPI + LangGraph
    participant DB as MongoDB
    participant RZP as Razorpay

    Patient->>UI: "I have chest pain"
    UI->>API: POST /api/v1/chat/patient-assistant
    API->>AI: POST /patient-assistant
    AI->>DB: recommend_doctors(problem)
    AI->>DB: get_free_slots(doctorId, date)
    AI->>DB: prepare_booking(...)
    AI-->>API: reply + PAYMENT_REQUIRED + bookingDraft
    API-->>UI: JSON response
    UI->>RZP: Open Checkout for INR 200
    RZP-->>UI: payment_id
    UI->>API: POST /api/v1/appointments/bookappointment
    API->>DB: Insert confirmed appointment
```

---

## Project Structure

```text
Health-Connect/
├── Backend/                        Express API
│   ├── Dockerfile
│   ├── orders.json                 Demo payment-order log
│   ├── package.json
│   └── src/
│       ├── app.js                  Express app, Razorpay order route
│       ├── index.js                Server bootstrap
│       ├── constants.js
│       ├── controllers/            Patient, doctor, appointment, chat, health
│       ├── db/                     MongoDB connection and doctor seeding
│       ├── middlewares/            JWT authentication
│       ├── models/                 Patient, Doctor, Appointment, Hospital
│       ├── routes/                 Versioned REST routes
│       └── utils/                  ApiError, ApiResponse, asyncHandler
│
├── Frontend/                       React SPA
│   ├── .env.production
│   ├── index.html
│   ├── tailwind.config.js
│   ├── vite.config.js
│   └── src/
│       ├── config.js               API base URL
│       ├── App.jsx
│       ├── ContextAPI/             Patient and doctor auth state
│       ├── Pages/                   Landing page and headers
│       ├── Login/                   Patient and doctor login
│       ├── Registration/            Patient registration
│       └── Dashboard/               Dashboards, booking, history, AI chat widget
│
└── Python-service/                 FastAPI AI microservice
    ├── pyproject.toml
    ├── requirements.txt
    ├── uv.lock
    └── app/
        ├── main.py                 /health and /patient-assistant
        ├── config.py               Environment settings
        ├── db.py                   MongoDB collections
        ├── schemas.py              Request and response models
        ├── graph.py                LangGraph agent and thread memory
        └── tools/
            ├── doctor_tools.py     Symptom mapping and doctor lookup
            └── appointment_tools.py Slot lookup and booking drafts
```

---

## Prerequisites

- **Node.js 18+** and npm
- **Python 3.11+** and pip, or `uv`
- **MongoDB** running locally or a MongoDB Atlas connection string
- **Groq API key** for the AI service
- **Razorpay account** with test-mode keys for payments

---

## Quick Start

Run the three services in separate terminals.

### 1. Backend API

```bash
cd Backend
cp .env.example .env
# Edit .env with your MongoDB URI, JWT secret, and Razorpay keys
npm install
node src/db/seedDoctors.js
npm run dev
```

The API starts at `http://localhost:5000`.

> `seedDoctors.js` deletes all existing doctors before inserting the demo doctors. Run it only when you want a fresh doctor list.

### 2. AI service

```bash
cd Python-service
cp .env.example .env
# Edit .env with MONGODB_URI, MONGODB_DB_NAME, and GROQ_API_KEY
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

With `uv`:

```bash
cd Python-service
cp .env.example .env
uv sync
uv run uvicorn app.main:app --reload --port 8000
```

The AI service starts at `http://localhost:8000`.

### 3. Frontend

```bash
cd Frontend
cp .env.example .env
npm install
npm run dev
```

Open `http://localhost:5173`.

### Health checks

```bash
curl http://localhost:5000/api/v1/healthcheck
curl http://localhost:8000/health
```

Expected responses:

```json
{"statusCode":200,"data":"OK","message":"Health check passed","success":true}
```

```json
{"ok":true,"service":"ai-service"}
```

### Production build

```bash
cd Frontend
# Update .env.production with your deployed backend URL first
npm run build
npm run preview
```

The backend also includes a Dockerfile:

```bash
cd Backend
docker build -t healthconnect-backend .
docker run -p 5000:5000 --env-file .env healthconnect-backend
```

---

## Environment Variables

### Backend (`Backend/.env`)

| Variable | Required | Example | Notes |
| --- | --- | --- | --- |
| `PORT` | No | `5000` | Defaults to `5000` in code |
| `NODE_ENV` | No | `development` | Enables secure cookies when set to `production` |
| `MONGODB_URI` | Yes | `mongodb://127.0.0.1:27017` | Local or Atlas URI; the app selects the `HealthConnect` database with Mongoose `dbName` |
| `JWT_SECRET` | Yes | long random string | Use a strong secret |
| `RAZORPAY_KEY_ID` | Yes | `rzp_test_...` | Server-side Razorpay key |
| `RAZORPAY_KEY_SECRET` | Yes | `...` | Never expose this in the frontend |
| `PYTHON_AI_SERVICE_URL` | No | `http://localhost:8000` | Defaults to `http://localhost:8000` |

### AI service (`Python-service/.env`)

| Variable | Required | Example | Notes |
| --- | --- | --- | --- |
| `MONGODB_URI` | Yes | `mongodb://127.0.0.1:27017` | Must point at the same MongoDB |
| `MONGODB_DB_NAME` | No | `HealthConnect` | Defaults to `healthConnect`; use `HealthConnect` to match the backend |
| `GROQ_API_KEY` | Yes | `gsk_...` | Required for the LangGraph agent |

> MongoDB database names are case-sensitive. Set `MONGODB_DB_NAME=HealthConnect` so the AI service reads the same data as the backend.

### Frontend (`Frontend/.env`)

| Variable | Required | Example | Notes |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | No | `http://localhost:5000` | Defaults to `http://localhost:5000` |
| `VITE_RAZORPAY_KEY_ID` | Yes for payments | `rzp_test_...` | Public Razorpay key only |

> Vite only reads environment variables when the dev server or build starts. Restart it after changing `.env`.

---

## Seed Doctors and Demo Login

After configuring `Backend/.env`:

```bash
cd Backend
node src/db/seedDoctors.js
```

All demo doctors use the password `doctor123`.

| Username | Doctor | Specialization |
| --- | --- | --- |
| `drsmith` | Dr. John Smith | Cardiologist |
| `drjones` | Dr. Emily Jones | Dermatologist |
| `drbrown` | Dr. Michael Brown | Neurologist |
| `drwilliams` | Dr. Linda Williams | Pediatrician |
| `drtaylor` | Dr. David Taylor | Orthopedist |
| `drthomas` | Dr. Susan Thomas | Psychiatrist |
| `drlee` | Dr. James Lee | Oncologist |
| `drmartin` | Dr. Nancy Martin | Gynecologist |
| `drclark` | Dr. Robert Clark | Endocrinologist |
| `drhall` | Dr. Karen Hall | Radiologist |

Register a patient through the UI before trying the patient flow. There is no seeded patient account.

---

## API Reference

Base URL: `http://localhost:5000`

### Health

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/v1/healthcheck` | No | Service health check |

### Patients

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/patient/register` | No | Register a patient |
| `POST` | `/api/v1/patient/login` | No | Log in and set the `accessToken` cookie |
| `POST` | `/api/v1/patient/logout` | No | Clear the authentication cookie |
| `GET` | `/api/v1/patient/current-patient` | JWT | Current patient profile |
| `GET` | `/api/v1/patient/:patient/:doctorName/book-appointment` | No | Resolve a patient ID by username |
| `GET` | `/api/v1/patient/:patientId/getpatientname` | No | Resolve a username by patient ID |

### Doctors

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/doctor/login` | No | Log in and set the `accessToken` cookie |
| `POST` | `/api/v1/doctor/logout` | No | Clear the authentication cookie |
| `GET` | `/api/v1/doctor/profile` | JWT | Current doctor profile |
| `GET` | `/api/v1/doctor/alldoctors` | No | List doctors and specializations |
| `GET` | `/api/v1/doctor/:patient/:doctorName/book-appointment` | No | Resolve a doctor ID by name |
| `GET` | `/api/v1/doctor/:doctorid/getdoctorname` | No | Resolve a doctor name by ID |

### Appointments

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/appointments/bookappointment` | No | Create an appointment |
| `POST` | `/api/v1/appointments/isbookingpossible` | No | Check whether a slot is free |
| `GET` | `/api/v1/appointments/:patient/getappointments` | No | Appointments for a patient username |
| `GET` | `/api/v1/appointments/:doctor/getappointmentsbydoctor` | No | Appointments for a doctor username |

### AI chat

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/chat/patient-assistant` | No | Proxy a chat message to the AI service |

Request body:

```json
{
  "patientUsername": "prateek",
  "message": "I have chest pain",
  "threadId": null
}
```

### Payments

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/create-order` | No | Create a Razorpay order |

Request body:

```json
{
  "amount": 200,
  "currency": "INR",
  "receipt": "receipt_order_123",
  "notes": {
    "patientId": "...",
    "doctorId": "...",
    "date": "2026-12-12",
    "timeslot": "10-11"
  }
}
```

### AI service direct endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/health` | AI service health check |
| `POST` | `/patient-assistant` | Run the LangGraph assistant |

---

## Data Model

### `patients`

| Field | Type | Notes |
| --- | --- | --- |
| `aadhar_id` | String | Required, unique |
| `username` | String | Required; duplicate usernames are rejected at registration |
| `password` | String | bcrypt hash |
| `age` | Number | Required |
| `gender` | String | `male`, `female`, or `others` |
| `contactno` | String | Required |
| `email` | String | Optional; unique when provided (sparse index) |
| `medical_history` | String | Optional |
| `createdAt`, `updatedAt` | Date | Mongoose timestamps |

### `doctors`

| Field | Type | Notes |
| --- | --- | --- |
| `id` | Number | Optional; unique when provided (sparse index) |
| `name` | String | Required |
| `username` | String | Required, used for login |
| `password` | String | bcrypt hash |
| `specialization` | String | Used by the recommendation tool |
| `email` | String | Required, unique, lowercased |
| `phone` | String | 10-digit validation when provided |
| `createdAt`, `updatedAt` | Date | Mongoose timestamps |

### `appointments`

| Field | Type | Notes |
| --- | --- | --- |
| `patientId` | ObjectId | References `patients` |
| `doctorId` | ObjectId | References `doctors` |
| `date` | Date | Appointment date |
| `timeslot` | String | One of `10-11`, `11-12`, `12-1`, `1-2`, `2-3`, `3-4` |
| `reason` | String | Optional |
| `paymentId` | String | Razorpay payment ID |
| `paymentStatus` | String | `pending`, `paid`, `failed`, or `refunded` |
| `status` | String | `pending`, `confirmed`, or `cancelled` |
| `createdAt`, `updatedAt` | Date | Mongoose timestamps |

**Uniqueness rule**

```js
appointmentSchema.index(
  { doctorId: 1, date: 1, timeslot: 1 },
  { unique: true }
);
```

This is the authoritative double-booking guard. The API also runs a fast `findOne` pre-check so users get immediate feedback.

### `hospitals`

A hospital model is scaffolded but not yet used by the application.

---

## How Booking Works

### Manual booking

1. The patient chooses a doctor.
2. The frontend resolves the patient ID and doctor ID.
3. The UI calls `POST /api/v1/appointments/isbookingpossible`.
4. If the slot is free, the backend creates a Razorpay order.
5. Razorpay Checkout opens for INR 200.
6. On success, the frontend posts the appointment with `paymentStatus: "paid"`.
7. The backend inserts a confirmed appointment.
8. If another request booked the same slot first, MongoDB's unique index rejects the insert and the API returns HTTP `409`.

### AI-assisted booking

1. The patient describes symptoms in the chat widget.
2. The frontend posts to the Express chat route.
3. Express forwards the message to FastAPI.
4. LangGraph calls `recommend_doctors`, `get_free_slots`, and `prepare_booking`.
5. The AI returns a reply plus a `PAYMENT_REQUIRED` draft.
6. The UI renders a booking summary card.
7. The patient continues to Razorpay Checkout and confirms the appointment.

---

## AI Assistant Design

The assistant is a LangGraph ReAct-style agent:

```text
START -> assistant -> tools (as needed) -> assistant -> END
```

### Tools

| Tool | Purpose |
| --- | --- |
| `recommend_doctors(problem)` | Maps symptom keywords to a specialization and returns matching doctors |
| `get_free_slots(doctor_id, date)` | Returns free and booked slots for one doctor on one date |
| `prepare_booking(patient_username, doctor_id, date, timeslot, reason)` | Validates the patient, doctor, date, and slot, then returns a booking draft |

### Guardrails in the system prompt

- No medical diagnosis
- Urgent symptoms redirect to immediate medical care
- Bookings only from today through today + 3 days
- Six fixed timeslots
- No claim that an appointment is booked before payment succeeds

### Conversation memory

The service compiles the graph with `MemorySaver` and keys state by `threadId`. State survives within a running process but not across restarts.

---

## Design Decisions

| Decision | Why |
| --- | --- |
| Separate Python AI service | LangGraph and the Python LLM ecosystem stay isolated from the CRUD API |
| Shared MongoDB | The agent and API read the same doctors, patients, and appointments |
| Payment-first confirmation | Appointments are created as confirmed only after payment is reported |
| Unique compound index | Prevents double booking atomically under concurrent requests |
| JWT in an `httpOnly` cookie | Reduces token exposure to client-side JavaScript |
| Date-window restriction in the AI | Keeps AI booking aligned with the six-slot booking UI |
| Centralized frontend API base URL | One setting works for local development and deployment |

---

## Security and Production Notes

This project is designed as a learning and demonstration application. Before production use:

- **Verify Razorpay payments on the server.** The current flow trusts the client's `paymentStatus: "paid"` and payment ID. Add signature verification and webhook handling.
- **Do not use real Aadhaar numbers.** Aadhaar format validation is currently disabled in the model; treat the field as a demo identifier.
- **Protect booking and read endpoints.** Several appointment and lookup endpoints are currently public.
- **Harden CORS and cookies.** Use explicit allowed origins, `credentials: true`, and `SameSite` settings that match your deployment.
- **Add rate limiting and security headers.** Consider `express-rate-limit` and Helmet for authentication and chat routes.
- **Replace `orders.json`.** It is a local demo log, not a durable payments store.
- **Use strong secrets.** Generate a long random `JWT_SECRET` and keep Razorpay and Groq keys out of version control.
- **Add tests and CI.** There is no automated test suite yet.
- **Rehydrate auth from the cookie.** The SPA keeps login state in memory, so a page refresh logs the user out even though the cookie may still be valid.

The medical assistant is not a medical device and does not provide medical advice.

---

## Troubleshooting

### Backend exits with a MongoDB connection error

- Confirm MongoDB is running and `MONGODB_URI` is valid.
- For Atlas, allow your IP address and include the correct credentials and query parameters.
- The backend selects the `HealthConnect` database automatically.

### AI service returns an empty doctor list

- Confirm the backend and AI service use the same database name: `HealthConnect`.
- Run `node src/db/seedDoctors.js` from `Backend/`.
- Check that the specialization strings in the database match the keyword map.

### Chat requests fail with a 500 error

- Confirm the AI service is running on port `8000`.
- Check `PYTHON_AI_SERVICE_URL` in `Backend/.env`.
- Confirm `GROQ_API_KEY` is valid.
- Make sure the AI service was started from `Python-service/` so it can read `.env`.

### Doctor login fails

- Run the doctor seed script.
- Use password `doctor123`.
- Doctor passwords are bcrypt-hashed and compared with `bcrypt.compare`.

### Razorpay Checkout does not open

- Set `VITE_RAZORPAY_KEY_ID` in `Frontend/.env`.
- Make sure the backend has the matching `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`.
- Restart Vite after changing environment variables.

### Frontend calls the wrong backend

- Check `VITE_API_BASE_URL`.
- For a production build, update `Frontend/.env.production` before running `npm run build`.

### Slots appear free but booking fails

The AI and UI both pre-check availability, but the database unique index is authoritative. A `409` response means another request won the slot; choose a different time.

---

## Roadmap

- [ ] Razorpay webhook with signature verification
- [ ] Appointment cancellation and refunds
- [ ] Patient profile editing
- [ ] Admin and hospital management
- [ ] Automated tests for auth, booking races, and AI tools
- [ ] Docker Compose for all three services
- [ ] Redis-backed LangGraph checkpoints
- [ ] Rate limiting and Helmet
- [ ] OpenAPI documentation
- [ ] Deployment guide for Render/Vercel/Atlas

---

## Author

Built and maintained by **Prateek Khurmi**.

- GitHub: [@Pki03](https://github.com/Pki03)
- Repository: [Pki03/Health-Connect](https://github.com/Pki03/Health-Connect)

This repository is intended for learning and demonstration. Add a license before redistributing or using it commercially.
