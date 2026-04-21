# University Timetable Generator

<p align="center">
	<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=24&pause=1200&color=1D4ED8&center=true&vCenter=true&width=980&lines=MERN+%2B+SWI-Prolog+CLP(FD)+Powered+University+Timetabling;Conflict-Free+%7C+Capacity-Aware+%7C+Scalable+Generation;From+Manual+Spreadsheets+to+Deterministic+Scheduling" alt="Typing banner" />
</p>

<p align="center">
	<img src="https://img.shields.io/badge/Frontend-React%20%2B%20Vite-2563EB?style=for-the-badge" alt="Frontend badge" />
	<img src="https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-0F172A?style=for-the-badge" alt="Backend badge" />
	<img src="https://img.shields.io/badge/Database-MongoDB-16A34A?style=for-the-badge" alt="Database badge" />
	<img src="https://img.shields.io/badge/Solver-SWI--Prolog%20CLP(FD)-7C3AED?style=for-the-badge" alt="Solver badge" />
</p>

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:1E3A8A,100:60A5FA&section=footer" alt="Animated divider" />
</p>

An end-to-end academic timetable automation platform built with MERN and SWI-Prolog CLP(FD).

This system replaces manual spreadsheet scheduling with deterministic, constraint-driven timetable generation for programs, years, sections, courses, teachers, rooms, and time slots.

## Quick Navigation

- [Why this project](#why-this-project)
- [Core Features](#core-features)
- [Tech Stack](#tech-stack)
- [Architecture Overview](#architecture-overview)
- [Local Setup](#local-setup)
- [Generation Workflow](#generation-workflow)
- [Prolog Integration Details](#prolog-integration-details)
- [Common Issues and Fixes](#common-issues-and-fixes)

## Why this project

University timetabling is a high-complexity constraint satisfaction problem.
As institutions grow, manual planning creates:

- Teacher and room clashes
- Capacity violations
- High rework overhead
- Poor scalability

This project solves that by combining:

- MERN as orchestration, persistence, and UI
- Prolog CLP(FD) as the optimization and constraint engine

## Core Features

- Role-based access:
	- Admin
	- Faculty
	- Student
- Infrastructure management:
	- Programs, academic years, sections, rooms, teachers
- Curriculum management:
	- Courses with theory and lab session splits
- Assignment mapping:
	- Course to section to teacher pools
- Solver-driven generation:
	- Draft generation for selected Program + Year scope
	- Analytics and health metrics for each draft
- Publish lifecycle:
	- Publish selected draft to active timetable
- Timetable consumption:
	- Admin global view
	- Faculty and student personalized views

## Tech Stack

### Frontend
- React
- React Router
- Axios
- Vite

### Backend
- Node.js
- Express
- MongoDB + Mongoose
- JWT authentication

### Solver
- SWI-Prolog
- CLP(FD) for hard constraints and search

## Architecture Overview

1. Admin triggers generation from the Solver UI.
2. Backend aggregates active data from MongoDB.
3. Backend builds Prolog facts dynamically.
4. Backend launches SWI-Prolog as a child process.
5. Prolog solves timetable constraints and returns JSON.
6. Backend stores result as draft(s) and exposes analytics.
7. Admin publishes a draft to the Timetable collection.

## Repository Structure

		University-Timetable-Generator/
		├── mern-app/
		│   ├── client/                  # React app
		│   └── server/                  # Express API + Mongo integration
		│       ├── src/controllers/
		│       ├── src/models/
		│       ├── src/routes/
		│       ├── src/services/
		│       └── src/seeds/
		├── prolog-engine/               # Constraint solver modules
		│   ├── solver.pl
		│   ├── domain.pl
		│   ├── constraints.pl
		│   ├── heuristics.pl
		│   ├── output.pl
		│   └── tests/
		├── TimeTable Integration Contract.md
		└── Developer Setup & Implementation Guide.md

## Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)
- SWI-Prolog 8+ (recommended 10+)

Windows note:
In PowerShell, use npm.cmd instead of npm to avoid script policy issues.

## Local Setup

### 1) Install dependencies

		cd mern-app/server
		npm.cmd install

		cd ../client
		npm.cmd install

### 2) Configure backend environment

Create file:

		mern-app/server/.env

Add:

		PORT=5000
		MONGO_URI=mongodb://127.0.0.1:27017/uni-timetable-gen
		JWT_SECRET=dev_secret_123
		PROLOG_ENGINE_PATH=C:/Program Files/swipl/bin/swipl.exe

Important:
- PROLOG_ENGINE_PATH should point to the executable path on Windows.
- If SWI-Prolog is on PATH, this can be set to swipl.

### 3) Seed sample data

		cd mern-app/server
		npm.cmd run seed

### 4) Start backend

		cd mern-app/server
		npm.cmd run start

Health check:

		http://localhost:5000/health

### 5) Start frontend

		cd mern-app/client
		npm.cmd run dev

Open the local URL printed by Vite (usually http://localhost:5173).

## Default Login (Seeded)

- Admin:
	- Username: admin
	- Password: password123

Seed also creates professor and student users.

## Generation Workflow

1. Login as Admin.
2. Ensure programs, years, sections, rooms, teachers, courses, and assignments are available.
3. Open Solver tab.
4. Select Program and Year.
5. Generate drafts.
6. Review analytics and diagnostics.
7. Publish selected draft.
8. View final timetable in Timetable page.

## Prolog Integration Details

Backend service:

- mern-app/server/src/services/prologService.js

Responsibilities:

- Write temporary facts file
- Execute solver command
- Parse JSON output
- Map solver response to draft format
- Cleanup temporary files

Solver modules:

- prolog-engine/solver.pl: orchestration and labeling strategy
- prolog-engine/domain.pl: variable/domain construction
- prolog-engine/constraints.pl: hard constraints
- prolog-engine/heuristics.pl: scoring
- prolog-engine/output.pl: JSON serialization

## Main Constraints Enforced

- No teacher double-booking
- No room double-booking
- Section-time clash prevention
- Room type and capacity compliance
- Teacher max-hours limits
- Teacher and room unavailability
- Allowed-teacher pool constraints
- Lunch window protection
- Teacher and section fatigue constraints

## Common Issues and Fixes

### 1) Error: swipl not recognized

Cause:
SWI-Prolog not on PATH or wrong executable path.

Fix:
- Install SWI-Prolog 10+
- Set PROLOG_ENGINE_PATH in mern-app/server/.env to full executable path

### 2) Error: old Prolog version issues (library or syntax failures)

Cause:
Legacy SWI-Prolog (for example 6.x) is incompatible.

Fix:
- Upgrade to modern SWI-Prolog (10+ recommended)

### 3) Vite dependency cache error (deps rename ENOENT)

Fix:
- Stop all running Vite processes
- Delete mern-app/client/node_modules/.vite
- Restart frontend with npm.cmd run dev

### 4) Backend starts but MONGO_URI missing

Fix:
- Ensure mern-app/server/.env exists
- Add MONGO_URI and restart backend

## API Highlights

Auth and users:

- POST /api/login
- POST /api/users
- GET /api/users

Generation lifecycle:

- GET /api/generation/active
- POST /api/generate-drafts
- GET /api/drafts/:id
- POST /api/publish/:draftId/:optionIndex
- GET /api/drafts/pending/summary
- DELETE /api/drafts/pending/clear

Generic entities:

- GET /api/:entity
- POST /api/:entity
- PUT /api/:entity/:id
- DELETE /api/:entity/:id

## Security and Operations Notes

- Keep JWT_SECRET private in production.
- Use environment-specific MongoDB credentials.
- Restrict CORS origin in production deployment.
- Monitor solver timeout behavior for larger datasets.

## Future Enhancements

- Multi-option draft comparison UI with side-by-side diffs
- Advanced optimization weights per department
- Export to PDF/Excel
- Academic calendar and holiday-aware scheduling
- Conflict explanation engine for unscheduled sessions

## License

Add your preferred license (MIT/Apache-2.0/etc.) before public release.

## Acknowledgments

- SWI-Prolog community
- MERN open-source ecosystem
- Academic timetabling and CLP(FD) research foundations
