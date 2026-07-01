# delay_entry
Centralized Delay Analysis System for Vizag Steel Plant — log, track, and report equipment delays across departments with role-based access control.
# Centralized Delay Analysis System — Vizag Steel Plant

A full-stack web application for capturing and analyzing equipment delays across major departments of Vizag Steel Plant. Built for internal use by operations, mechanical, electrical, and maintenance teams.

## Features

- **Delay Entry** — Log delays with cascading Shop → Equipment → Sub-Equipment dropdowns, start/end time pickers, auto-calculated duration, and agency classification (Operations / Mechanical / Electrical / Shutdown).
- **Delay Reports** — Filter by shop and date range. View data as a sortable table or bar charts grouped by agency and shop.
- **User Management** — Admin-controlled accounts with role-based access (sys_admin, dept_admin, dept_user, ppm_admin, ppm_user).
- **Master Data** — 18 shops, 123 equipment types, and 115 sub-equipment entries pre-loaded from plant records.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite, Tailwind CSS, Recharts, React Hook Form |
| Backend | Node.js 24, Express 5, TypeScript |
| Database | PostgreSQL, Drizzle ORM |
| API | Contract-first OpenAPI (Orval codegen) |
| Auth | Bearer token (localStorage) with role-based middleware |

## Getting Started

### Prerequisites
- Node.js 20+ and pnpm
- PostgreSQL (local instance)

### Setup

1. **Install dependencies**
   ```bash
   pnpm install
