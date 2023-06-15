# Project Structure Overview

The CashFlow project follows the principles of Clean Architecture and Domain-Driven Design (DDD). These approaches ensure an efficient organization of the code, making maintenance, scalability, and system comprehension easier.

## Folder Organization

The CashFlow project is organized as follows:

- **Controllers**: This folder contains the controllers responsible for handling HTTP requests and invoking the corresponding services. Controllers act as the entry point of the application, receiving and responding to client requests.

- **Domain**: This folder contains the application's domain, where entities, enums, interfaces, and services are defined. The domain represents the business rules and central logic of the application.

  - **Entities**: This folder contains the domain entities, which represent the main objects of the application, such as users, financial transactions, categories, among others.

  - **Enums**: This folder contains the enums used in the domain to represent fixed or predefined values, such as the status of a transaction or the type of a category.

  - **Interfaces**: This folder contains the interfaces that define contracts for services and repositories in the application. Interfaces establish the contracts that must be implemented by the services and repositories.

  - **Services**: This folder contains the application services, where the business rules and central logic are implemented. Services are responsible for executing complex domain operations, such as financial calculations, validations, and interactions with repositories.

- **DTOs**: This folder contains the Data Transfer Objects (DTOs) used for data transfer between different layers of the application. DTOs are simple structures that carry the necessary data for a specific operation.

  - **Requests**: This folder contains the DTOs that represent the data sent in requests to the application. For example, a transaction creation DTO may contain fields like amount, description, and date.

  - **Responses**: This folder contains the DTOs that represent the data returned as responses by the application. For example, a transaction query response DTO may contain fields like amount, description, date, and additional information.

- **Infrastructure**: This folder contains the application infrastructure, such as queries and repositories. The infrastructure is responsible for providing the data persistence mechanisms, communication with external services, and other low-level operations.

  - **Queries**: This folder contains the queries used to retrieve data from the data source. Queries can be written in SQL, ORM (Object-Relational Mapping), or other specific languages.

  - **Repositories**: This folder contains the repository implementations responsible for accessing, persisting, and retrieving data from the entities. Repositories encapsulate the database operations, allowing the domain to not directly depend on the storage mechanism.

- **Middlewares**: This folder contains the middlewares, which are components used to process HTTP requests before they are routed to the controllers. Middlewares can perform tasks such as authentication, data validation, request logging, among others.

## Dependency Inversion in the Domain Layer

The Domain layer of the CashFlow project is designed to be fully decoupled using the Dependency Inversion principle. This principle promotes loose coupling by inverting the dependencies between high-level and low-level modules. In the context of the CashFlow project, it means that the Domain layer does not depend on any concrete implementations from the Infrastructure layer.

By applying Dependency Inversion, the Domain layer defines interfaces that represent the required functionality, while the actual implementations are provided by the Infrastructure layer. This allows for easier testing, modularity, and flexibility in choosing different implementations without affecting the core logic of the application.

The use of Dependency Inversion in the Domain layer ensures that changes or updates in the infrastructure, such as data storage mechanisms or external services, do not impact the overall structure and functionality of the application. It also promotes better separation of concerns and enhances maintainability and scalability.

## Use of CQS
The CashFlow project adopts the Command Query Separation (CQS) pattern to separate read operations (queries) from write operations (commands). This approach allows for a clear division of responsibilities, where controllers are responsible for retrieving the necessary data, while the domain handles write operations. This separation improves code readability, performance, and ease of maintenance.

In the project's controllers, direct queries to repositories are used to retrieve the required data. For this purpose, the Dapper library is utilized, which offers a simple and efficient mapping of query results to objects in the code. In addition, create, update, and delete operations are handled within the domain context, following established business rules. For data persistence, the project utilizes PostgresEntityFramework, an extension of the Entity Framework that supports PostgreSQL as the database.

This approach ensures efficient data access and enables the utilization of advanced PostgreSQL features such as transactions, complex queries, and optimized indexing. By separating read and write responsibilities, the CashFlow project achieves well-organized, easily maintainable code with improved performance.

It is important to note that the use of Dapper and PostgresEntityFramework is a specific choice made in the CashFlow project, taking into consideration its specific needs and characteristics. Other similar solutions can be employed based on the requirements and preferences of the developer.

## Evolution of the Project Structure

The CashFlow project follows the principles of Clean Architecture and Domain-Driven Design (DDD), which ensure an efficient organization of code, facilitating maintenance, scalability, and system understanding.

As the project evolves, there are potential improvements that can be considered to further enhance its architecture and functionality:

1. **CQRS (Command Query Responsibility Segregation):** CQRS is an architectural pattern that separates read and write operations into distinct models. By segregating queries (reads) and commands (writes), CQRS improves scalability, performance, and flexibility. Implementing CQRS in CashFlow would involve dividing the application into separate components for read and write operations, optimizing each model independently.

2. **MediatR:** MediatR is a library that simplifies the implementation of the Mediator pattern. By decoupling senders and receivers of requests, MediatR promotes loose coupling and maintainability. Introducing MediatR in CashFlow would enable a more modular and loosely coupled design, encapsulating commands and queries into separate classes and improving separation of concerns.

3. **Hexagonal Architecture:** Hexagonal Architecture, also known as Ports and Adapters, emphasizes the separation of concerns and dependency inversion. It isolates the core business logic from external dependencies, facilitating testability and flexibility. Adopting Hexagonal Architecture in CashFlow would place the core domain logic at the center, surrounded by adapters that interface with external systems.

These potential evolutions should be evaluated based on the project's specific needs and priorities. The adoption of CQRS, utilization of MediatR, or implementation of a hexagonal architecture can further enhance the scalability, maintainability, and flexibility of the CashFlow project.

By continuously refining and adapting the project's structure and architecture, CashFlow can remain robust, adaptable, and aligned with evolving business requirements.

## Conclusion:

The CashFlow project exhibits a well-structured architecture based on Clean Architecture and DDD principles. Its folder organization promotes maintainability and code comprehension. Moreover, the adoption of CQS ensures a clear separation between read and write operations, improving performance and scalability. Looking ahead, potential enhancements like CQRS, MediatR, and Hexagonal Architecture can be explored to further refine the project's architecture and meet evolving requirements. By continually refining and adapting the project's structure and architecture, CashFlow remains robust, adaptable, and aligned with business needs.
