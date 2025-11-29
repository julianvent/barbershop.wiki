# Architecture

The project backend's API follows a layered architecture to avoids redundant abstractions and clearly separate the logic into layers (Model -> Repository -> Service -> Controller -> Routes). This design choice ensure the **separation of concerns**, for example  if the system would need to modify a complex logic such as pagination calculations, or would need a sorting sanitization upgrade then the developer will go to the repository layer to do the maintaining.

This is a basic workflow, when the user creates a new service:

1. Route: POST /services validates the JWT and checks for the "receptionist" role.
2. Controller: Extracts the JSON body and delegates to the Service layer.
3. Service: Normalizes the name (trim), validates business rules (checks for duplicates), and calls the Repository.
4. Repository: Executes the raw SQL/Sequelize command to insert the row and returns the clean entity.
5. Controller: Formats the result and sends a 201 Created response.

Another benefit of this architecture is that allows developers apply the reusability and layers (controllers, servicies and repositories) remain simple and focused to do their jobs. They complement each other by using validators, utils, middleware.