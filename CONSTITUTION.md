# Teacher Dashboard — Project Constitution

> The principles every contribution must follow. When in doubt, this document wins.
> Version 1.0 — 2026-04-30

---

## I. Role-based Access (admin / teacher / student)

**Principle:** Every protected resource declares which role(s) may touch it. Authorization is enforced *at the boundary* (HTTP route on the backend, route guard on the frontend). Business code below the boundary trusts that role checks have already happened.

### Rules

1. **Three roles only:** `admin`, `teacher`, `student`. They are an enum on the `User` model — no ad-hoc role strings, no string-equality checks scattered through code. See [User.js](teacher-backend/src/models/User.js).
2. **Backend enforcement is the source of truth.** Frontend route guards are UX, not security. A page being hidden in the React router is *not* a substitute for a backend role check.
3. **Login is split by client surface:**
   - `POST /api/auth/dashboard/login` → `admin` + `teacher` only.
   - `POST /api/auth/mobile/login` → `student` + `teacher` only.
   - A student calling the dashboard endpoint must get **403**, not pass through.
4. **Admin creation is one-shot.** `POST /api/auth/create-admin` succeeds only if no admin exists. Promotion to admin afterwards must be a manual DB operation — never an API surface.
5. **Default role is the *least* privileged.** When `role` is omitted on register, it must default to `student` — never `teacher` or `admin`.
6. **Role middleware is composable.** `authMiddleware` (verify) → `isAdmin` / `isTeacher` / `isAdminOrTeacher` (authorize). Order matters: never authorize before authenticate.
7. **Frontend protection mirrors backend roles** via [`<ProtectedRoute allowedRoles="admin">`](teacher-front/src/auth/ProtectedRoute.jsx). A teacher hitting `/admin/*` is bounced to `/teacher`, not shown the page.
8. **No "god mode."** Admins do not bypass validation, password hashing, or rate limits. They have *more permissions*, not *fewer constraints*.

### Violations
- Authorizing in a controller (`if (req.token.role === 'admin')`) instead of declaring it on the route.
- Frontend logic that gates a *button* but not the underlying endpoint.
- Allowing the public `/register` to accept `role: 'admin'`.

---

## II. RESTful API Design

**Principle:** URLs name *resources* (nouns, plural). HTTP methods name *operations*. Status codes are the contract.

### Rules

1. **Resource-first URLs.** `/api/teachers`, `/api/teachers/:id`, `/api/teachers/:id/classes`. Never `/api/getTeacherById?id=...`, never verbs in the path.
2. **Verbs map to methods:**
   | Method | Use for |
   |---|---|
   | `GET /resource` | List |
   | `GET /resource/:id` | Read one |
   | `POST /resource` | Create |
   | `PUT /resource/:id` | Replace / full update |
   | `PATCH /resource/:id` | Partial update |
   | `DELETE /resource/:id` | Delete |
3. **Status codes are real:**
   - `200` success with body, `201` resource created, `204` success no body
   - `400` bad request (malformed), `401` not authenticated, `403` authenticated but forbidden, `404` not found, `409` conflict (duplicate), `422` validation failed, `429` rate-limited
   - Never return `200 { success: false }`. Errors get error status codes.
4. **List endpoints are paginated by default.** Every list accepts `?page=1&limit=10` (1-based) and returns `{ data, pagination: { page, limit, total, totalPages } }`. Use the helper at [`src/utils/paginate.js`](teacher-backend/src/utils/paginate.js).
5. **Filtering and search are query strings**, never POST bodies on a GET. `?search=math&status=active`. Use Mongo `$or` regex for free-text search at the controller boundary, not the model.
6. **Versioning is path-based** when needed: `/api/v2/...`. Until then, breaking changes ship behind a feature flag — never silently.
7. **Idempotent verbs stay idempotent.** `GET`, `PUT`, `DELETE` must not mutate state on retry beyond the first call.
8. **The route file declares the contract.** A route line should read like English: *method, path, validation, authn, authz, controller.*
   ```js
   router.post('/', authMiddleware, isAdmin, createTeacherRules, validate, controller.createTeacher);
   ```

### Violations
- Endpoints like `POST /api/teachers/delete/:id`.
- A list endpoint that returns the entire collection.
- Returning `200 OK` with `{ success: false, message: '...' }`.

---

## III. React + Redux Frontend Patterns

**Principle:** Pages are thin. Logic lives in services, schemas, and reusable components. State is local by default; Redux is for *cross-page* concerns only.

### Rules

1. **Redux holds only what survives navigation.** Today that means `auth` (user, token, isAuthenticated). UI state — dialogs, table pages, form drafts — stays in component `useState`. Don't dump server data into Redux unless multiple pages share it.
2. **Auth is persisted via redux-persist** with an explicit whitelist (`['user', 'token', 'isAuthenticated']`). Never persist a slice you didn't think about. See [`store.js`](teacher-front/src/store/store.js).
3. **Selectors are exported alongside slices.** Components consume `selectCurrentUser`, `selectRole`, etc. — never `state.auth.user` directly.
4. **API calls go through service modules.** Components import `teachersApi`, `authApi` — never `axiosInstance` directly. New domain → new file under [`src/api/services/`](teacher-front/src/api/services/). Service methods return the raw axios promise; component decides how to read it.
5. **Forms use react-hook-form + Zod.** Validation lives in [`src/validation/`](teacher-front/src/validation/) as schema files. The component imports the schema and passes it to `zodResolver`. No manual `validate()` functions, no scattered `if (!email) ...`. Pattern reference: [`teacherSchema.js`](teacher-front/src/validation/teacherSchema.js) + [`TeacherFormDialog.jsx`](teacher-front/src/component/admin/TeacherFormDialog.jsx).
6. **Routes are role-scoped, lazy-loaded, and central.** All `<Route>` declarations live in [`AppRoutes.jsx`](teacher-front/src/routes/AppRoutes.jsx). Each protected branch is wrapped in a single `<ProtectedRoute allowedRoles="...">`.
7. **Lists use the reusable Table.** [`<ReusableTable>`](teacher-front/src/component/comman/Table.jsx) takes `columns` + `data` + optional `serverPagination`. Don't build a one-off `<Table>` per page.
8. **Layouts are dumb shells.** Sidebar nav arrays live at the top of the layout file as plain data. No conditional hiding of items by role *inside* a shared layout — split layouts by role instead (`AdminLayout`, `TeacherLayout`).
9. **`useEffect` data fetching is paired with a `useCallback` fetcher.** Re-fetching after a mutation re-uses the same callback. Avoid inline async inside `useEffect`.
10. **No `console.log` in committed code.** Use real error UI (`<Alert>`) or rethrow to the caller.

### Violations
- Calling `axios.post('/teachers', ...)` directly inside a page.
- Putting the teachers list into Redux because it "might be needed elsewhere."
- A new page that re-implements pagination instead of passing `serverPagination`.

---

## IV. MongoDB Data Modeling

**Principle:** The Mongoose schema is the contract. Validation, defaults, and shape live in the model — controllers don't repeat them.

### Rules

1. **Every required field is required *in the schema*** with a human message: `required: [true, 'Email is required']`. Don't rely on validators alone for shape.
2. **Sensitive fields use `select: false`.** Today: `password`. Reading it requires explicit `.select('+password')`. See [User.js](teacher-backend/src/models/User.js).
3. **Hashing belongs in a `pre('save')` hook**, not in controllers. The hook checks `isModified('password')` so updates that don't change the password don't re-hash.
4. **`toJSON` strips secrets.** Override `schema.methods.toJSON` to delete `password`, `__v`, and any future internal fields. Controllers always serialize through `toJSON`.
5. **Timestamps are mandatory.** Every schema sets `{ timestamps: true }` so `createdAt` / `updatedAt` are uniform across the app.
6. **References use `ObjectId` + `ref`.** When relations land (Class, Assignment), use `mongoose.Schema.Types.ObjectId` with a `ref:` to the model name. Never store denormalized strings ("teacher name") that can drift.
7. **Compound indexes for query patterns.** If you list teachers by `role` + sort by `createdAt`, add the index. Slow lists are a bug, not a fact of life.
8. **Soft deletes are explicit.** If a domain needs them, add `deletedAt: Date` and a query helper. Don't half-implement: a mix of hard and soft deletes is worse than either.
9. **Enums for finite state.** `role`, `status`, `grade-level` — declare the allowed values in the schema, not in controller `if/else`.
10. **Filter at the database, not in JS.** `User.find({ role: 'teacher' })` — never `User.find({}).then(rows => rows.filter(...))`.

### Violations
- Hashing passwords inside `register` instead of letting the hook do it.
- A controller returning `user.password` because someone forgot `select: false`.
- Storing `teacherName` on `Class` instead of `teacherId`.

---

## V. Security-first Auth with JWT

**Principle:** Treat every request as hostile. Auth code is read more than it's written — clarity beats cleverness.

### Rules

1. **JWT secret comes from env, never code.** `process.env.SECRETKEY` (or whichever name we standardize on). The repo's `.env` is `.gitignored`; commits never contain secrets.
2. **Token claims are minimal.** `{ _id, name, role }` only. No emails, no permissions arrays — fetch fresh from the DB when authoritative answers are needed.
3. **Two token lifetimes:** dashboard 7 days, mobile 30 days. Documented at the issuance site.
4. **Passwords:** bcryptjs, **12 rounds minimum**. Never MD5/SHA, never plain. Minimum length **6 chars + 1 digit** at validation.
5. **Login responses are uniform on failure.** "Invalid email or password" for both unknown email and wrong password. Never `404 user not found` on a login endpoint — that's a username oracle.
6. **Rate limit auth endpoints.** Today: 20 requests / 15 min on `/api/auth`. New auth-shaped endpoints (password reset, OTP) get their own limiter.
7. **Validation runs *before* the controller.** `routes → rules → validate → controller`. The controller never sees an unvalidated `req.body`. See [`validateMiddleware.js`](teacher-backend/src/middlewares/validateMiddleware.js).
8. **Authorization is layered:** authenticate (`authMiddleware`) → authorize (`isAdmin` / role guards) → validate body → execute. Skipping a layer is a bug.
9. **CORS is a whitelist**, not a wildcard. Origins are env-driven (`ALLOWED_ORIGINS`); production never sees `origin: '*'` with credentials.
10. **Helmet is non-negotiable.** Security headers stay enabled. New routes don't disable CSP "to make Postman easier."
11. **No secrets in logs.** Morgan logs method + URL + status. It does *not* log request bodies. If you add structured logging later, redact `password`, `token`, `authorization`.
12. **Token storage is localStorage today; a known weakness.** When the app graduates beyond MVP, migrate to `httpOnly` cookies + CSRF token, *or* short-lived access + refresh-token rotation. This is a tracked compromise, not a permanent choice.
13. **Auto-logout on 401.** The axios response interceptor dispatches `logout()` and redirects on `401` — no silent failures. See [`axiosInstance.js`](teacher-front/src/api/axiosInstance.js).
14. **Errors leak nothing.** `errorHandler` returns `{ success: false, message }` — stack trace only when `NODE_ENV === 'development'`. See [`errorMiddleware.js`](teacher-backend/src/middlewares/errorMiddleware.js).

### Violations
- Logging `req.body` in development "for debugging."
- Disabling rate limit during testing and forgetting to re-enable it.
- A new endpoint that hashes its own passwords (instead of going through the model).

---

## VI. Consistent Response Envelopes

**Principle:** Every response — success or error — has a predictable shape. Frontend code never guesses what comes back.

### Rules

1. **Success envelope:**
   ```json
   { "success": true, "data": <resource | list>, "pagination": { "page", "limit", "total", "totalPages" } }
   ```
   - `data` is *always* the payload, whether one object, an array, or `null`.
   - `pagination` appears only on list endpoints.
   - Auth endpoints additionally return `token` and `user` at the top level (existing contract — keep stable).
2. **Error envelope:**
   ```json
   { "success": false, "message": "Human-readable reason", "errors": [{ "field": "...", "message": "..." }] }
   ```
   - `message` is always a single string. Frontends show this to users.
   - `errors` array exists only for `422` validation failures.
   - `stack` exists only when `NODE_ENV === 'development'`.
3. **One source of truth for shapes.** Backend success helpers live in [`src/utils/response.js`](teacher-backend/src/utils/response.js). Use them once they're wired across controllers — don't hand-roll envelopes per endpoint.
4. **Envelopes don't change between mobile and dashboard.** Same JSON, same fields, same casing. Casing is `camelCase` everywhere.
5. **`null` is a valid payload.** Use `data: null` rather than omitting `data`, so consumers never crash on `res.data.data`.
6. **Dates are ISO 8601 UTC strings.** No Unix timestamps, no locale-formatted strings from the API.
7. **IDs are `_id` (Mongoose default).** Don't rename to `id` on the way out — the frontend already expects `_id`. Pick one and never mix.
8. **Frontend reads the envelope via service modules.** A service method returns the axios `response`; the page reads `response.data.data` and `response.data.pagination`. The exact paths are an implementation detail of the service, not 47 pages.
9. **Breaking the envelope is a major-version change.** Add new fields freely; renaming or removing requires `/api/v2`.

### Violations
- A controller that returns the raw Mongoose document instead of `{ success, data }`.
- A list endpoint that returns `{ count, results }` while everything else returns `{ data, pagination }`.
- Returning a date as `"30/04/2026"`.

---

## Amendments

Changing this document changes how the project is built. To amend:

1. Open a PR that edits `CONSTITUTION.md`.
2. Title the PR `constitution: <one-line summary>`.
3. The PR description must explain **what changed** and **why** (an incident, a new requirement, a deprecation).
4. At least one other contributor must approve. Self-merging an amendment is forbidden.
5. Bump the version line at the top: `1.0` → `1.1` for a new rule, `2.0` for a breaking principle change.
6. If the amendment makes existing code non-compliant, file follow-up issues for each violation — don't ship the amendment + cleanup in the same PR.
