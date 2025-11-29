The project backend's API follows a layered architecture to avoids redundant abstractions and clearly separate the logic into layers (Model -> Repository -> Service -> Controller -> Routes). This design choice ensure the **separation of concerns**, for example  if the system would need to modify a complex logic such as pagination calculations, or would need a sorting sanitization upgrade then the developer will go to the repository layer to do the maintaining.

Another benefit of this architecture is that allows developers apply the reusability and layers (controllers, servicies and repositories) remain simple and focused to do their jobs. They complement each other by using validators, utils, middleware.

## 1. Global Request Flow

A typical HTTP request in this project goes through these steps:

1. **Route** (`routes/`)  
   Matches the URL + HTTP method and attaches middleware + controller.

2. **Middleware** (`middlewares/`)  
   Handles cross-cutting concerns **before** reaching your business logic:
   - authentication (check JWT)
   - authorization (check user role)
   - property ownership (e.g., appointment belongs to this user)
   If any check fails, the request is stopped here.

3. **Controller** (`controllers/`)  
   - Reads params, query string, and body.
   - Delegates to a **Service**.
   - Translates service results into HTTP responses (status codes + JSON).

4. **Validator** (`validators/`)  
   - The service calls validators to ensure input is coherent and complete.
   - Throws meaningful errors for invalid data (missing fields, wrong formats, out-of-range values).

5. **Service** (`services/`)  
   - Business rules.
   - Coordinates repositories, notifications, and utilities.
   - Uses security services (`jwt.service`, `password.service`) when needed.

6. **Repository** (`repositories/`)  
   - Encapsulates all persistence logic against the ORM models.
   - Talks to **Models** only, never to HTTP or Express.

7. **Model** (`models/`)  
   - ORM representation of database tables.
   - Defines fields, types, and basic constraints.

8. **Utils & Helpers** (`utils/`, security helpers, notification helpers)  
   - Provide **reusable logic** that does not belong to a single domain.
   - Example: time calculations, token generation, password hashing.