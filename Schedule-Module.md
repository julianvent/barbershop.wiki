# Schedule module - Layered design

The **schedule module** defines the weekly opening hours of the barbershop.  
Instead of storing arbitrary time ranges, it enforces **one schedule per day of the week**, and exposes some bulk helpers to create or update several days at once.

This page highlights the **data dictionary** and the **non-obvious design decisions** that can confuse maintainers if they only look at the code.

# 1. Domain model (ORM data dictionary)

**File:** `backend/models/schedule.model.js`  
**Table:** `schedule`

| Field        | Type                      | Constraints                            | Notes / intent                                                           |
|-------------|---------------------------|----------------------------------------|---------------------------------------------------------------------------|
| `id`        | INTEGER                   | Primary key, auto-increment, not null  | Internal numeric identifier (not used in the public API).                |
| `start_time`| TIME                      | Not null                               | Opening time for that day, format `HH:MM:SS`.                            |
| `end_time`  | TIME                      | Not null                               | Closing time for that day, format `HH:MM:SS`.                            |
| `is_active` | BOOLEAN                   | Not null, default `true`               | Whether the shop is **open at all** on that day.                         |
| `day_of_week` | ENUM(...)               | Not null, unique                       | Name of the day (`"Monday"` … `"Sunday"`), **only one row per day**.     |\

Key idea:

- The model represents a **global shop schedule**, not per-barber availability:
  - There can be at most **7 rows** (one per day).
  - `day_of_week` is unique, so inserting a second `"Monday"` is forbidden at DB level.

---

# 2. Model layer – Schedule

**File:** `backend/models/schedule.model.js`

Remarks that matter for design:

- `day_of_week` is a **business key** for reads/updates in the API.
- Most operations use the string `"Monday"`, `"Tuesday"`, etc. instead of numeric IDs.
- `is_active` is the primary way to **enable/disable** a day without deleting its time window.
- Times are stored as `TIME` rather than `DATETIME`:
  - Appointment logic is expected to interpret these time ranges correctly in its own layer.

# 3. Repository layer – ScheduleRepository

**File:** `backend/repositories/schedule.repository.js`

The repository encapsulates DB access and hides the `id` field from most consumers.

```js
const RETURN_ATTRS = ["day_of_week", "start_time", "end_time", "is_active"];
```
---

# 4. Service layer – ScheduleService

File: `backend/services/schedule.service.js`

The service layer adds validation and some “bulk” helpers on top of the repository.

## 4.1 Basic operations

* list() → fetch all schedules.
* create(scheduleData) → validate body and delegate to repository.
* findByDay(day_of_week) → validate the day_of_week string and delegate to repo.
* update(day_of_week, scheduleData) → validate both the URL param and the body, then delegate.

Each operation makes sure:

* The day name is valid.   
* Only allowed fields are passed down.  

## 4.2 Bulk creation
```js
async createMultiple(schedules) {
  const createdSchedules = [];
  for (const schedule of schedules) {
    const created = await this.create(schedule);
    createdSchedules.push(created);
  }
  return createdSchedules;
}
```
## 4.3 Bulk update
```js
async updateMultiple(days_of_week, scheduleDataArray) {
  const updatedSchedules = [];
  for (const scheduleData of scheduleDataArray) {
    const updated = await this.update(days_of_week, scheduleData);
    updatedSchedules.push(updated);
  }
  return updatedSchedules;
}
```
> The controller calls it with a single argument (the body),the current implementation is inconsistent and may require refactoring.

# 5. Validation layer - ScheduleValidator

**File:** `backend/validators/schedule.validator.js`

The validation layer enforces allowed fields, required fields, and valid weekday names.  
It does **not** validate time ranges or formats — those belong in higher-level rules or tests.

---

## 5.1 Allowed fields

```js
const validFields = ["start_time", "end_time", "is_active", "day_of_week"];
const validUpdateFields = ["start_time", "end_time", "is_active"];

export const DAYS = [
  "Sunday",
  "Monday",
  "Tuesday",
  "Wednesday",
  "Thursday",
  "Friday",
  "Saturday",
];

```


# 6. HTTP layer - Schedule API surface

**Routes file:** `backend/routes/schedule.routes.js`  
**Controller file:** `backend/controllers/schedule.controller.js`  
**Base path:** `/schedules`

## Public endpoints (no authentication)

### `GET /schedules`
Returns the complete list of schedules.  
Each item includes:
- `day_of_week`
- `start_time`
- `end_time`
- `is_active`

### `GET /schedules/:day_of_week`
Retrieves the schedule for a specific day.  
Example: `/schedules/Monday`

If the day does not exist, returns `404`.

---

## Protected endpoints  
> Require **authentication** and the **receptionist** role.

### `POST /schedules`
Creates a new schedule.  
Validates required fields and ensures one schedule per day of the week.

### `PUT /schedules/:day_of_week`
Updates the schedule for the given day.  
`day_of_week` is taken from the URL and validated against the allowed constants.

### `POST /schedules/bulk`
Creates multiple schedules in a single request.  
Each entry is validated individually.

### `PUT /schedules/bulk`
Updates multiple schedules by day.  
Useful for onboarding or mass modifications.

---

## Controller behavior

- Delegates all business logic to `ScheduleService`.
- Converts service results into HTTP JSON responses.
- Returns:
  - `200` on success
  - `400` for validation errors
  - `404` when a schedule does not exist
  - `500` for unexpected errors

# 7. Summary for maintainers

1. `day_of_week` is the **business key**: one row per weekday, enforced by a `UNIQUE` constraint.

2. All lookups and updates operate using `day_of_week` instead of the internal `id`.

3. The public response schema is intentionally minimal, exposing only:
   - `day_of_week`
   - `start_time`
   - `end_time`
   - `is_active`

4. Validation rules:
   - Creation requires all fields (`start_time`, `end_time`, `is_active`, `day_of_week`).
   - Updates allow only (`start_time`, `end_time`, `is_active`).
   - `day_of_week` must always match the predefined `DAYS` whitelist.

5. Only authenticated users with the **receptionist** role can modify schedules, including bulk create/update.

6. `is_active` enables soft toggling of schedules, allowing a day to be disabled without deleting the row.


