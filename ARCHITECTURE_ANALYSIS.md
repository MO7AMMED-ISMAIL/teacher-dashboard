# Teacher Dashboard — Architecture Analysis

> Full-stack analysis of the `teacher-backend` (Node/Express/MongoDB) and `teacher-front` (React 19/MUI/Redux) applications.
> Date: 2026-04-19

---

## 1. Executive Summary

The project is a **role-based school management system** with two clients:
- **Dashboard (web)** — for `admin` and `teacher`.
- **Mobile** — for `student` and `teacher`.

Currently, only the **web dashboard frontend** and a **minimal Express backend (auth-only)** exist. The codebase is a well-structured **early-stage MVP / scaffold**: good patterns, clear separation of concerns, but the business domain (classes, assignments, reports) is **not yet connected to the backend** — the frontend uses hard-coded mock data, and the login flow is faked in the client.

**Maturity:** ~20% — infrastructure & auth skeleton done; domain layer missing on both sides.

---

## 2. High-Level Architecture

```
┌────────────────────────┐         ┌─────────────────────────┐
│  teacher-front (React) │  HTTP   │  teacher-backend (API)  │
│  - MUI + Redux Toolkit │ ──────▶ │  - Express + Mongoose   │
│  - react-router v7     │  JWT    │  - JWT auth             │
│  - axios instance      │         │  - MongoDB (Mongoose 8) │
└────────────────────────┘         └─────────────────────────┘
         ▲                                     │
         │                                     ▼
   localStorage                            MongoDB
   (redux-persist)                    (single User collection)
```

**Planned but not implemented:** mobile app (backend already has `/api/auth/mobile/login` endpoint reserved).

---

## 3. Backend Analysis — `teacher-backend/`

### 3.1 Tech Stack
| Concern | Choice |
|---|---|
| Runtime | Node.js + Express 4.18 |
| DB / ODM | MongoDB + Mongoose 8 |
| Auth | JWT (`jsonwebtoken` 9) + `bcryptjs` (12 rounds) |
| Security | `helmet`, `cors` (whitelist `localhost:3000/3001`), `express-rate-limit` (20/15min on `/api/auth`) |
| Validation | `express-validator` 7 |
| Logging | `morgan` (dev/combined) |
| Dev | `nodemon` |

### 3.2 Folder Structure
```
src/
├── app.js                  # Express bootstrap & middleware chain
├── server.js               # Entry — DB connect → listen + graceful shutdown
├── config/
│   ├── db.js               # Mongoose connection
│   └── jwt.js              # Dual-secret config (defined but UNUSED)
├── controllers/
│   └── authController.js   # dashboardLogin / mobileLogin / register / getMe / logout
├── models/
│   └── User.js             # Single schema: admin | teacher | student
├── routes/
│   ├── index.js            # Mounts /api/auth (other routes scaffolded only)
│   └── authRoutes.js
├── middlewares/
│   ├── authMiddleware.js   # JWT verify + isAdmin / isTeacher / isStudent / isAdminOrTeacher
│   ├── errorMiddleware.js  # notFound + global errorHandler (Mongoose + JWT aware)
│   └── validateMiddleware.js
├── validations/
│   └── authValidation.js
└── utils/
    ├── generateToken.js    # UNUSED
    ├── response.js         # UNUSED
    └── seed.js             # DB seed script
```

### 3.3 Auth Flow (current capability)
- **POST `/api/auth/dashboard/login`** → `admin` or `teacher` only, 7-day JWT.
- **POST `/api/auth/mobile/login`** → `student` or `teacher` only, 30-day JWT.
- **POST `/api/auth/register`** → **open signup, any role** (see red flag).
- **GET `/api/auth/me`** (protected).
- **POST `/api/auth/logout`** (stateless — client discards).

Password hashed in a `pre('save')` hook on the User model; `password` is `select: false` and removed from `toJSON()`.

### 3.4 Data Model (only one so far)
`User` fields: `name, email, password, role(enum), isActive, subject, department, grade, studentId, phone, avatar, lastLogin` + timestamps.
**No relations defined yet** (Course/Class/Assignment do not exist).

### 3.5 What's Good
- Clean MVC separation (routes → validation → controller → model).
- Error middleware understands Mongoose `ValidationError`, duplicate-key, `CastError`, and JWT errors.
- Graceful shutdown on `SIGINT`, `unhandledRejection`, `uncaughtException`.
- Security middleware stacked in correct order.

### 3.6 Red Flags (Backend)
| # | Severity | Issue | Location |
|---|---|---|---|
| B1 | **CRITICAL** | Code reads `process.env.SECRETKEY` but `.env` defines `JWT_SECRET` → auth will break outside defaults. | `authController.js:51, 112, 158` |
| B2 | HIGH | `/register` is **public** and accepts any `role` → anyone can self-promote to admin. | `routes/authRoutes.js:20` |
| B3 | MEDIUM | `config/jwt.js` defines a dual-secret design but is never imported. Mobile & dashboard tokens share the same secret. | `config/jwt.js` |
| B4 | MEDIUM | `utils/response.js` and `utils/generateToken.js` exist but are never used → inconsistent response shapes. | `utils/*` |
| B5 | LOW | `authMiddleware.updateData` uses loose `==`. | `authMiddleware.js:64` |
| B6 | LOW | No account-lockout / failed-login counter (only IP rate limit). | — |
| B7 | LOW | Register endpoint not separately rate-limited (relies on `/api/auth` global limiter). | `app.js:34-41` |
| B8 | LOW | No `changePassword` endpoint, no email verification. | — |
| B9 | LOW | Entire domain (classes, assignments, reports) is missing — only `User` exists. | — |

---

## 4. Frontend Analysis — `teacher-front/`

### 4.1 Tech Stack
| Concern | Choice |
|---|---|
| Framework | React **19.2** |
| Build | Create React App (`react-scripts` 5) |
| UI | Material-UI 7 + `@emotion` (no Tailwind) |
| State | Redux Toolkit 2 + `redux-persist` (localStorage) |
| Routing | `react-router-dom` **7** (nested `Outlet` + lazy routes) |
| HTTP | `axios` with request + response interceptors |
| Forms | `react-hook-form` + `zod` via `@hookform/resolvers` |
| Icons | `@mui/icons-material` + `react-icons` |

### 4.2 Folder Structure
```
src/
├── api/axiosInstance.js         # Base URL, Bearer injection, 401/403 handling
├── auth/ProtectedRoute.jsx      # Role-aware route guard
├── component/
│   ├── comman/                  # typo: should be "common"
│   │   ├── NotFound.jsx
│   │   └── Table.jsx            # Reusable paginated table
│   └── layouts/
│       ├── AdminLayout.jsx      # AppBar + Drawer + Outlet
│       └── TeacherLayout.jsx
├── pages/
│   ├── admin/      # Dashboard, Teachers, Students, Reports, Settings
│   ├── auth/       # LoginPage
│   └── teacher/    # Dashboard, Classes, Assignments, Schedule, Profile
├── routes/AppRoutes.jsx         # Centralised lazy-loaded routing
├── store/
│   ├── store.js                 # configureStore + persist (whitelist: user, token, isAuthenticated)
│   └── slices/authSlice.js      # setCredentials / logout + selectors
├── theme/theme.js               # Indigo/cyan palette, Nunito font, component overrides
├── validation/authSchema.js     # Zod login schema
├── App.js                       # Provider → PersistGate → Router → Theme → AppRoutes
└── index.js
```

### 4.3 Routing Map
```
/                  → RootRedirect (role-aware)
/login             → LoginPage (public)

/admin/*           → AdminLayout  (ProtectedRoute role="admin")
  /admin, /teachers, /students, /reports, /settings

/teacher/*         → TeacherLayout (ProtectedRoute role="teacher")
  /teacher, /classes, /assignments, /schedule, /profile

*                  → NotFound
```
All pages are code-split with `React.lazy` + `Suspense`.

### 4.4 State / Auth Flow
- Redux `auth` slice = `{ user, token, isAuthenticated }`, persisted to `localStorage` by `redux-persist`.
- `axiosInstance` reads token from the store on every request.
- Response interceptor: **401** → dispatch `logout()` + redirect to `/login`; **403** → redirect to `/`.
- `ProtectedRoute` checks `isAuth` + role before rendering nested `Outlet`.

### 4.5 Styling / UX
- MUI theme with indigo/cyan palette, Nunito font, rounded cards/buttons.
- Responsive drawer (permanent ≥ `sm`, temporary on `xs`).
- **No i18n / no RTL** — all strings hard-coded in English.

### 4.6 What's Good
- Clean, role-scoped routing with lazy loading.
- Axios + Redux interceptors give a single place to handle auth errors.
- Zod-validated login form (the only form wired to validation).
- Theme-driven consistent look across pages.

### 4.7 Red Flags (Frontend)
| # | Severity | Issue | Location |
|---|---|---|---|
| F1 | **CRITICAL** | Login is **fake** — hard-coded user + expired JWT; real API call commented out. | `pages/auth/LoginPage.jsx:34-42` |
| F2 | HIGH | Every page renders **mock data arrays**; nothing hits the backend. | all `pages/**` |
| F3 | HIGH | JWT stored in `localStorage` via `redux-persist` → XSS-exposed. | `store/store.js:17-23` |
| F4 | MEDIUM | No JWT decode/expiry check on the client; no refresh-token logic. | `api/axiosInstance.js` |
| F5 | MEDIUM | No API service layer — only raw `axiosInstance`; no `services/auth.js`, `services/classes.js`, etc. | `api/` |
| F6 | MEDIUM | No error boundary; no loading/skeleton state in pages or the reusable `Table`. | — |
| F7 | MEDIUM | `Settings` / `Profile` forms have "edit mode" but no submit handler and no validation. | `pages/admin/AdminSettings.jsx`, `pages/teacher/TeacherProfile.jsx` |
| F8 | LOW | Folder typo `component/comman/` should be `common`. Folder is also named `component` (singular). | `src/component/comman/` |
| F9 | LOW | Role strings scattered as magic strings (`"admin"`, `"teacher"`). | many |
| F10 | LOW | `public/index.html` title still "React App". | `public/index.html` |
| F11 | LOW | No tests despite `@testing-library/*` being installed. | — |
| F12 | LOW | Layouts are monolithic (~110 lines); could be split into Header + Sidebar + `useNav`. | `component/layouts/*` |

---

## 5. Full-Stack Integration Gaps

The contract between frontend and backend is **not yet aligned**:

| Concern | Frontend expects | Backend provides | Status |
|---|---|---|---|
| Login endpoint | `/auth/login` (commented out) | `/api/auth/dashboard/login` | **Mismatch** — FE must call `/auth/dashboard/login` (baseURL already includes `/api`) |
| Response shape | `res.data.user`, `res.data.token` | `{ data: { token, user } }` | **Mismatch** — FE will read `undefined` |
| Auth header | `Authorization: Bearer <token>` | Reads `Authorization: Bearer ...` | Aligned |
| 401 handling | auto-logout + redirect | Returns 401 on bad token | Aligned |
| Domain endpoints | Expected: teachers, students, classes, assignments, reports | **None exist** | Missing |
| Env vars | `REACT_APP_API_URL` → `http://localhost:5000/api` | Listens on port 5000 | Aligned by default |

---

## 6. What I Think — Opinion & Recommendations

### 6.1 Overall Take
The project has a **sensible architecture** and a polished UI scaffold, but it's still **a shell**. Both sides were built top-down from the UI and bottom-up from auth; they haven't met in the middle yet. The good news: the patterns in place (Redux slice, axios interceptors, MVC controllers, role guards, validation pipeline) are the right ones to grow into a full product.

### 6.2 Priority Fixes (do these first)
1. **Fix the env-var name mismatch** (`SECRETKEY` vs `JWT_SECRET`) — auth is broken outside dev. *(B1)*
2. **Protect `/register`** — either require `admin` token or restrict allowed roles at the validation layer. *(B2)*
3. **Replace fake login** in `LoginPage.jsx` with a real axios call to `/auth/dashboard/login` and normalize the response shape. *(F1, Integration)*
4. **Align response envelopes** — pick one `{ success, data, message }` shape (already designed in `utils/response.js`) and use it everywhere.

### 6.3 Next Milestones
1. **Build the domain models & routes** on the backend: `Class`, `Student`, `Assignment`, `Schedule` — with Mongoose refs to `User`.
2. **Add a frontend service layer** (`src/api/services/*.js`) so pages call `classesApi.list()` instead of touching axios directly.
3. **Replace mock data** in each page with real queries — consider adding **RTK Query** or **TanStack Query** for caching, loading and error states (saves a lot of boilerplate given Redux is already in place).
4. **Harden auth**: move token to `httpOnly` cookie **or** add short-lived access + refresh-token rotation; add account lockout after N failed logins.
5. **Add error boundary + global toast** for API errors.
6. **i18n** if the audience is Arabic — add `react-i18next` and enable MUI `direction: 'rtl'`.

### 6.4 Architecture Suggestions
- Add a **service layer** on the backend (`services/authService.js`) so controllers stay thin and logic is testable.
- Promote repeated role strings (`"admin"`, `"teacher"`, `"student"`) to a shared constants module on both sides.
- Adopt a **consistent response envelope** and a matching TypeScript-style JSDoc (or migrate to TS) so the FE/BE contract is self-documenting.
- Create a `docker-compose.yml` with `mongo + backend + frontend` so new contributors can run the stack in one command.

### 6.5 When Growing
- If the app will have many roles and many domains, consider moving the backend to **NestJS** (modules, DI, validation pipes) — not required now, but it scales better than flat Express once you pass ~20 controllers.
- On the frontend, once feature count grows, switch from role-first foldering (`pages/admin`, `pages/teacher`) to **feature-first** (`features/classes/`, `features/assignments/`) to reduce cross-cutting duplication.

---

## 7. File Reference Index

### Backend
- Bootstrap: [teacher-backend/src/app.js](teacher-backend/src/app.js), [teacher-backend/src/server.js](teacher-backend/src/server.js)
- Auth: [teacher-backend/src/controllers/authController.js](teacher-backend/src/controllers/authController.js), [teacher-backend/src/routes/authRoutes.js](teacher-backend/src/routes/authRoutes.js)
- Model: [teacher-backend/src/models/User.js](teacher-backend/src/models/User.js)
- Middleware: [teacher-backend/src/middlewares/authMiddleware.js](teacher-backend/src/middlewares/authMiddleware.js), [teacher-backend/src/middlewares/errorMiddleware.js](teacher-backend/src/middlewares/errorMiddleware.js)

### Frontend
- Bootstrap: [teacher-front/src/App.js](teacher-front/src/App.js), [teacher-front/src/routes/AppRoutes.jsx](teacher-front/src/routes/AppRoutes.jsx)
- Auth: [teacher-front/src/pages/auth/LoginPage.jsx](teacher-front/src/pages/auth/LoginPage.jsx), [teacher-front/src/auth/ProtectedRoute.jsx](teacher-front/src/auth/ProtectedRoute.jsx)
- State: [teacher-front/src/store/store.js](teacher-front/src/store/store.js), [teacher-front/src/store/slices/authSlice.js](teacher-front/src/store/slices/authSlice.js)
- API: [teacher-front/src/api/axiosInstance.js](teacher-front/src/api/axiosInstance.js)
- Layouts: [teacher-front/src/component/layouts/AdminLayout.jsx](teacher-front/src/component/layouts/AdminLayout.jsx), [teacher-front/src/component/layouts/TeacherLayout.jsx](teacher-front/src/component/layouts/TeacherLayout.jsx)
