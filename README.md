# Ergani Schedule Manager

A Windows desktop app that checks **planned shifts against the hours staff actually worked** before a company's schedule data goes to **ERGANI**, the Greek Ministry of Labour's employment register.

## The problem

A Greek law made it mandatory for employers to declare their staff's work schedules in ERGANI. If employees work hours that don't match what was declared (overtime, unpaid extra hours, night or Sunday work), the business owner is liable. Checking this by hand across Excel exports is slow and error-prone.

## What the app does

1. Logs in to the ERGANI services with the company's own credentials (entered in the app, never stored in the code) and downloads employee information and the **planned** schedule for a date range.
2. Reads the **actual** clock-in / clock-out records from the company's Excel export.
3. Matches every employee shift by shift and flags differences: extra or missing hours, late starts, early finishes.
4. Calculates **night hours** (22:00–06:00), **Sunday hours** and **public-holiday** hours, including the moving Orthodox Easter holidays.
5. Shows the combined result in a searchable, sortable table grouped per employee, with a summary per person.

Built alone and used in production by **a car repair shop, a security company and two accounting offices**.

## Architecture

```
React + TypeScript UI (Vite, Bootstrap, Tabulator)
        │  Tauri invoke
        ▼
Rust (Tauri) shell ── runs ──► Python backend
                                 ├─ gen_info.py            ERGANI web-services API client (requests)
                                 ├─ schedule.py            planned-schedule download (Selenium)
                                 ├─ preprocess_planned.py  planned shifts  → normalized records
                                 ├─ preprocess_actual.py   actual clocking → normalized records
                                 ├─ combiner.py            match shifts, night/Sunday/holiday hours
                                 └─ summary.py             per-employee totals (pandas)
```

A GitHub Actions workflow (`.github/workflows/release.yml`) builds the installer when a version tag is pushed, and the app checks `update.json` for new versions.

## Development

Requires Node.js 16+, Rust, and Python 3.10+.

```bash
npm install
pip install -r backend/requirements.txt
npm run tauri dev        # run the app
npm run build:windows    # build the Windows installer
```

## Tech

TypeScript · React · Tauri (Rust) · Python · pandas · Selenium · REST API · GitHub Actions
