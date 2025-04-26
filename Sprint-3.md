# 🎯 Sprint 3 Implemented Features (IF)

## Features for Sprint 2

| Feature                                      | Description                                                                                                                                       |
|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **Use of Sensor**                            | Integrates GPS location sensing into the app for real-time map navigation and routing.                                                             |
| **Type 2 Analytics**                         | Answers “Which campus locations are searched most often?” with a visual report to guide UI prioritization.                                         |
| **Context-Aware Functionality**               | Ranks nearby campus buildings by proximity using the user’s current GPS coordinates.                                                              |
| **Smart Feature**                            | University Advisor Bot: conversational assistant that answers campus questions, suggests courses and events, and guides through university services. |
| **User Authentication**                      | Secure login & registration flows with form validation and session management via Supabase.                                                       |
| **Use of External Services**                 | Supabase backend integration managing SQL tables for events, user locations and analytics.                                                         |

## Visual Features Implemented

| Feature               | Description                                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Card Details           | Displays comprehensive information about campus entities (buildings, events, labs, etc.) in a concise card layout for quick reference.               |
| Edit Profile          | Enables users to update personal information, profile picture, and account settings through a user-friendly form interface.                            |
| Home Page             | Central dashboard showcasing featured campus locations, upcoming events, and shortcuts to key services for fast access.                               |
| Sign-In Page          | Secure authentication screen where users enter credentials to gain access to personalized app features.                                               |
| Interactive Map       | Google Maps–based graph view that plots campus landmarks and routes, providing real-time navigation and pathfinding between points of interest.        |
| Notifications Center  | Calendar-style overview of user-saved events, organized by date to ensure important activities and reminders are always visible.                      |
| Profile View          | Summary page for account management, displaying user details, preferences, activity history, and quick links to profile-related settings.             |
| User Authentication    | Guided sign-up flow that collects essential user data, verifies credentials, and creates a new account in the system.                                  |
| View All Items        | Aggregated list of every event, lab session, and resource stored in the database, allowing users to browse and filter all available campus offerings. |
| Welcome Screen        | Introductory landing page that greets users and provides a smooth transition into the main application experience.                                     |
| Introduction Page     | Onboarding tutorial that highlights core app features and instructs new users on how to navigate campus using the application.                         |


### Filter by Name in See All View

This feature allows users to filter the list of items in the "See All" screen based on a search query for the name field. When users type in the search box, the items are filtered in real-time, showing only those whose name or title matches the query

<div style="display: flex;">
  <img src="https://github.com/user-attachments/assets/74a74bd7-dace-4002-b9b8-812893dd558a" alt="Imagen 1" width="300" />
  <img src="https://github.com/user-attachments/assets/01ef70aa-8b4f-4df5-bc73-a3af2a2fcb2a" alt="Imagen 2" width="300" />
</div>

### Save and Remove Favorites

This feature allows users to save and remove their favorite items (such as buildings) within the application. Users can mark an item as a favorite by tapping the heart icon, which is reflected immediately in the UI. Conversely, users can also remove an item from their favorites by tapping the heart icon again

<div style="display: flex;">
  <img src="https://github.com/user-attachments/assets/b892ed0f-1948-4e14-ab74-4c171b80a27b" alt="Imagen 1" width="300" />
  <img src="https://github.com/user-attachments/assets/d0da873e-c608-4975-9043-d442253af722" alt="Imagen 2" width="300" />
</div>

---

# 📌 Business Questions (BQs) for Sprint 3

## Type 1 - App's Telemetry
- **📉 How many unique users started the app each week?**  
  *Objective*: Track weekly active users to assess user retention and app growth over time. This will help in understanding user acquisition trends and overall app health.  
  *Justification*: This question monitors the internal performance of the app by tracking user engagement. It's related to app usage metrics, which are internal telemetry data used to monitor and evaluate the app’s performance in terms of active users, crucial for development and stability analysis.

## Type 2 - Direct User Experience Improvement
- **📅 What time of day do users most frequently check university events?**  
  *Objective*: Identify peak times during which users engage with university events, allowing us to optimize event visibility and push notifications for better engagement.  
  *Justification*: This question aims to improve the daily user experience by identifying optimal times for event notifications, improving the overall app usage. It focuses on how users interact with events, allowing us to enhance their experience by tailoring content delivery times. The information will be used directly to optimize the app's event features for the user.

## Type 3 - Features Analysis
- **📊 What features do users interact with the most in the last month?**  
  *Objective*: Identify the most used features in the app over the last month to inform future development priorities, optimize the user experience, and enhance the most popular functionalities.  
  *Justification*: This question focuses on analyzing the features that users engage with the most, helping the business decide whether to prioritize, enhance, or remove certain features. It is related to the analysis of existing app functionalities to inform decisions on future developments and UI/UX updates. The goal is to optimize the app by ensuring that the most popular features are continuously improved or maintained, which is essential for keeping users engaged.
---

# 🌐 Eventual Connectivity Strategies

## EC-1 - Cache then Network

| **Attribute**                 | **Details** |
|------------------------------|-------------|
| **Title/ID**                 | EC-1 Cache then Network |
| **Event Description**        | User requests data (e.g. libraries, buildings, events). The app returns locally cached results immediately while a background fetch to Supabase refreshes the data |
| **System Response**          | Returns a cached JSON dataset from `SharedPreferences` instantly. Then asynchronously queries the Supabase backend. When the response arrives, it parses the result, updates the cache, and optionally notifies listeners |
| **Possible Antipatterns**    | - **Stale UI**: UI shows outdated data unless re-fetched or re-rendered.<br>- **Silent failures**: Background fetch might fail without notifying the UI.<br>- **Blank image fallback**: Since images are stored as network URLs (not embedded or local files), if the image is missing or unreachable, a blank or broken image may display |
| **Caching and Retrieving Strategy** | Cache then Network (*stale-while-revalidate*):<br>1. Attempt to read cached data from `SharedPreferences` using a unique key.<br>2. Return parsed list of maps immediately.<br>3. Trigger background fetch from Supabase.<br>4. Parse and re-save fresh data into cache for future sessions |
| **Storage Type**             | SharedPreferences: Lightweight key-value store on device. Used to persist JSON-encoded data as a String under a unique key |
| **Stored Data Type**         | List<Map<String, dynamic>> stored as a JSON string. Each map corresponds to a row returned from Supabase, preserving original fields (e.g., name, id, block, etc.) |


*Justification*: This strategy is optimized for perceived performance. Users see results instantly, even if stale. It reduces loading spinners and improves UX, especially in poor network conditions. Background revalidation ensures eventual consistency without blocking UI. This fits well for datasets that don't require immediate real-time accuracy (e.g., locations, laboratories)


---

# 💾 Local Storage Strategy

In our application, we implemented a local storage service using SharedPreferences as the primary solution for managing structured data. This approach allows us to keep information available even in offline situations, significantly improving the user experience.

Key features of the implementation:

**Structured storage:**

* We use a JSON serialization system to store lists of complex data.

* Each set of information is stored under a uniquely identifiable key.

* The structure allows data to be retrieved in its original format.

**Design advantages:**

* Simple and consistent interface for all persistence operations.

* Complete decoupling between the storage layer and the rest of the application.

This implementation with SharedPreferences guarantees reliable data persistence, keeping it available not only between application sessions but even after device restarts, ensuring that information is always accessible when needed. The system offers high performance in read and write operations, with optimized JSON serialization and deserialization processes that allow for rapid data access in most usage scenarios.

---

# 🧵 Multi-Threading Strategy

To ensure optimal performance in mobile environments, we implement concurrency strategies that combine **Futures** for non-blocking asynchronous operations, **Isolates** for task-intensive parallel processing, and **unawaited** for background executions without affecting the main workflow. These techniques enable efficient data loads, silent updates, and handling of complex processes without compromising interface fluidity, optimizing both resource usage and the end-user experience under varying network conditions.

**Future:** We use Futures to manage asynchronous operations such as API calls and local cache access. This allows the UI to remain responsive while these operations are completed in the background, preventing the app from freezing during network requests or storage reads.

**Isolates:** For heavy data processing, such as parsing and transforming complex lists of locations, we employ isolates. This technique runs intensive work on a separate thread, protecting the main UI thread and preventing drops in visual performance.

**unawaited:** This strategy allows us to initiate background update operations without blocking the main flow of the app. When cached data is available, we immediately display it to the user while silently triggering an update with the latest data from the server.

**Future.wait:** We combine multiple asynchronous requests to execute them in parallel, significantly reducing the overall load time when we need to retrieve multiple sets of data simultaneously. This is especially useful during app startup or during full refreshes.

**compute:** We use this feature to delegate processing-intensive tasks to secondary threads, keeping the user interface fluid while preparing data for display.

These strategies work together to create an optimal user experience where:
- The app responds instantly with local data when available
- Data updates occur without interrupting user interaction
- Complex processing does not impact visual performance
- The app efficiently handles slow or intermittent connections
- Device resource and battery consumption is minimized

---

# ⚡ Caching Strategy

In our project, we implemented CachedNetworkImage to manage the image cache because it is ideal for an application with a high visual content. This technical solution offers advantages that improve the end-user experience.

The main benefit lies in optimized performance. By storing images locally after their initial download, we eliminate wait times on subsequent visits to the same content. This is especially important when users repeatedly consult information about laboratories, classrooms, and campus spaces, allowing for fluid and instant navigation.

Connectivity management is another key advantage. In environments with congested networks or areas of irregular coverage, the cache guarantees continuous access to visual content even during connection interruptions. Users can continue to view images of physical spaces without depending on a stable connection at all times.

Regarding efficiency, this solution significantly reduces mobile data consumption by avoiding redundant downloads of the same visual material. Furthermore, the implementation requires minimal configuration while providing automatic mechanisms to manage storage space, deleting old content when necessary but preserving the most relevant images.

---

# Ethics Component

---
# Link to repository and APK

---

# Contribution Report

> **Note:** This project was developed through a strong collaborative effort.  
> All team members were involved in building the core components, ensuring consistency and cohesion throughout the implementation.  
> While specific areas had designated leads, every contribution was collectively reviewed, tested, and refined.  
>  
> This approach allowed us to maintain a unified vision and high-quality output across the board.

# Laura Carretero's Contributions:

- **Strategies**
  - Local Storage with SharedPreferences
  - Image Caching  
  - Multithreading  
  - Connectivity Utilities  

- Card Details

- Edit Profile

- Home Page

- Profile view 

- User Authentication

- View All Items

- Welcome View

- Context-Aware Functionality

- Smart Feature

- Record ethics video

- Design database structure

- Design application repositories structure  

- Implement BQ type 2: What are the most consulted university events within the application?

# Juan Rios's Contributions:

- **Strategies**
  - Local Storage with SharedPreferences
  - Image Caching  
  - Multithreading  
  - Connectivity Utilities  

- Card Details

- Home Page

- Profile view 

- View All Items

- Notification Center

- Interactive map

- Use of Sensor

- Context-Aware Functionality 

- Smart Feature

- Record ethics video

- Build graph and implement Dijkstra's algorithm

- Implement BQ type 2: Which campus locations are searched for most frequently in the navigation feature?





