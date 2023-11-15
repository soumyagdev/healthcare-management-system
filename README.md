# Healthcare Management System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![REST API](https://img.shields.io/badge/REST%20API-009688?style=flat)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat)

A production-style REST API for hospital operations. Covers patient registration, doctor scheduling, appointment booking, and prescription tracking — with role-based access control for 3 user types.

---

## System Design

```
Client Request
      ↓
FastAPI Router — routes to correct endpoint
      ↓
Role-Based Access Control — validates user type
      ↓
MySQL Stored Procedures — all DB operations
      ↓
Response returned as JSON
```

---

## Roles and Access

| Role | Permissions |
|---|---|
| Patient | Register, login, book/modify appointments, view own history |
| Doctor | View appointments, access patient details and diagnoses |
| Admin | Full access to all records and system data |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Database | MySQL — Stored Procedures, Views, Triggers, Indexes |
| Validation | Pydantic models |
| Auth | Role-based access control |
| Config | Environment variables via python-dotenv |

---

## API Endpoints

| Method | Endpoint | Role | Description |
|---|---|---|---|
| POST | `/register/patient` | Public | Register new patient |
| POST | `/register/doctor` | Public | Register new doctor |
| POST | `/login` | Public | Login with role detection |
| POST | `/appointments` | Patient | Book appointment |
| PUT | `/appointments/{id}` | Patient | Modify appointment |
| GET | `/appointments` | All | View appointments |
| GET | `/appointments/doctor/{name}` | Doctor/Admin | By doctor |
| GET | `/patients/{name}/diagnosis` | Doctor/Admin | Patient diagnosis |
| GET | `/patients/{name}/history` | Doctor/Admin | Visit history |
| GET | `/patients/{name}/prescriptions` | Doctor/Admin | Prescriptions |

---

## Database Architecture

- **Stored Procedures** — all CRUD operations go through MySQL procedures
- **Views** — 5 pre-built views for appointments, diagnoses, prescriptions
- **Triggers** — audit trail automatically maintained for all changes
- **Indexes** — 10 optimized indexes for query performance at scale

---

## Setup and Run

```bash
pip install fastapi uvicorn mysql-connector-python python-dotenv

# Create .env with your database credentials
DB_HOST=localhost
DB_NAME=your_database
DB_USER=root
DB_PASSWORD=your_password

# Run SQL setup files
mysql -u root -p your_database < app_procedures.sql
mysql -u root -p your_database < patient_procedures.sql
mysql -u root -p your_database < userprocedures.sql
mysql -u root -p your_database < views.sql

# Start the server
uvicorn main:app --reload
```

Swagger UI at `http://127.0.0.1:8000/docs`

---

## Project Structure

```
healthcare-management-system/
├── main.py                  # FastAPI REST API + routing
├── app_procedures.sql       # Appointment stored procedures
├── patient_procedures.sql   # Patient stored procedures
├── userprocedures.sql       # User auth and registration
├── views.sql                # Views, triggers, indexes
├── .env                     # DB credentials (not committed)
└── README.md
```

---

## Author

**Soumya Reddy Gaddam**
Software Engineer | Python · FastAPI · MySQL · REST APIs

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/soumyagdev)