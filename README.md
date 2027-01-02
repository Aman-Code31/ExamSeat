<div align="center">

# ExamSeat AI

### Intelligent Examination Seating Arrangement and Management System

An intelligent, constraint-driven examination seating platform designed to improve examination management through automated allocation, optimization and interactive visualization.

![Status](https://img.shields.io/badge/Status-Under_Development-orange?style=for-the-badge)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![OR-Tools](https://img.shields.io/badge/Google_OR_Tools-4285F4?style=for-the-badge&logo=google&logoColor=white)

</div>

---

## Project Overview

ExamSeat AI is a proposed intelligent examination management
system designed to automate and optimize seating arrangements
for universities, colleges and educational institutions.

Unlike traditional manual or spreadsheet-based seating systems,
ExamSeat AI will utilize constraint satisfaction, greedy algorithms
and mathematical optimization to generate feasible, efficient
and adaptable examination seating arrangements.

The platform aims to reduce administrative workload, minimize
seating conflicts, improve classroom utilization and reduce
opportunities for unfair collaboration.

> Project Status: Initial development stage.
> The features described below represent the planned implementation.

---

## Problem Statement

Traditional examination seating systems face several challenges:

- Time-consuming manual seat allocation
- Duplicate student assignments
- Same-subject students sitting next to each other
- Inefficient classroom utilization
- Examination scheduling conflicts
- Difficulty managing accessibility requirements
- Last-minute classroom changes
- Lack of centralized examination management
- Limited analytics and reporting

ExamSeat AI proposes an automated solution using intelligent
optimization and configurable examination policies.

---

## What Makes ExamSeat AI Different?

| Traditional Seating System | ExamSeat AI |
|----------------------------|-------------|
| Manual seat allocation | Automated constraint-based allocation |
| Fixed seating patterns | Optimized seating arrangements |
| Random subject separation | Adjacency-based optimization |
| Manual conflict detection | Automatic constraint validation |
| Static classroom layouts | Interactive classroom visualization |
| Full regeneration on changes | Stable emergency reallocation |
| Basic spreadsheet reports | Analytical dashboards and reports |
| Limited user access | Role-based access control |
| No algorithm evaluation | Greedy vs CP-SAT benchmarking |
| Manual faculty allocation | Intelligent invigilator scheduling |

---

## Intelligent Seating Example

### Traditional Seating

```text
A  A  A  A
B  B  B  B
C  C  C  C
D  D  D  D
```

Same-subject adjacency pairs: 12

### Illustrative Optimized Seating

```text
A  B  C  D
B  C  D  A
C  D  A  B
D  A  B  C
```

Same-subject adjacency pairs: 0

Each letter represents an examination subject.

This example illustrates horizontal and vertical subject
separation. Actual optimization results will depend on
student distribution, classroom geometry and constraints.

---

## Planned Key Features

### Administrator Dashboard

- Student management
- Department and course management
- Subject management
- CSV and Excel dataset import
- Examination scheduling
- Classroom management
- Custom classroom dimensions
- Automated seating generation
- Seating arrangement approval
- Interactive seat visualization
- Emergency reallocation
- Analytics dashboard
- PDF and Excel report generation
- Allocation history and audit logs

### Student Portal

- Secure authentication
- Personal examination timetable
- Assigned classroom details
- Seat number information
- Building and floor information
- Examination instructions
- Updated seating arrangements

### Faculty and Invigilator Portal

- Faculty availability management
- Invigilation duty allocation
- Assigned classroom information
- Attendance management
- Workload balancing
- Examination conflict detection

### Intelligent Optimization Engine

- Greedy algorithm
- Constraint Satisfaction Problem modeling
- Google OR-Tools CP-SAT
- Same-subject adjacency optimization
- Capacity optimization
- Accessibility constraints
- Dynamic seat reallocation
- Independent allocation validation

---

## System Architecture

```mermaid
flowchart TD
    A[Admin] --> D[React TypeScript Frontend]
    B[Student] --> D
    C[Faculty] --> D

    D --> E[FastAPI Backend]

    E --> F[Authentication and RBAC]
    E --> G[Examination Management]
    E --> H[Optimization Engine]
    E --> I[Reports and Analytics]

    H --> J[Greedy Algorithm]
    H --> K[CP-SAT Solver]

    J --> L[Allocation Validator]
    K --> L

    L --> M[Approved Seating Plan]

    F --> N[(PostgreSQL)]
    G --> N
    I --> N
    M --> N
```

---

## Technology Stack

| Category | Technology |
|----------|------------|
| Frontend | React.js, TypeScript, Vite |
| Styling | Tailwind CSS, shadcn/ui |
| Animation | Framer Motion |
| Visualization | Recharts, Lucide Icons |
| State Management | Zustand, TanStack Query |
| Backend | Python, FastAPI |
| Database | PostgreSQL, Supabase |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Optimization | Google OR-Tools CP-SAT |
| Data Processing | Pandas, NumPy |
| Authentication | JWT, Argon2 |
| API Testing | Postman, Swagger |
| Automated Testing | Pytest, Playwright |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Version Control | Git and GitHub |

---

## Algorithms and Optimization

### 1. Greedy Algorithm

The greedy algorithm will serve as the baseline
seating allocation approach.

Algorithm workflow:

1. Validate student and classroom information.
2. Prioritize students with restrictive requirements.
3. Identify available compatible seats.
4. Evaluate local adjacency and room usage.
5. Assign the lowest-cost available seat.
6. Independently validate the allocation.

### 2. Constraint Satisfaction and CP-SAT

The seating problem is represented using binary
decision variables.

```text
x[s,p] = 1, if student s is allocated to seat p
x[s,p] = 0, otherwise
```

#### Hard Constraints

These constraints must always be satisfied.

- Each eligible student must receive exactly one seat.
- A seat cannot be assigned to multiple students.
- Classroom capacity cannot be exceeded.
- Blocked seats cannot be allocated.
- Unavailable classrooms cannot be used.
- Approved accessibility requirements must be satisfied.
- Examination scheduling conflicts must be detected.

#### Soft Constraints

These constraints will be optimized where feasible.

- Minimize same-subject adjacency.
- Minimize unnecessary classroom usage.
- Balance classroom occupancy.
- Reduce avoidable seat changes during reallocation.

### Objective Function

```text
Minimize:

Z = W1 × Same Subject Adjacency
  + W2 × Classrooms Used
  + W3 × Occupancy Imbalance
  + W4 × Avoidable Seat Changes
```

The weights represent configurable optimization priorities.

### 3. Dynamic Reallocation

When a classroom becomes unavailable, the system will:

1. Identify affected students.
2. Calculate remaining classroom capacity.
3. Preserve existing valid seat assignments where possible.
4. Generate a new feasible seating arrangement.
5. Display changes for administrator approval.
6. Publish updated seating information.

---

## Database Architecture

```mermaid
erDiagram
    DEPARTMENT ||--o{ COURSE : contains
    COURSE ||--o{ STUDENT : enrolls
    STUDENT ||--o{ ENROLLMENT : has
    SUBJECT ||--o{ ENROLLMENT : includes
    SUBJECT ||--o{ EXAMINATION : examined_in
    EXAM_SESSION ||--o{ SESSION_EXAM : schedules
    EXAMINATION ||--o{ SESSION_EXAM : included_in
    ROOM ||--o{ SEAT : contains
    ROOM ||--o{ SESSION_ROOM : available_in
    EXAM_SESSION ||--o{ SESSION_ROOM : permits
    EXAM_SESSION ||--o{ ALLOCATION_RUN : generates
    ALLOCATION_RUN ||--o{ ALLOCATION : contains
    STUDENT ||--o{ ALLOCATION : receives
    SEAT ||--o{ ALLOCATION : assigned_in
    FACULTY ||--o{ INVIGILATOR_ASSIGNMENT : receives
    EXAM_SESSION ||--o{ INVIGILATOR_ASSIGNMENT : requires
    ROOM ||--o{ INVIGILATOR_ASSIGNMENT : covered_by
```

### Proposed Database Tables

- users
- roles
- students
- faculty
- departments
- courses
- subjects
- enrollments
- examinations
- exam_sessions
- session_exams
- classrooms
- seats
- session_rooms
- allocation_constraints
- allocation_runs
- seat_allocations
- invigilator_assignments
- attendance
- notifications
- audit_logs

---

## Proposed Project Structure

```text
ExamSeat-AI/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── features/
│   │   ├── layouts/
│   │   ├── api/
│   │   ├── hooks/
│   │   ├── stores/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── optimizer/
│   │   │   ├── greedy.py
│   │   │   ├── cp_sat.py
│   │   │   └── validator.py
│   │   ├── security/
│   │   ├── database/
│   │   └── main.py
│   ├── alembic/
│   ├── tests/
│   └── requirements.txt
│
├── docs/
├── e2e/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

---

## Getting Started

The following commands are intended for the initial
project scaffold. Additional configuration will be
documented as development progresses.

### Clone Repository

```bash
git clone https://github.com/aryanassit/ExamSeat-AI.git

cd ExamSeat-AI
```

### Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### Backend Setup (Windows PowerShell)

```powershell
cd backend

python -m venv venv

.\venv\Scripts\Activate.ps1

pip install -r requirements.txt

uvicorn app.main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

Swagger API Documentation:

```text
http://127.0.0.1:8000/docs
```

---

## Environment Variables

Planned backend configuration:

```env
DATABASE_URL=your_postgresql_connection_string
SECRET_KEY=your_secure_secret_key
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Planned frontend configuration:

```env
VITE_API_URL=http://localhost:8000
```

Never commit real credentials or secret keys to GitHub.

---

## Planned API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /auth/login | Authenticate user |
| GET | /students | Retrieve students |
| POST | /students | Add student |
| POST | /students/import | Import student records |
| GET | /rooms | Retrieve classrooms |
| POST | /rooms | Create classroom |
| POST | /sessions | Create examination session |
| POST | /sessions/{id}/allocation-runs | Generate seating |
| GET | /allocation-runs/{id} | View allocation |
| POST | /allocation-runs/{id}/publish | Publish seating plan |
| GET | /me/seating | Retrieve personal seating |
| GET | /me/duties | Retrieve invigilation duties |
| GET | /analytics | Retrieve analytics |

---

## Performance Evaluation

The system will compare the Greedy Algorithm
and CP-SAT optimization using synthetic datasets.

| Number of Students | Evaluation Objective |
|-------------------|----------------------|
| 100 | Basic functional correctness |
| 500 | Multi-classroom allocation |
| 1,000 | Optimization performance |
| 5,000 | Scalability testing |

### Evaluation Metrics

- Execution time
- Hard constraint violations
- Allocation completeness
- Same-subject adjacency
- Classroom utilization
- Number of classrooms used
- Forced and avoidable seat changes
- Solver status and objective value

Actual benchmark results will be added after implementation.

---

## Three-Month Development Roadmap

### Month 1 — Foundation

- [ ] Repository initialization
- [ ] Frontend initialization
- [ ] Backend initialization
- [ ] Database configuration
- [ ] Database schema design
- [ ] Authentication and authorization
- [ ] Administrator dashboard
- [ ] Student and classroom management
- [ ] Greedy seating allocation

### Month 2 — Intelligent Optimization

- [ ] Google OR-Tools integration
- [ ] CP-SAT optimization engine
- [ ] Constraint management
- [ ] Interactive classroom layouts
- [ ] Dynamic seating reallocation
- [ ] Student portal
- [ ] Faculty portal
- [ ] Invigilator scheduling

### Month 3 — Testing and Deployment

- [ ] Analytics dashboard
- [ ] PDF and Excel reports
- [ ] Algorithm benchmarking
- [ ] Unit testing
- [ ] Integration testing
- [ ] Security testing
- [ ] Docker configuration
- [ ] GitHub Actions CI/CD
- [ ] Cloud deployment
- [ ] Final documentation

---

## Security and Privacy

- Role-based access control
- Secure password hashing
- JWT authentication
- Input validation
- Environment variable management
- API authorization
- Database integrity constraints
- Versioned seating arrangements
- Audit logging
- Protection of student information

---

## Future Enhancements

- QR-based attendance verification
- Automated examination notifications
- Multi-campus examination management
- Student mobile application
- University ERP integration
- Examination timetable optimization
- Historical resource utilization analytics

---

## Limitations

ExamSeat AI is an optimization-based system rather than
a trained machine-learning model.

The system does not guarantee the prevention of cheating
or a globally optimal allocation within every solver time limit.
Actual results depend on classroom availability, institutional
constraints and the quality of input data.

---

## Developer

<div align="center">

### Aryan Sharma

B.Tech — Computer Science and Engineering

K.R. Mangalam University

[![GitHub](https://img.shields.io/badge/GitHub-aryanassit-181717?style=for-the-badge&logo=github)](https://github.com/aryanassit)

</div>

---

## References

- [Google OR-Tools](https://developers.google.com/optimization)
- [FastAPI](https://fastapi.tiangolo.com/)
- [React](https://react.dev/)
- [PostgreSQL](https://www.postgresql.org/)
- [Supabase](https://supabase.com/)

---

<div align="center">

**ExamSeat AI — Smarter Seating. Better Examination Management.**

If you find this project interesting, consider starring the repository.

</div>
