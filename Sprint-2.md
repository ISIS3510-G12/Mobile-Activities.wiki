# **Business Questions (BQs)**  
- List of business questions to be implemented.  
- Type of each question and its rationale.  

# **Analytics Pipeline (AP)**  
- Description of the analytics pipeline design.  
- Diagram of the pipeline.  

# **Architectural Design (AD)**  

## MVVM (Model-View-ViewModel) Pattern
The MVVM architectural pattern is fundamental for structuring applications by clearly separating the user interface from business logic and data handling. Its components are detailed below:

1. View
* Role: The View is the visual representation of the application, responsible for the layout, design, and what the user sees on screen.
* Responsibility: Display data and capture user interactions (clicks, text input, etc.). In MVVM, the View remains as free as possible from business logic, delegating that logic to the ViewModel.
* Importance:
Separation of Concerns: By focusing solely on presentation, the View allows the business logic and data handling to be managed by other layers, facilitating maintainability and scalability.


2. ViewModel
* Role: Acts as an intermediary between the View and the Model.
* Responsibility: Manages presentation logic and the state of the UI. It exposes data and commands (bindings) that the View can consume, ensuring that updates in the Model automatically reflect in the UI and vice versa.
* Importance:
* State Management and Presentation Logic: Centralizes the logic related to the UI, keeping the View free of complex code and facilitating unit testing.

3. Model
* Role: Represents the data layer and the business logic of the application.
* Composition:
  * Repositories: They abstract access to data sources, whether a local database, a remote API, or another source. Repositories transform service data into domain models consumable by the ViewModel.
  * Services: Encapsulate specific business logic that is not directly related to presentation. They can perform operations such as calculations, validations, or coordination among multiple repositories.
* Importance:
* Abstraction of Data Access: Repositories allow changing the data source without affecting the rest of the application, promoting a more flexible and adaptable design.

##  Dependency Injection (DI)
* Description: A design pattern that promotes inversion of control, allowing dependencies to be provided from the outside instead of being created internally.
* Importance:
* Decoupling: Enables components to be modified, replaced, or tested independently.
* Testability: Facilitates injecting fake dependencies (mocks) for unit testing.

# **List of Implemented Features (IF)**  
- Enumeration of all features developed in this sprint.  
