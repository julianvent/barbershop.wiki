# Appointment module

This module manages customer appointments, their assigned barber, associated services and scheduling rules.

---

# 1. Domain model (ORM data dictionary)
**File:** `appointment.model.js`

| Field                   | Type                               | Constraints                                                        | Description |
|------------------------|------------------------------------|--------------------------------------------------------------------|-------------|
| `id`                   | INTEGER                            | PK, Auto-increment, Not Null                                       | Identifier for the appointment. |
| `customer_name`        | STRING(100)                        | Not Null                                                           | Customer’s full name. |
| `customer_phone`       | STRING(15)                         | Not Null                                                           | Customer phone number. |
| `customer_email`       | STRING(100)                        | Nullable, validated in validator                                   | Optional customer email. |
| `appointment_datetime` | DATE                               | Not Null                                                           | Exact start datetime. |
| `total_duration`       | INTEGER                            | Not Null                                                           | Duration in minutes; auto-calculated if not provided. |
| `status`               | ENUM("pending","confirmed","cancelled","completed") | Not Null, default `"pending"` | Current appointment status. |
| `barber_id`            | INTEGER                            | FK → `barber.id`, Not Null                                         | Assigned barber. |

---

# 2. Model layer — `Appointment`
Defines structure and DB mapping.

---

# 3. Repository layer — `Appointment repository`
**File:** `appointment.repository.js`

Responsibilities:
- Encapsulate all DB operations.
- Prepare appointment/services relationships.

## Key Methods

### `getAll(filters)`
Filters by:
- barber  
- status  
- date range  
- pagination  
- sorting  
Returns `{ rows, count }`.

### `getById(id)`
Basic lookup. Service handles errors.

### `getServiceByAppointmentId(id)`
Fetches linked services via `ServiceAppointment`.

### `create(appointment)`
Critical method:
1. Verifies barber exists.  
2. Validates appointment is within schedule (`ScheduleRepository.getByDay`).  
3. Creates appointment record.  
4. Binds services and sums duration.  
5. Auto-updates duration if missing.  

Returns appointment + service summaries.

### `update(id, appointment)`
Ensures existence and updates.

### `delete(id)`
Ensures existence and deletes.

### `getAvabialityAppointments(barberId, from, to)`
Returns “busy” appointments for availability.

Most important repository function: **`create()`** — ties together schedule validation, service binding, and duration logic.

---

# 4. Service Layer — `AppointmentService`
**File:** `appointment.service.js` :contentReference[oaicite:2]{index=2}

Responsibilities:
- Apply business rules.
- Validate incoming data.
- Coordinate repos + notifications.
- Produce enriched output objects.

## Key Methods

### `list(filters)`
1. Validate filters.  
2. Retrieve paginated appointments.  
3. Append barber information.  

Returns:
```json
{
  "data": [...],
  "meta": { "page": 1, "limit": 50, "total": X, "pages": Y }
}
