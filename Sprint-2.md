### Repositories  

- **Application Repository:** [[Dart-G12](https://github.com/ISIS3510-G12/Dart-G12.git)](https://github.com/ISIS3510-G12/Dart-G12.git)  
- **[Analytics](https://github.com/ISIS3510-G12/Analytics.git) Pipeline Repository:** [Analytics](https://github.com/ISIS3510-G12/Analytics.git)

# 📌 Business Questions (BQs) Implemented in This Sprint

During this sprint, we implemented the following Business Questions (BQs), categorized by type:

## Type 2 - Direct User Experience Improvement

- **📅 What are the most consulted university events within the application?**
- **📉 Which types of events (academic, cultural, sports, social) have the lowest attendance rates?**
- **📍 Which campus locations are searched for most frequently in the navigation feature?**

*Objective*: Improve the user experience by identifying the most relevant events and optimizing the navigation feature based on user searches. Understanding these patterns enables us to enhance event visibility, refine event recommendations, and improve campus wayfinding efficiency.

## Type 3 - Features Analysis

- **📊 Which campus zones exhibit the highest engagement with specific application features (e.g., navigation, event calendar), and how do usage patterns differ across these zones?**

*Objective*: Analyze how different application features are used across campus zones to determine which functionalities provide the most value. This analysis allows us to pinpoint underutilized features that may require optimization, simplification, or removal, leading to a more efficient and intuitive system.

---

# 🎯 Justification for Business Questions and Implemented Screens

The selection of these business questions aligns with the application's core purpose: providing an **interactive map** that enhances navigation and event accessibility within the university. By implementing these BQs, we ensure that the application effectively meets users' needs through **data-driven improvements in usability and feature optimization**.

The developed screens in this sprint reflect essential functionalities that enhance both usability and overall campus experience. These include:

## 🏛️ Facilitating Mobility Within the Campus

- 🎨 **Navigation and Directions Screen**: Enables users to find the most efficient routes to their destinations within the university, reducing navigation time and improving accessibility.
- 📌 **Identification of frequently visited locations**: Helps refine campus signage and accessibility features based on user search trends.

## 🌟 Enhancing User Experience

- 🏠 **Home Screen**: Designed to provide easy access to critical campus locations, university events, and essential services.
- 📊 **Data-driven UI Improvements**: By addressing questions such as “Which locations are most frequently searched?” or “Which campus zones experience the highest interaction with certain features?”, the interface adapts dynamically to prioritize relevant content.

## 📈 Analyzing Key Feature Usage

- 📍  Tracking interactions with functionalities such as campus navigation, step-by-step guidance, and event consultation.
- 🛠️ **Enhancing Interface Usability**: Insights from feature usage patterns enable optimizations that make the application more intuitive and user-friendly.
- 🔄 **Data-Driven Decision Making**: Evaluating which functionalities are essential, and which require improvement, helps refine the app to maximize student engagement and satisfaction.

---
The **selected Business Questions** ensure that the implemented features are not only **relevant** but also contribute to **continuous application improvements**. By focusing on event engagement, campus mobility, and feature usability, we create a more **intuitive and valuable tool** for students and visitors. This iterative approach allows us to refine the user experience progressively, ensuring the app evolves based on actual usage data and user needs. 

# 📊 Analytics Pipeline (AP) 

## 📝 Description of the analytics pipeline design.

This pipeline extracts, processes, and analyzes data from Supabase to generate insights, which are displayed in a Streamlit dashboard. Below is a step-by-step breakdown of the pipeline's workflow:

**1. Data Extraction (Supabase - data_pipeline.py)**

The pipeline begins by extracting raw data from a PostgreSQL database (Supabase). This extraction process ensures that the latest data is fetched, providing up-to-date insights for the analysis. The extraction includes retrieving all relevant data that will be processed in later steps

The extraction ensures that the latest data is retrieved each time the pipeline runs

**2. Data Transformation (data_pipeline.py)**

Once the raw data is extracted, the pipeline moves on to the data transformation phase. During this step, the data undergoes the following processes:

* Cleaning any irrelevant or missing data is removed or handled.
* Data is enhanced by adding calculated fields or combining multiple data sources.
* Data is grouped and summarized to facilitate analysis.

The transformed data is then prepared for further analysis and visualization.

**3. Data Load (data_pipeline.py - data/.csv)**

After the data has been processed and transformed, the final insights are saved into CSV files. These CSV files are stored in the /data/ directory, ready to be consumed by the visualization tool. The data is stored in a format optimized for easy access and integration with the dashboard. Each question is answered in a csv file

**4. Data Visualization (dashboard.py)**

The last step of the pipeline is data visualization. Using Streamlit, the processed and transformed data is loaded into the dashboard. Here, charts and metrics are displayed to showcase the insights from the data.

This provides a user-friendly interface where users can explore the results and derive actionable insights

## 🖼️ Diagram of the pipeline.

![image](https://github.com/user-attachments/assets/3a53d2e8-a50f-4bd6-881c-84a4a3ce9c25)

# 🏢 Architectural Design (AD) 

## 🌐 MVVM (Model-View-ViewModel) Pattern 
The MVVM architectural pattern is fundamental for structuring applications by clearly separating the user interface from business logic and data handling. Its components are detailed below:

### 1. 👁️ View 
* **Role:**  
  The View is the visual representation of the application, responsible for the layout, design, and what the user sees on screen.
* **Responsibility:**  
  Display data and capture user interactions (clicks, text input, etc.). In MVVM, the View remains as free as possible from business logic, delegating that logic to the ViewModel.
* **Importance:**  
  ✨ **Separation of Concerns:** By focusing solely on presentation, the View allows the business logic and data handling to be managed by other layers, facilitating maintainability and scalability.

![image](https://github.com/user-attachments/assets/a122672d-daed-4a4d-b4c9-b0d9c39d1c05)  
_Diagram source: Adapted from the official Flutter documentation._

### 2. 🤖 ViewModel 
* **Role:**  
  Acts as an intermediary between the View and the Model.
* **Responsibility:**  
  Manages presentation logic and the state of the UI. It exposes data and commands (bindings) that the View can consume, ensuring that updates in the Model automatically reflect in the UI and vice versa.
* **Importance:**  
  ⚖️ **State Management and Presentation Logic:** Centralizes the logic related to the UI, keeping the View free of complex code and facilitating unit testing.

![image](https://github.com/user-attachments/assets/36f5f129-a7da-45ad-bea2-f8aad24f8024)  
_Diagram source: Adapted from the official Flutter documentation._

### 3. 💰 Model
* **Role:**  
  Represents the data layer and the business logic of the application.
* **Composition:**  
  **Repositories:** Abstract access to data sources, whether a local database, a remote API, or another source. Repositories transform service data into domain models consumable by the ViewModel.  
  **Services:** Encapsulate specific business logic that is not directly related to presentation. They can perform operations such as calculations, validations, or coordination among multiple repositories.
* **Importance:**  
  ♻️ **Abstraction of Data Access:** Repositories allow changing the data source without affecting the rest of the application, promoting a more flexible and adaptable design.

![image](https://github.com/user-attachments/assets/ddbfa75b-53ed-4e68-acf2-ea5a2bc91dd6)  
_Diagram source: Adapted from the official Flutter documentation._

## 📚 Repositories 
Repositories serve as the primary source of data for the application. They are responsible for retrieving information from services and transforming it into domain models that ViewModels can easily consume.

Key Responsibilities:
* 🔄 **Caching:** Manage logic to temporarily store data, enhancing performance and enabling offline access.
* ⚠️ **Error Handling:** Implement strategies to capture and manage exceptions during data retrieval or processing.
* ⏳ **Retry Logic:** Define mechanisms to retry failed operations, ensuring application resilience against temporary failures.
* 🔄 **Data Updates:** Handle data refresh and synchronization based on new information or user actions.
* 📊 **Service Polling:** Periodically query services to obtain updated data.

![image](https://github.com/user-attachments/assets/6682adac-fe4e-45a8-8d5d-4483bad8816e)  
_Diagram source: Adapted from the official Flutter documentation._

## 🛠️ Services 
Services reside in the lowest layer of the architecture and encapsulate API endpoints. They expose asynchronous response objects such as Future and Stream and are stateless classes.

Examples of Data Sources a Service Might Encapsulate:
* **🌐 Underlying Platforms:** APIs specific to iOS, Android, or other platforms.
* **📝 REST Endpoints:** Web services providing data in JSON format, among others.
* **📂 Local Files:** File systems or local databases.

![image](https://github.com/user-attachments/assets/e632b905-7311-4483-91ec-dff18c62835d)  
_Diagram source: Adapted from the official Flutter documentation._

## ⚖️ Dependency Injection (DI) 
Dependency Injection is a design pattern that externalizes the creation and provisioning of an object’s dependencies, shifting the responsibility from the component itself to an external mechanism.

Benefits:
* 🛠️ **Loose Coupling:** Components do not create their own dependencies, making them less dependent on specific implementations. This allows modifying or replacing individual parts of the system without impacting others.
* ⚙️ **Enhanced Testability:** Injecting dependencies externally makes it easier to replace real dependencies with mocks or stubs during testing, improving unit test efficiency.

![image](https://github.com/user-attachments/assets/2096b7b7-c821-4f3c-9fb9-9c91667d764d)   
_Diagram source: Adapted from Moh Asif, Medium – "Dependency Injection in Flutter"_
([Read article](https://medium.com/@moh.asif/scaling-the-flutter-verse-dependency-injection-in-flutter-16ac576ba1f1))

# 📃 List of Implemented Features (IF) 

### Use of Sensor
We implemented GPS location in the Flutter application, which helps the user navigate the map.

![Imagen de WhatsApp 2025-03-21 a las 18 53 55_26785b01](https://github.com/user-attachments/assets/b8221706-126e-4ec2-9d22-dcc31bbbea1e)

### Functionality that answers Type 2 questions  

We answered the question: **Which campus locations are searched for most frequently in the navigation feature?"**  

![Search Frequency](https://github.com/user-attachments/assets/c23d0748-c2e4-4b1e-9b60-a72fe7fb2a61)  

*The image displays a data visualization highlighting the most frequently searched locations on campus, providing insights into user navigation patterns.*

### Context-Aware Functionality 
Our application prioritizes nearby locations based on the user's current GPS position. For example, when displaying campus buildings, the closest ones appear first, ensuring a more relevant and efficient navigation experience.

![Imagen de WhatsApp 2025-03-21 a las 19 03 19_033284f2](https://github.com/user-attachments/assets/64e68f6b-d0a7-40d2-ad3e-cdf9fed57aa8)

### Smart Feature  

We optimize the user experience by displaying a more detailed path, making navigation clearer and more intuitive.  

![Imagen de WhatsApp 2025-03-21 a las 19 09 51_0cb02459](https://github.com/user-attachments/assets/b5849195-2856-44f1-8dfe-923c90e53606)


### User Authentication 

This section displays the user login and registration process in the application.

![Imagen de WhatsApp 2025-03-21 a las 19 14 30_b9ecf511](https://github.com/user-attachments/assets/e6f5c265-7ca8-4e80-933d-90c4ea418130)
![Imagen de WhatsApp 2025-03-21 a las 19 15 58_1b00aa15](https://github.com/user-attachments/assets/08423f40-2692-4640-89e1-65de22cff625)
![Imagen de WhatsApp 2025-03-21 a las 19 15 58_012cd8bd](https://github.com/user-attachments/assets/f12af5b4-1c6c-486c-80ff-e8c93b932128)

### Use of External Services 

The external service we use is our backend, which consists of SQL tables in Supabase. These tables store and manage data, such as events and user locations, allowing for efficient data management and analysis.

![image](https://github.com/user-attachments/assets/9acba29f-7ce5-46f6-81d7-f4b27bc4ef3c)

# For backend access, please contact **[jd.riosn1@uniandes.edu.co](mailto:jd.riosn1@uniandes.edu.co)**.

# Ethics components

[Ethics components](https://youtu.be/e0YC5XZlSCk)