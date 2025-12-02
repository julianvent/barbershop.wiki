# Vitest as test enviroment

The main porpuse of the use of `Vitest` as backend testing framework is to automated test. This page contains an overview of the test suite for the backend module, how repository and service layers are mocked, and how to run the test environment locally or in CI.

## Vitest configuration
```js
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    name: "backend-tests",
    environment: "node",
    exclude: ["node_modules", "dist", "build"],
  },
});
```

|Key point | Description|
|----------|------------|
|environment: "node" | Ensures tests run in a Node.js enviroment|
|exclude|Avoids scanning build |
---
## Helpers
File: `tests/helpers/request.js`
The main propuse is to provide a  mechanism to perform HTTP request to an internal server on a random port.

What does the code do?
1. Start a temporary HTTP server from the Express app
```js

  const server = await new Promise((resolve) => {
    const listener = app.listen(() => resolve(listener));
  });
```
2. Build the base URL using the random port assigned to the server
```js
try {
    const url = new URL(`http://127.0.0.1:${server.address().port}${path}`);

    // 3. Append query string parameters if provided
    if (query) {
      for (const [key, value] of Object.entries(query)) {
        if (value !== undefined && value !== null) {
          url.searchParams.append(key, String(value));
        }
      }
    }
```
4. Prepare the fetch options (method, headers, body)
```js
const options = { method, headers: {} };

    if (body !== undefined) {
      options.headers["content-type"] = "application/json";
      options.body = JSON.stringify(body);
    }

    // 5. Perform the HTTP request using the native fetch API
    const response = await fetch(url, options);
```

6. Try to parse the response as JSON, fallback to plain text
```js
let parsed = undefined;
    if (text) {
      try {
        parsed = JSON.parse(text);
      } catch {
        parsed = text;
      }
    }
```
7. Return a simple object used in tests
```js
return {
      status: response.status,
      body: parsed,
    };
  } finally {
    // 8. Always close the server after the request finishes
    await new Promise((resolve) => server.close(resolve));
  }
```
---
### Common workflow of the helper

- **Server start**  
  `app.listen()` starts your Express app on a free port.  
  The helper wraps it in a `Promise` so we can `await` until the server is ready.

- **URL building**  
  `new URL(...)` builds something like:  
  `http://127.0.0.1:54321/schedules?page=1&limit=10`

- **Query parameters**  
  If you pass `query: { page: 1, limit: 10 }`, the helper appends them to `url.searchParams`.

- **Request body**  
  If `body` is provided, it is JSON-stringified and `content-type: application/json` is set automatically.

- **Response parsing**  
  The helper reads the response as text and *tries* to `JSON.parse` it.
  - If it is valid JSON → `body` will be an object/array.  
  - If not → `body` is just the raw text.

- **Cleanup**  
  The server is always closed in the `finally` block, so every test is isolated and ports are not kept open.

---
## Worlkflows   
[Scheduling](https://github.com/julianvent/barbershop/wiki/Schedule-testing)
