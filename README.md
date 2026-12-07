# TicketHub: Interview Guide

TicketHub is a full-stack ticket-management application. Users submit support tickets, agents can be assigned tickets, and administrators can review and manage ticket records. Despite the repository name, the current data model is for support requests; it does not reserve transport seats or other inventory.

This guide describes the code as it currently exists and calls out incomplete areas honestly. That distinction is useful in an interview: explain the implementation, then explain the next improvement you would make.

## Project At A Glance

| Area | Technology | Responsibility |
| --- | --- | --- |
| Frontend | React, Vite, Tailwind CSS | Screens and user interactions |
| Routing | React Router | Client-side navigation between pages |
| HTTP | Axios | Calls the Express API |
| Backend | Node.js, Express | REST endpoints, middleware, request handling |
| Database | MongoDB, Mongoose | Persisted users and tickets, schemas, queries |
| Authentication | JSON Web Token (`jsonwebtoken`) | Signed identity and role claims |
| Password security | `bcrypt` | Hash and compare account passwords |
| Cookie/CORS support | `cookie-parser`, `cors` | Parse cookies and allow configured frontend origins |

The code is organized into client pages/components/API helpers and server routes/controllers/services/models. Routes map URLs, controllers handle HTTP request/response behavior, services contain database operations, and Mongoose models describe persisted data.

## Running Locally

Create a `server/.env` file with your own values:

```env
PORT=5000
MONGO_URI=<your MongoDB connection string>
JWT_SECRET=<a long, random secret>
```

Create `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

Install and run each application in separate terminals:

```powershell
cd server
npm install
npm run dev
```

<<<<<<< HEAD
```powershell
cd client
npm install
npm run dev
```
=======
## Google Drive link for Demo video
https://drive.google.com/file/d/10bGtKc3WZm2sY56zIuR_iSdQnUuamg1P/view?usp=sharing
>>>>>>> a7bee92ce962fe55dde26031ffd187de85204ab7

Never commit `.env` files, production credentials, or shared account passwords.

## Interview Questions And Answers

### 1. What does the application do?

It is a support-ticket management application. A user creates a ticket with a title, description, category, and priority. Tickets have a status and can be associated with an agent. The API persists tickets in MongoDB, and the frontend displays ticket lists and details.

### 2. Which technologies did you use, and what does each part do?

React builds the UI; Vite runs and bundles the client; Tailwind CSS styles it; React Router handles page navigation; Axios calls the API. Node.js and Express provide the REST API. Mongoose maps application objects to MongoDB documents. `jsonwebtoken` signs and verifies JWTs, `bcrypt` hashes passwords, and Express middleware handles cookies and CORS.

### 3. Do you use JWT or another authentication method?

The server uses JWTs. After successful password verification, it signs a token containing the user ID, role, and email, with a one-day expiry. Passwords are hashed with bcrypt and compared during login; the plaintext password is not stored.

There is an integration mismatch to be aware of in the current code: the login controller sets the JWT as a cookie and returns the user, but the client login page also tries to read a `token` from the JSON response and store it in localStorage. The controller does not currently return that token. I would align the client and server around one documented token transport before calling the login flow complete.

### 4. How is the JWT stored and verified? Why use an HTTP-only cookie instead of localStorage?

The login controller sets a cookie named `token` with `httpOnly`, `sameSite: "lax"`, and a one-day max age. The verification middleware accepts that cookie or a `Bearer` token in the `Authorization` header, verifies the signature with `JWT_SECRET`, and attaches the decoded claims to `req.user`.

An HTTP-only cookie is not readable by JavaScript, which reduces the risk of token theft through an XSS bug. localStorage is convenient for SPAs but any script running in the page can read its contents. Cookies introduce CSRF considerations, so a production setup should use HTTPS (`secure: true`), an appropriate SameSite policy, and CSRF protection when needed.

Current caveat: the cookie is configured with `secure: false`, and the frontend login API does not explicitly enable cross-origin credentials even though the server enables credentialed CORS. The ticket API does request credentials. I would fix and test the login cookie flow for the deployed origins and set `secure: true` in production. The client also stores user display data in localStorage; that data must never be treated as proof of identity or authorization.

### 5. How are roles implemented: Admin, Manager, User? Where is authorization checked?

The user schema currently defines `admin`, `agent`, and `user`; it does not define a `manager` role. The `authorize(...roles)` middleware checks `req.user.role`, while `verifyToken` establishes `req.user` after verifying the JWT.

The frontend uses role values to decide which navigation links to display, but frontend checks are only for presentation. Authorization must be enforced by the backend on every protected endpoint. In the current routes, the role middleware is not connected, and most ticket operations (including listing all tickets, creating, listing by user/agent, and updating) do not require a verified token. Only single-ticket retrieval and deletion currently use `verifyToken`, and those routes still do not apply a role check. So the role middleware exists, but backend role-based access control is incomplete.

My next change would be to authenticate protected routes with `verifyToken`, then add route-specific authorization such as admin-only access for viewing all tickets or assigning agents. I would derive the actor's ID and role from `req.user`, not trust a user ID or role sent by the browser.

### 6. How is a ticket assigned to a manager or agent?

The current role name is `agent`. A ticket's `assignedTo` field is an embedded object containing an agent's MongoDB user ID and display name. The service can query tickets by that assignment, and the generic update endpoint can update `assignedTo`.

There is no dedicated, securely authorized assignment workflow yet. A controller check intended to limit assignment to admins is commented out, and the update route is not protected by authentication. I would add a dedicated assignment operation, verify the caller's role on the backend, confirm the target user exists and has the `agent` role, store the agent ID as the source of truth, and treat the name as display data (or populate it from the User collection).

### 7. What does the MongoDB ticket schema look like?

The Mongoose ticket document contains:

- `ticketNumber`: unique human-readable ticket identifier.
- `title`, `description`, and `category`: required request details.
- `priority` and `status`: workflow fields with defaults.
- `userId`: required ObjectId reference to the User who created it, plus `userName` for display.
- `assignedTo`: an agent ObjectId and display name.
- `comments`: embedded comment entries with text, author ID/name, and timestamp.
- `createdAt` and `updatedAt`: timestamps added by Mongoose.

The User schema stores name, unique email, bcrypt-hashed password, and a role constrained to `admin`, `agent`, or `user`.

### 8. How do you prevent double-booking?

There is no seat or inventory booking feature in the current application, so it does not implement double-booking prevention. It creates support tickets. Ticket numbers are generated by reading the latest ticket and incrementing its number, but that read-then-write sequence can race if two requests arrive simultaneously; the unique index may reject a duplicate, but it is not an atomic sequence generator.

If the product adds seats or other reservable inventory, I would make the database enforce the invariant, for example with a unique compound index on the resource and booking period, and use an atomic conditional update or transaction for reservation. For ticket-number generation, I would replace the read-then-write logic with an atomic counter collection or another collision-resistant ID strategy and handle duplicate-key conflicts.

### 9. What security measures are already present, and what would you improve?

Implemented: bcrypt password hashing; JWT signing and signature/expiry verification; an HTTP-only cookie option; a role-checking middleware; Mongoose schemas with required fields and enums; and a CORS origin allowlist.

Important improvements: apply authentication and authorization consistently to protected API routes; resolve the login cookie/token mismatch; enable secure cookies in production and consider CSRF defenses; validate request bodies and ObjectIds; rate-limit login and other abuse-prone routes; avoid logging authorization headers; add security headers; and keep secrets out of source control. The current middleware logs the Authorization header, which should be removed.

### 10. How would you make this application scale?

The current all-tickets endpoint loads every ticket and sorts in the application-facing query. As data grows, I would add pagination (preferably cursor-based for frequently changing lists), filters and sort parameters, projections to return only needed fields, and indexes matching common query patterns such as `userId + createdAt` and `assignedTo.id + createdAt`. I would measure query plans before adding indexes and avoid returning large comment histories in list views.

For higher traffic, I would also add structured logging and monitoring, keep the API stateless behind multiple server instances, use managed MongoDB with connection-pool and backup policies, and move slow notifications or reporting to a background queue. These are scale-up plans, not currently implemented infrastructure.

### 11. How is the code organized for maintenance?

The server separates route definitions, HTTP controllers, database-oriented services, Mongoose models, and middleware. The client separates page components, shared components/layouts, API helpers, and authentication utilities. This keeps UI concerns apart from persistence and makes it easier to replace or test one layer. The next maintainability steps would be shared request validation, consistent error handling, automated tests, and documenting API contracts.

### 12. What would you improve next?

I would first close the authorization gaps: fix the login token transport, protect ticket routes, and enforce role and ownership checks on the backend. Then I would add request validation and tests for authentication, assignment, and ticket access. After that, I would make ticket numbering atomic and add pagination/indexes for list endpoints.

## API Endpoints In The Current Server

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Verify credentials and set the JWT cookie |
| `POST` | `/api/auth/logout` | Clear the JWT cookie |
| `POST` | `/api/tickets/create` | Create a ticket |
| `GET` | `/api/tickets/all` | List all tickets |
| `GET` | `/api/tickets/my/:userId` | List tickets for a user ID |
| `GET` | `/api/tickets/assigned/:agentId` | List tickets assigned to an agent ID |
| `GET` | `/api/tickets/:id` | Get one ticket |
| `PUT` | `/api/tickets/:id` | Update a ticket and optionally append a comment |
| `DELETE` | `/api/tickets/:id` | Delete a ticket |

These are the current route shapes; several ticket routes still need backend authentication and role/ownership authorization, as noted above.

## Credential Notice

An earlier version of this README contained database credentials, a JWT secret, and shared test passwords. They have been removed from the current file, but removing text from the latest commit does not erase it from Git history. Rotate/revoke those values, update deployment secrets, and use new credentials. Do not reuse the sample credentials from repository history.





