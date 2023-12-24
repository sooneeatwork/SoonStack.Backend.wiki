# Architecture Overview of SoonMonoCleanStore

The SoonMonoCleanStore is an exemplary e-commerce backend API designed with a clear architectural structure. It employs a combination of Clean Architecture principles, the concept of vertical slices, and 'Screaming Architecture' to achieve modularity, scalability, and an intuitive structure that makes adding new modules straightforward.

## Vertical Slices

Vertical slices are the fundamental organizational concept of SoonMonoCleanStore. Each vertical slice represents a specific feature or module of the application. This approach offers several advantages:

- **Modularity**: Each slice encapsulates all necessary layers (Domain, Application, Infrastructure, and UI) related to a feature, making it easy to manage and extend.

- **Independence**: Slices are independent of each other, reducing dependencies between features and allowing for isolated development and testing.

- **Clarity**: The architecture 'screams' the intent of the application, with each slice representing a clear and distinct functionality.

## Shared Components

Certain components are shared by all vertical slices, promoting code reuse and consistency:

- **Infrastructure**: The 'Infrastructure' project provides a set of common functionalities, services, and configurations used across all slices.

- **DapperPersistence**: The 'DapperPersistence' project handles data access, CRUD operations, and database queries using Dapper and SqlKata. It's shared among all slices for database interactions.

- **SharedKernel**: The 'SharedKernel' project contains shared code, domain objects, and utility functions that are common across multiple slices.

## Clean Architecture in Each Vertical Slice

Within each vertical slice, SoonMonoCleanStore adheres to the principles of Clean Architecture, providing a clear separation of concerns and responsibilities across layers.

### Domain Layer

The Domain Layer in each slice encapsulates the core business logic and rules specific to that feature. For example, the `Customer` entity in the 'Customer' slice.

- **Entities**: Domain entities, such as `Customer`, hold the business state and behavior, embodying the core business rules.

### Application Layer (Use Cases)

The Application Layer within a slice houses specific business use cases and their corresponding handlers. For instance, the 'Customer' slice has `CustomerSlices.UseCases`.

- **Use Cases**: Each feature defines its use cases and handlers, implementing business logic unique to that slice.

- **MediatR and CQRS**: SoonMonoCleanStore utilizes MediatR for command and query handling, ensuring a clean separation of responsibilities.

### Infrastructure Layer

The Infrastructure Layer in a vertical slice manages data access, integration with external services, and other technical details related to that feature. 

- **Repositories**: Repositories, such as `CustomerSlices.Repository`, handle data access and mapping between domain and database models.

- **Dependency Injection**: The Infrastructure Layer employs Dependency Injection to provide essential services to other layers.

### Cross-Cutting Concerns

Shared functionalities and object mapping are centralized in the 'Infrastructure.Mapper' project, enhancing consistency and reusability throughout the application.

## Adding New Modules

To add a new module or feature to SoonMonoCleanStore, follow these steps:

1. **Create a New Vertical Slice**: Start by creating a new vertical slice for the feature. Each slice should have its own set of Domain, Application, Infrastructure, and UI layers.

2. **Implement Clean Architecture**: Within the new slice, adhere to Clean Architecture principles, separating concerns across layers as described above.

3. **Integrate with Shared Components**: Utilize the 'Infrastructure,' 'DapperPersistence,' and 'SharedKernel' projects for shared code, data access, and common functionalities.

4. **Configure Dependency Injection**: In the Infrastructure Layer, configure dependency injection to provide services to other layers within the slice.

By following these steps, you can seamlessly integrate new modules into SoonMonoCleanStore while maintaining architectural consistency and modularity.

## Conclusion

SoonMonoCleanStore's architectural design, driven by vertical slices and Clean Architecture principles, offers a scalable, maintainable, and intuitively organized backend API. The 'Screaming Architecture' ensures that the purpose and functionality of the application are immediately apparent, making it easy to manage and expand.

