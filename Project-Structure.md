# CashFlow Project Structure

The CashFlow project is a financial control application that allows for daily entry registration and consolidated report generation. This page describes the folder structure of the project.

## Folder Structure

The CashFlow project is organized as follows:

- **Controllers**: This folder contains the controllers responsible for handling HTTP requests and calling the corresponding services.

- **Domain**: This folder contains the application's domain, where entities, enums, interfaces, and services are defined.

  - **Entities**: This folder contains the domain entities, which represent the core objects of the application.

  - **Enums**: This folder contains the enums used in the domain to represent fixed or predefined values.

  - **Interfaces**: This folder contains the interfaces that define contracts for services and repositories in the application.

  - **Services**: This folder contains the application's services, where business rules and core logic are implemented.

- **DTOs**: This folder contains the Data Transfer Objects (DTOs) used for data transport between different layers of the application.

  - **Requests**: This folder contains the DTOs that represent the data sent in requests to the application.

  - **Responses**: This folder contains the DTOs that represent the data returned as responses by the application.

- **Infrastructure**: This folder contains the application's infrastructure, such as queries and repositories.

  - **Queries**: This folder contains the queries used to retrieve data from the data source.

  - **Repositories**: This folder contains the repository implementations responsible for accessing, persisting, and retrieving data from the entities.

- **Middlewares**: This folder contains the middlewares, which are components used to process HTTP requests before they are routed to the controllers.

## Dependency Inversion in the Domain Layer

The Domain layer of the CashFlow project is designed to be fully decoupled using the Dependency Inversion principle. This principle promotes loose coupling by inverting the dependencies between high-level and low-level modules. In the context of the CashFlow project, it means that the Domain layer does not depend on any concrete implementations from the Infrastructure layer.

By applying Dependency Inversion, the Domain layer defines interfaces that represent the required functionality, while the actual implementations are provided by the Infrastructure layer. This allows for easier testing, modularity, and flexibility in choosing different implementations without affecting the core logic of the application.

The use of Dependency Inversion in the Domain layer ensures that changes or updates in the infrastructure, such as data storage mechanisms or external services, do not impact the overall structure and functionality of the application. It also promotes better separation of concerns and enhances maintainability and scalability.

## Conclusion

The folder structure of the CashFlow project provides a clear and modular organization of the source code, facilitating maintenance and scalability of the application. Through this structure, responsibilities of different parts of the project can be separated, improving code readability and reusability.

It's recommended that developers review and understand the current structure of the CashFlow project before contributing new features or making significant changes. This helps ensure consistency and efficient collaboration among team members.

Additionally, the application's Domain layer follows the Dependency Inversion principle, which promotes loose coupling and modularity. This ensures that the Domain layer remains independent of concrete implementations, enabling flexibility, testability, and easier maintenance.

If you have any questions about the project structure or need further information, please don't hesitate to contact the development team.
