# TaskFlow AI — AI-Powered Task & Productivity Manager

A full-stack MERN application for managing tasks, tracking progress and getting AI help to write task descriptions or break big tasks into actionable steps.

> **Built for:** [SyncSaS Technologies](https://github.com/REPLACE-WITH-SYNCSAS-ORG) — _replace this link with the organization URL given in the assignment form._

- **Repository:** https://github.com/REPLACE-WITH-YOUR-USERNAME/taskflow-ai
- **Live demo:** _add URL if deployed_
- **Screenshots / recording:** see `docs/screenshots/` _(add yours)_

## Features
- Register / login with JWT authentication; protected routes on both client and server
- Full task CRUD with **priority, status, deadline, category** and **subtasks**
- **Search**, **filter** (status / priority / category) and **sort** (date, due date, priority, title)
- Dashboard **statistics**: totals, completion %, overdue, due-soon, breakdown by priority and category
- **AI assistant**: generate a task description, or break a task into steps and add the chosen ones as subtasks
- Loading, empty and error states everywhere; optimistic updates for status/subtask changes
- Responsive layout (mobile → desktop) with automatic light/dark theme

## Tech stack
| Layer | Tech |
|---|---|
| Frontend | React 18, Vite, React Router, plain CSS |
| Backend | Node.js, Express 4, Mongoose |
| Database | MongoDB |
| Auth | JWT + bcryptjs |
| Validation | Zod |
| Security | helmet, CORS allow-list, express-rate-limit |
| AI | Anthropic Messages API (with built-in mock fallback) |

## Getting started

**Prerequisites:** Node.js ≥ 18, a MongoDB instance (local or Atlas).

```bash
git clone https://github.com/REPLACE-WITH-YOUR-USERNAME/taskflow-ai.git
cd taskflow-ai

# 1. API
cd server
cp .env.example .env        # then edit values
npm install
npm run dev                 # http://localhost:5000

# 2. Client (new terminal)
cd client
cp .env.example .env
npm install
npm run dev                 # http://localhost:5173
```

### Environment variables
See `.env.example` (root, summary), `server/.env.example` and `client/.env.example`.

| Variable | Where | Purpose |
|---|---|---|
| `MONGODB_URI` | server | MongoDB connection string (**required**) |
| `JWT_SECRET` | server | Secret used to sign tokens (**required**) |
| `JWT_EXPIRES_IN` | server | Token lifetime, default `7d` |
| `CLIENT_ORIGIN` | server | Allowed CORS origin(s), comma separated |
| `ANTHROPIC_API_KEY` | server | Optional. Empty = **mock AI mode** |
| `AI_MODEL` | server | Model name for real AI calls |
| `VITE_API_URL` | client | API base URL including `/api` |

Secrets are only read from environment variables; `.env` is git-ignored.

### AI: real vs mock
- **With** `ANTHROPIC_API_KEY`: requests go server-side to Anthropic's Messages API (the key never reaches the browser).
- **Without** a key: `services/aiService.js` returns deterministic template output and the UI shows a **“Mock mode”** badge. This keeps the app fully usable and testable offline.

## Project structure
```
taskflow-ai/
├── server/src/
│   ├── config/        env loading + DB connection
│   ├── models/        User, Task (Mongoose schemas)
│   ├── routes/        thin route definitions
│   ├── controllers/   request handlers (auth, tasks, ai)
│   ├── middleware/    auth (JWT), validate (Zod), errorHandler
│   ├── services/      aiService (real + mock providers)
│   ├── utils/         Zod schemas, AppError, asyncHandler
│   ├── app.js         Express app (middleware + routes)
│   └── server.js      bootstrap
├── client/src/
│   ├── api/           fetch wrapper + endpoint functions
│   ├── context/       AuthContext
│   ├── pages/         Login, Register, Dashboard
│   ├── components/    TaskCard, TaskModal, AiAssistant, Filters, StatsPanel, …
│   └── utils/         formatting helpers / constants
└── docs/API.md        endpoints + database schema
```

## Architecture & technical decisions
- **Layered backend** (routes → controllers → models/services). Routes only declare paths and middleware, controllers hold request logic, and the AI provider sits behind a service so it can be swapped or mocked without touching controllers.
- **Ownership enforced at the query level.** Every task query includes `user: req.user._id`, so users can never read or modify others’ tasks (a foreign id returns 404, not 403, which avoids leaking existence). `user` is not in the update schema, so it can’t be reassigned.
- **Validation with Zod at the edge.** Bodies, queries and params are validated and coerced before reaching controllers; failures return a uniform `{message, details[]}` shape that the UI maps onto form fields.
- **Centralised error handling.** `AppError` + `asyncHandler` + one error middleware; Mongoose cast/duplicate/validation errors are mapped to proper status codes, and 500 details are hidden in production.
- **Security:** bcrypt (12 rounds), password `select: false`, identical login failure message, helmet headers, CORS allow-list, 50 kb body limit, rate-limits on auth and AI routes, regex input escaped in search.
- **Embedded subtasks** (not a separate collection): always accessed with their parent, so one read/write and atomic updates.
- **Statistics via MongoDB aggregation** so counts stay correct regardless of pagination or active filters.
- **AI output is a suggestion, not a mutation.** Descriptions fill the form field; steps are shown as a checklist the user confirms before they become subtasks. Model output is parsed defensively (JSON fences stripped, shape checked, length-capped) and provider errors/timeouts become friendly 502/504 messages.
- **Frontend:** small reusable components, a single `api/client.js` that handles tokens, network failures and automatic logout on 401, debounced search, optimistic updates with rollback.
- **Trade-offs / future work:** JWT is stored in `localStorage` (simple; an httpOnly-cookie + CSRF setup would be more XSS-resistant); no refresh tokens; priority/due-date sorting is done in memory per user; no automated tests yet (Jest + Supertest for the API would be the next step).

## AI tools & external APIs used
- **Anthropic Messages API** — runtime AI feature (optional, mock fallback).
- **AI coding assistant (Claude)** — used to help scaffold and draft code; all code was reviewed and is understood by the author.
- Libraries: see `package.json` in `server/` and `client/`.

## Independent work confirmation
I confirm that this project was independently implemented by me, that no existing project or template was copied, and that I can explain every part of the code.

## License
MIT
