# Accounts Module – Layered Design

The **Accounts module** manages user identities and roles for **admins**, **barbers**, and **receptionists**.  


## 1. Domain Model (ORM Data Dictionary)

The `Account` model is implemented using Sequelize and maps to the `account` table in the database. 

| Field           | Type                      | Constraints                                                         | Description                                       |
|-----------------|---------------------------|----------------------------------------------------------------------|---------------------------------------------------|
| `id`            | INTEGER                   | Primary Key, Auto-increment, Not Null                               | Unique identifier for each account.              |
| `full_name`     | STRING(50)                | Not Null, Unique, Trimmed, 2–50 chars                               | User’s full name.                                |
| `email`         | STRING(100)               | Not Null, Unique, Trimmed, Lowercased, valid email format           | Login identifier and contact email.              |
| `password_hash` | STRING(255)               | Not Null                                                            | Bcrypt hash of the user’s password.              |
| `role`          | ENUM(`admin`,`barber`,`receptionist`) | Not Null, Default `receptionist`                         | Role that defines permissions in the system.     |

> **Note:** Timestamps are disabled (`timestamps: false`), and the model uses `underscored: true`, mapping fields like `password_hash` directly to columns with the same name. 

---

## 2. Model Layer – `Account` (ORM)

**File:** `account.model.js`   

**Responsibility**

- Define the **database schema** and **validation rules** for accounts.
- Normalize input values (trimming and lowercasing where needed).

**Key behaviors**

- `full_name` and `email` have custom `set` methods to:
  - trim extra spaces
  - lower-case emails
- Built-in validations (`notEmpty`, `len`, `isEmail`) guard common invalid data before hitting the database.

---

## 3. Repository Layer – `AccountRepository`

**File:** `account.repository.js`   

**Responsibility**

- Encapsulate all **persistence logic** for accounts.
- Provide a clean interface for querying and mutating account data.
- Ensure only safe fields are returned to upper layers (`RETURN_ATTRS`).

**Main methods**

- `getAll({ page, pageSize, q })`  
  Returns a **paginated** list of accounts filtered by name or email, exposing only `email`, `full_name`, and `role`.  
- `getById(id)`  
  Fetches a single account by primary key; throws `"Account not found"` if missing.  
- `getByEmail(email)`  
  Used mainly for login; returns the full record including `password_hash`.  
- `create(payload)`  
  - Normalizes `email` and `full_name`.  
  - Enforces unique `email` and `full_name`.  
  - Persists the account and returns a sanitized version (without password hash).  
- `update(id, payload)`  
  - Ensures the account exists.  
  - Checks for uniqueness of `email` / `full_name` when changed.  
  - Updates allowed fields and returns the sanitized account.  
- `delete(id)`  
  - Ensures the account exists.  
  - Deletes it and returns a small confirmation object.

**Most important function (Repository)**

- `getAll` is central for listing accounts with pagination and search, supporting receptionist/admin views in the UI. 

---

## 4. Service Layer – `AccountService`

**File:** `account.service.js`   

**Responsibility**

- Implement **business rules** for accounts.
- Coordinate validation, password hashing, and JWT generation.
- Act as the main entry point for higher layers (controllers).

**Main methods**

- `list(params)` → delegates to `AccountRepository.getAll`.  
- `find(id)` → fetches a single account by id.  
- `create(account)`  
  - Validates input with `AccountValidator.validateCreate`.  
  - Hashes the plain password with `Password.hash`.  
  - Builds a safe payload with `password_hash`.  
  - Delegates to `AccountRepository.create`.  
- `update(id, account)`  
  - Validates fields with `AccountValidator.validateUpdate`.  
  - If a new password is provided, re-hashes it and removes the plain password from the payload.  
  - Delegates to `AccountRepository.update`.  
- `delete(id)` → delegates to `AccountRepository.delete`.  
- `login(email, password)`  
  - Validates login fields with `AccountValidator.validateLogin`.  
  - Fetches the account by email.  
  - Compares the provided password with `Password.compare`.  
  - On success, signs a JWT access token using `signAccessToken({ sub: id, role })`.  
  - Returns `{ token }`.

**Most important function (Service)**

- `login(email, password)` is critical, as it combines validation, password verification, and token issuance to authenticate users securely. 

---

## 5. Validation Layer – `AccountValidator`

**File:** `account.validator.js`   

**Responsibility**

- Guard the service layer against **invalid or incomplete input**.
- Centralize validation logic away from controllers.

**Main methods**

- `validateCreate(account)`  
  - Ensures body is an object.  
  - Requires `full_name`, `password`, `role`, `email`.  
  - Validates `role` is one of `admin`, `barber`, `receptionist`.  
- `validateUpdate(account)`  
  - Ensures body is an object.  
  - If present, checks `role` is valid.  
  - Ensures `full_name` and `password` are non-empty strings when supplied.  
- `validateLogin(email, password)`  
  - Requires non-empty `email` and `password`.

This layer ensures that the service logic can assume structurally valid data.

---

## 6. Security & Utility Services

### 6.1 Password Service – `password.service.js`

**File:** `password.service.js`   

**Responsibility**

- Provide a **single abstraction** for hashing and verifying passwords using bcrypt, with optional pepper and configurable rounds.

**Main functions**

- `hash(plain)`  
  - Validates that the plain password is a string.  
  - Appends a PEPPER (if configured) and hashes the result with bcrypt and the configured salt rounds.  
- `compare(plain, hashValue)`  
  - Applies the same PEPPER and compares the plain password against a stored hash.

### 6.2 JWT Service – `jwt.service.js`

**File:** `jwt.service.js`   

**Responsibility**

- Handle **JWT token** creation and verification for account access and appointment links.

**Main functions**

- `signAccessToken(payload, opts?)`  
  - Signs a JWT access token with the configured secret and expiration.  
- `verifyToken(token)`  
  - Verifies an access token and throws explicit errors for expiration or invalid tokens.  
- `generateAppointmentLink(appointmentId)` / `verifyTokenAppointment(token)`  
  - Used to create and validate signed URLs related to appointments.

---

## 7. Controller Layer – `AccountController`

**File:** `account.controller.js`   

**Responsibility**

- Translate **HTTP-level requests** into service calls.
- Map service results to HTTP responses and status codes.
- Handle errors and translate them into meaningful HTTP responses.

**Main actions**

- `getAll(req, res)` → calls `AccountService.list(req.query)` and returns a paginated list of accounts.  
- `getById(req, res)` → fetches a single account by `id`.  
- `create(req, res)` → creates a new account with body data.  
- `update(req, res)`  
  - Extracts `id` and updated fields from the request body.  
  - If the current user is not an admin, strips any `role` changes from the payload.  
  - Calls `AccountService.update`.  
- `delete(req, res)` → deletes an account and responds with `204`.  
- `login(req, res)`  
  - Uses `AccountService.login` with `email` and `password`.  
  - Writes the JWT token to a `token` cookie and returns an empty body.

> **Detailed request/response bodies for each endpoint are documented in the separate _Accounts API Reference_ page.

---

## 8. Routing Layer – `account.routes.js`

**File:** `account.routes.js`   

**Responsibility**

- Define **Express routes** and attach middleware plus controllers.

**Main routes**

- `POST /accounts/login` → `AccountController.login`  
- `GET /accounts` → list accounts (requires auth + role `receptionist`).  
- `GET /accounts/:id` → get a single account (requires auth + property middleware).  
- `POST /accounts` → create account (requires auth + role `receptionist`).  
- `PUT /accounts/:id` → update account (requires auth + property middleware).  
- `DELETE /accounts/:id` → delete account (requires auth + role `receptionist`).  

Middlewares like `requireAuth`, `requireRole`, and `property` enforce authentication and authorization policies before hitting the controller.

---

## 9. Where to Find the HTTP API Details

This page focuses on **architecture and responsibilities**.

For detailed HTTP documentation (request/response JSON, status codes, examples) see the dedicated:

> **_Accounts API Reference_** page in the wiki.
