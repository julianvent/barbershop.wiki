## Support Structures
To maintain the purity of the layered architecture, the project utilizes three key support components. These ensure that repetitive logic (like checking user roles or formatting dates) is not duplicated across the core business layers.

### 1. Middleware: The Gatekeepers (Security & Request Context)
**Role**: Intercepts HTTP requests before they reach the Controller. Justification: Middleware handles "Cross-Cutting Concerns"—logic that applies to many different parts of the system but isn't part of the core business domain.

**Implementation**: instead of checking if a user is a "receptionist" inside every single controller method, we apply requireRole("receptionist") declaratively at the route level.

**Benefit**: This keeps the Controller clean. The Controller assumes the request is already authorized and safe to process, eliminating redundant security checks inside the business logic.

### 2. Validators: The Integrity Shield
**Role**: Ensures data correctness before it enters the Service layer. Justification: Business logic and Data Validation are distinct concerns. The Service layer should focus on business rules (e.g., "Is this barber available at 10 AM?"), not structural validation (e.g., "Is the price a positive number?").

**Implementation**: We inject the Validator into the Service layer. For example, ServiceService.create calls ServiceValidator.validateCreate(body) immediately.

**Benefit**: This creates a "Fail Fast" mechanism. If the data structure is invalid (e.g., missing name or negative duration), the operation is halted immediately, protecting the database from corrupt data and keeping the Service code focused purely on logic flows.

### 3. Utils: The Shared Toolset
**Role**: Provides stateless, reusable helper functions. Justification: Certain operations—such as formatting dates, hashing passwords, or standardizing error responses—are universal.

**Implementation**: These are isolated functions that do not depend on the database or HTTP context. They are imported wherever needed.

**Benefit**: strict adherence to the DRY (Don't Repeat Yourself) principle. If we need to change how dates are calculated for the Appointment module, we change it in one utility function, and it reflects across the Service and Repository layers instantly.