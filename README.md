# CareFlow

### Smart Appointment & Lead Management System for Clinics

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)
![Vercel](https://img.shields.io/badge/Vercel-Frontend-black?logo=vercel)

CareFlow is a full-stack healthcare management platform that centralizes clinic operations, from initial patient enquiries to appointments, treatments, payments, and operational analytics.

Developed as a **Major Capstone Project during my Web Development Internship with LaunchED Global**, CareFlow demonstrates practical experience in full-stack development, REST API integration, relational database design, authentication, testing, debugging, and cloud deployment.

## Live Demo

| Resource | Link |
| --- | --- |
| Live application | [Launch CareFlow](https://careflow-green.vercel.app) |
| Backend API | [Render API](https://careflow-i56g.onrender.com) |
| Source code | [GitHub repository](https://github.com/santhipriyan2007/careflow) |

### Administrator Access

To explore the application, open the [live application](https://careflow-green.vercel.app) and sign in using the following credentials:

| Field | Value |
| --- | --- |
| Email | `admin@careflow.com` |
| Password | `Admin123@` |

> This account has administrative privileges. Please use it for evaluation only and avoid modifying or deleting existing records. Public administrator access is intended only for an isolated portfolio deployment containing synthetic data.

## Overview

Small and medium-sized clinics often manage appointments, patient records, enquiries, and payments across disconnected tools. CareFlow brings these workflows into a single dashboard, improving visibility and reducing manual record management.

**Core workflow:**

```mermaid
flowchart LR
    A[Lead] --> B[Patient] --> C[Appointment] --> D[Treatment]
    D --> E[Progress Tracking] --> F[Payment] --> G[Reports & Analytics]
```

## Key Features

| Module | Functionality |
| --- | --- |
| Lead management | Capture enquiries, update lead status, manage follow-ups, and convert leads into patients. |
| Patient management | Create, view, and update patient records and associated information. |
| Appointment management | Schedule appointments and track appointment status. |
| Treatment management | Maintain treatment records and associate treatments with patients. |
| Progress tracking | Record treatment updates and view historical progress. |
| Payment management | Record payments, associate them with treatments, and monitor payment status. |
| Reports and analytics | Visualize operational statistics and summaries using Recharts. |
| User management | Authenticate users and restrict functionality according to assigned roles. |

## Application Screenshots

| Landing Page | Login |
| :---: | :---: |
| <img src="docs/screenshots/landing-page.png.png" alt="Landing Page" width="420"> | <img src="docs/screenshots/login-page.png.png" alt="Login" width="420"> |

| Dashboard | Lead Management |
| :---: | :---: |
| <img src="docs/screenshots/dashboard.png.png" alt="Dashboard" width="420"> | <img src="docs/screenshots/leads-page.png.png" alt="Lead Management" width="420"> |

| Patient Management | Appointment Management |
| :---: | :---: |
| <img src="docs/screenshots/patients-page.png.png" alt="Patient Management" width="420"> | <img src="docs/screenshots/appointments-page.png.png" alt="Appointment Management" width="420"> |

| Treatment Management | Treatment Progress |
| :---: | :---: |
| <img src="docs/screenshots/treatments-page.png.png" alt="Treatment Management" width="420"> | <img src="docs/screenshots/treatmentlogs-page.png.png" alt="Treatment Progress" width="420"> |

| Payment Management | Reports & Analytics |
| :---: | :---: |
| <img src="docs/screenshots/payments-page.png.png" alt="Payment Management" width="420"> | <img src="docs/screenshots/reports-page.png.png" alt="Reports & Analytics" width="420"> |

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, JavaScript, Tailwind CSS |
| Navigation and API integration | React Router, Axios |
| Data visualization | Recharts |
| Backend | Node.js, Express.js, REST APIs |
| Database | Supabase, PostgreSQL |
| Authentication and authorization | JWT, bcrypt, role-based access control |
| Deployment | Vercel, Render, Supabase |
| Version control | Git, GitHub |

## System Architecture

```mermaid
flowchart TD
    U[User] --> F[React / Vite - Vercel]
    F <-->|HTTPS / REST API| B[Express.js - Render]
    B --> M[Authentication and Authorization Middleware]
    M --> R[Routes and Controllers]
    R --> S[Business Logic / Services]
    S <--> D[(Supabase PostgreSQL)]
```

The frontend handles presentation and user interaction, while the backend manages authentication, authorization, business logic, and database operations. PostgreSQL provides persistent relational storage for clinic records.

## Authentication and Security

- JWT-based authentication and protected API endpoints.
- bcrypt password hashing.
- Protected frontend routes and role-based authorization.
- Environment-based secret management.
- Restricted exposure of sensitive user information in API responses.
- Administrative safeguard preventing deletion of the last remaining administrator.

These measures demonstrate foundational application security practices; they do not establish healthcare regulatory compliance or production readiness.

## Project Structure

```text
careflow/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── backend/
│   ├── src/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── package.json
├── docs/
│   ├── screenshots/
│   └── architecture/
└── README.md
```

## REST API

The Express backend provides endpoints for authentication, user management, leads, patients, appointments, treatments, progress records, payments, and reporting.

**Hosted backend:** https://careflow-i56g.onrender.com

Refer to the backend source code for endpoint definitions, request formats, and authorization requirements.

## Getting Started

### Prerequisites

- Node.js and npm
- Git
- A Supabase project with the required database schema and access policies configured

### 1. Clone the repository

```bash
git clone https://github.com/santhipriyan2007/careflow.git
cd careflow
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
JWT_SECRET=your_secure_random_secret
PORT=5000
```

Start the backend:

```bash
npm run dev
```

Backend: `http://localhost:5000`

### 3. Configure the frontend

In a separate terminal, from the repository root:

```bash
cd frontend
npm install
```

Create a `.env` file inside `frontend/`:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Frontend: `http://localhost:5173`

> Never commit real environment secrets to GitHub. Database initialization and initial account provisioning must match the backend implementation.

## Deployment

| Component | Platform |
| --- | --- |
| React frontend | Vercel |
| Express backend | Render |
| PostgreSQL database | Supabase |

Production environment variables are configured separately on the respective hosting platforms.

## Testing and Validation

The following areas were tested during development:

- Authentication, registration, login, JWT validation, and authorization.
- CRUD operations, form handling, and data validation across core modules.
- Frontend/backend integration, protected navigation, and dashboard visualizations.
- Password hashing, sensitive data handling, and last-admin protection.
- Deployment configuration and production connectivity.

## Engineering Experience

Building CareFlow provided hands-on experience in:

- Designing relational data models for interconnected clinic workflows.
- Developing and integrating REST APIs with a React frontend.
- Implementing authentication and role-based authorization across application layers.
- Debugging routing, database operations, API requests, and deployment configuration.
- Building operational dashboards and deploying a complete full-stack application.

AI-assisted tools were used for learning, exploring implementation approaches, and troubleshooting during development.

## Limitations and Future Improvements

CareFlow is an educational, portfolio-scale application rather than a production clinical information system. It has not undergone clinical validation or healthcare compliance assessment.

Potential improvements include:

- Automated tests and CI/CD pipelines.
- Comprehensive audit logging and granular access permissions.
- Appointment reminders and advanced scheduling.
- Stronger database security policies, monitoring, and recovery workflows.
- Enhanced analytics and scalability.

## Acknowledgements

Developed as a Major Capstone Project during my Web Development Internship with **LaunchED Global**.

## Disclaimer

CareFlow is intended for educational and portfolio demonstration purposes only. It should not be used to store real patient information or support clinical decisions without appropriate security, privacy, regulatory, and operational safeguards.
