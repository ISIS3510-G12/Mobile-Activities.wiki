# **Business Questions (BQs)**  
- List of business questions to be implemented.  
- Type of each question and its rationale.  

# **Analytics Pipeline (AP)**  
- Description of the analytics pipeline design.  
- Diagram of the pipeline.  

# Architectural Design (AD)

## MVVM (Model-View-ViewModel) Pattern
The MVVM architectural pattern is fundamental for structuring applications by clearly separating the user interface from business logic and data handling. Its components are detailed below:

### 1. View
- **Role:**  
  The View is the visual representation of the application, responsible for the layout, design, and what the user sees on screen.
- **Responsibility:**  
  Display data and capture user interactions (clicks, text input, etc.). In MVVM, the View remains as free as possible from business logic, delegating that logic to the ViewModel.
- **Importance:**  
  **Separation of Concerns:** By focusing solely on presentation, the View allows the business logic and data handling to be managed by other layers, facilitating maintainability and scalability.

![image](https://github.com/user-attachments/assets/a122672d-daed-4a4d-b4c9-b0d9c39d1c05)  
*Diagram source: Adapted from the official Flutter documentation.*


### 2. ViewModel
- **Role:**  
  Acts as an intermediary between the View and the Model.
- **Responsibility:**  
  Manages presentation logic and the state of the UI. It exposes data and commands (bindings) that the View can consume, ensuring that updates in the Model automatically reflect in the UI and vice versa.
- **Importance:**  
  **State Management and Presentation Logic:** Centralizes the logic related to the UI, keeping the View free of complex code and facilitating unit testing.

![image](https://github.com/user-attachments/assets/36f5f129-a7da-45ad-bea2-f8aad24f8024)  
*Diagram source: Adapted from the official Flutter documentation.*


### 3. Model
- **Role:**  
  Represents the data layer and the business logic of the application.
- **Composition:**  
  - **Repositories:**  
    Abstract access to data sources, whether a local database, a remote API, or another source. Repositories transform service data into domain models consumable by the ViewModel.
  - **Services:**  
    Encapsulate specific business logic that is not directly related to presentation. They can perform operations such as calculations, validations, or coordination among multiple repositories.
- **Importance:**  
  **Abstraction of Data Access:** Repositories allow changing the data source without affecting the rest of the application, promoting a more flexible and adaptable design.

![image](https://github.com/user-attachments/assets/ddbfa75b-53ed-4e68-acf2-ea5a2bc91dd6)  
*Diagram source: Adapted from the official Flutter documentation.*


### Repositories
Repositories serve as the primary source of data for the application. They are responsible for retrieving information from services and transforming it into domain models that ViewModels can easily consume. Each type of data managed in the application should have its dedicated repository.

**Key Responsibilities:**
- **Caching:**  
  Manage logic to temporarily store data, enhancing performance and enabling offline access.
- **Error Handling:**  
  Implement strategies to capture and manage exceptions during data retrieval or processing.
- **Retry Logic:**  
  Define mechanisms to retry failed operations, ensuring application resilience against temporary failures.
- **Data Updates:**  
  Handle data refresh and synchronization based on new information or user actions.
- **Service Polling:**  
  Periodically query services to obtain updated data.

![image](https://github.com/user-attachments/assets/6682adac-fe4e-45a8-8d5d-4483bad8816e)  
*Diagram source: Adapted from the official Flutter documentation.*


### Services
Services reside in the lowest layer of the architecture and encapsulate API endpoints. They expose asynchronous response objects such as Future and Stream and are stateless classes.

**Examples of Data Sources a Service Might Encapsulate:**
- **Underlying Platforms:**  
  APIs specific to iOS, Android, or other platforms.
- **REST Endpoints:**  
  Web services providing data in JSON format, among others.
- **Local Files:**  
  File systems or local databases.

![image](https://github.com/user-attachments/assets/e632b905-7311-4483-91ec-dff18c62835d)  
*Diagram source: Adapted from the official Flutter documentation.*


### Dependency Injection (DI)
Dependency Injection is a design pattern that externalizes the creation and provisioning of an object’s dependencies, shifting the responsibility from the component itself to an external mechanism. Instead of a class instantiating its own dependencies, they are "injected" into the class, typically through constructor parameters or setter methods. This approach, also known as inversion of control, results in several key benefits:

- **Loose Coupling:**  
  Components do not create their own dependencies, making them less dependent on specific implementations. This decoupling allows individual parts of the system to be modified, replaced, or extended without impacting others.
- **Enhanced Testability:**  
  By injecting dependencies from the outside, it becomes straightforward to substitute real dependencies with mocks or stubs during testing. This isolation makes unit testing more efficient and reliable.

![image](https://github.com/user-attachments/assets/2096b7b7-c821-4f3c-9fb9-9c91667d764d)  
*Diagram source: Adapted from Moh Asif, Medium – "Dependency Injection in Flutter" ([Read article](https://medium.com/@moh.asif/scaling-the-flutter-verse-dependency-injection-in-flutter-16ac576ba1f1))*


# **List of Implemented Features (IF)**  
- Enumeration of all features developed in this sprint.  
