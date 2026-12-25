# OPTIMIND V5 — Intelligent University Timetabling

Innovation University — Faculty of Computers and Information Technology  
Data Structures Project | Fall 2026 (2026/2027)

## Team members

- Mohamed Hossam Mohamed
- Aly Ahmed Mohamed Nagm
- Mayar Rada Mossad

University IDs are retained in the private examiner submission.

## About

OPTIMIND generates university timetables from academic data, staff availability, student groups, course requirements and eligible rooms. React/Vite provides the interface, Node.js handles the API and SQLite persistence, and a C++17 engine performs conflict-graph construction, sorting, greedy scheduling, repair and randomized search. The independent-generation path is intended to avoid copying the original imported schedule.

## Prerequisites (Windows)

- Node.js 24.x and npm (the backend uses built-in `node:sqlite`).
- A C++17 compiler (`g++` available on PATH).
- A current browser. For offline demonstration, prepare dependencies and the database on both laptops in advance.

## Run the public source

Clone this repository. The public copy omits the university dataset, staff accounts and original reference timetables.

Open the repository root in VS Code. In terminal 1:

```powershell
cd backend
g++ -std=c++17 -O2 scheduler_v3.cpp -o scheduler_v3.exe
if ($LASTEXITCODE -ne 0) { throw 'Engine compilation failed' }
g++ -std=c++17 -O2 scheduler.cpp -o scheduler.exe
if ($LASTEXITCODE -ne 0) { throw 'Legacy engine compilation failed' }
# First run only: create a local administrator and note the printed password.
node create-admin.cjs
$env:PORT = '8081'
node server.cjs
```

In terminal 2, starting from the repository root:

```powershell
cd frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Open `http://127.0.0.1:5173`. Use the locally provisioned administrator account. Credentials must not be written in this README or committed. Select the desired semester, configure staff availability, and generate a timetable. An empty database created by a fresh public clone does not contain the private university dataset; configure demo records before generating.

## Test

From the repository root:

```powershell
node .\Tests\run-engine-tests.cjs '.\backend\scheduler_v3.exe'
```

The supplied reference test log covers 14 synthetic engine tests. The final local acceptance result is separate: run the latest engine installer and record the real three-run result and timings; do not treat reference tests or historical fallback-assisted full coverage as final independent coverage.

## Key paths

- `backend/scheduler_v3.cpp`: core Data Structures implementation.
- `backend/routes/scheduling-v3.cjs`: candidate preparation and engine integration.
- `backend/routes/staff-availability.cjs`: availability constraints.
- `backend/database/db.cjs`: SQLite schema and persistence.
- `frontend/src`: React interface.

## Public repository

Actual GitHub URL: https://github.com/mo7amedalsony2911-ops/OPTIMIND

Never publish live databases, secrets, real staff accounts, university spreadsheets, private rosters or unapproved screenshots. The public staging copy is for inspection; source assets and hard-coded defaults may also contain private data. Review them before uploading. See `SUBMISSION-CHECKLIST.txt`.
