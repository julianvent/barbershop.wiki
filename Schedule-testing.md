# Schedule Workflow Tests

## Table of Contents

1. [Introduction and Workflow](#schedule-workflow-tests)
2. [Test Setup](#test-setup)
    - [Repository and Auth Mocking](#test-setup)
    - [Real Router & Controller](#real-router--real-controller)
3. [Covered Scenarios](#covered-scenarios)
    - [1. List schedules (`GET /schedules`)](#1-list-schedules-get-schedules)
    - [2. Create schedule (`POST /schedules`)](#2-create-schedule-post-schedules)
    - [3. Reject invalid schedule (Validation)](#3-reject-invalid-schedule-invalid-day_of_week)
    - [4. Update schedule (`PUT /schedules/:day_of_week`)](#4-update-schedule-put-schedulesday_of_week)

File: `backend/tests/schedule/schedule.test.js`

This page documents the core testing workflow for the **Schedule module**, explaining the key mechanisms that make the tests run: repository mocking, Express router mounting, validation logic, and how `requestApp()` simulates a real HTTP request.

These tests run through the **full route → controller → service → validator workflow**, while the repository is mocked to avoid hitting the database.

---

## Test Setup

To isolate the schedule workflow, the real repository is replaced with a mock:

```js
const scheduleRepoMock = {
  getAll: vi.fn(),
  create: vi.fn(),
  getByDay: vi.fn(),
  update: vi.fn(),
};

vi.mock("../../../repositories/schedule.repository.js", () => {
  return { ScheduleRepository: vi.fn(() => scheduleRepoMock) };
});
```
> Authentication is also mocked so the test focus purely on business logic:
```js
vi.mock("../../../middlewares/require.auth.middleware.js", () => ({
  requireAuth: (req, res, next) => next(),
}));
```
### REAL ROUTER & REAL CONTROLLER
```js
function createApp() {
  const app = express();
  app.use(express.json());
  app.use("/schedules", scheduleRouter); // real router, real controller
  return app;
}
```
> All tests use requestApp() to perform HTTP calls against an in-memory server. This allows the test to behave like a real external client without starting the dev server.
```js
const response = await requestApp(app, {
  method: "GET",
  path: "/schedules",
});
```
## Covered scenarios
### 1. List schedules (`GET /schedules`)
This test ensures the router returns what the repository provides and that the repository is invoked exactly once.
```js
scheduleRepoMock.getAll.mockResolvedValue([
  { day_of_week: "Monday", open_time: "09:00", close_time: "18:00" },
]);

const response = await requestApp(app, {
  method: "GET",
  path: "/schedules",
});

expect(response.status).toBe(200);
expect(response.body).toHaveLength(1);
expect(scheduleRepoMock.getAll).toHaveBeenCalledOnce();

```
Conditons to be acomplish:
* The controller delegates to `getAll()`.
* The workflow passes through router → controller → service. 
* The mocked repository response is returned unchanged.

#### 2. Create schedule (`POST /schedules)
Happy way creating and ensure repository receives the exact payload.
```js
const payload = {
  day_of_week: "Tuesday",
  open_time: "10:00",
  close_time: "17:00",
};

scheduleRepoMock.create.mockResolvedValue(payload);

const response = await requestApp(app, {
  method: "POST",
  path: "/schedules",
  body: payload,
});

expect(response.status).toBe(201);
expect(scheduleRepoMock.create).toHaveBeenCalledWith(payload);
```
Conditions:
* Validation passes for correct data.
* The payload is forwarded to the mocked repository.
* The controller returns 201 Created.

### 3. Reject invalid schedule (invalid `day_of_week`)
```js
const badPayload = {
  day_of_week: "Funday", <
  open_time: "09:00",
  close_time: "18:00",
};

const response = await requestApp(app, {
  method: "POST",
  path: "/schedules",
  body: badPayload,
});

expect(response.status).toBeGreaterThanOrEqual(400);
expect(scheduleRepoMock.create).not.toHaveBeenCalled();

```
Conditions to be acomplish:
* Validator blocks invalid day values.
* Repository is never called.
* Error response is returned by the controller/service layer.

4. Update schedule (`PUT /schedules/:day_of_week`)
Ensures that updates correctly pass the route param and body to the repository.
```js
scheduleRepoMock.update.mockResolvedValue({
  updated: true,
  day_of_week: "Wednesday",
});

const response = await requestApp(app, {
  method: "PUT",
  path: "/schedules/Wednesday",
  body: { open_time: "11:00", close_time: "19:00" },
});

expect(response.status).toBe(200);
expect(scheduleRepoMock.update).toHaveBeenCalledWith(
  "Wednesday",
  { open_time: "11:00", close_time: "19:00" }
);
```
Conditions:
* The route parameter is forwarded correctly.
* The incoming body is validated and passed along.
* The controller returns the repository output.