# 🎯 Sprint Feature List 
## Features for Sprint 2

| Feature                                      | Description                                                                                                                                       |
|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **Use of Sensor**                            | Integrates GPS location sensing into the app for real-time map navigation and routing.                                                             |
| **Type 2 Analytics**                         | Answers “Which campus locations are searched most often?” with a visual report to guide UI prioritization.                                         |
| **Context-Aware Functionality**               | Ranks nearby campus buildings by proximity using the user’s current GPS coordinates.                                                              |
| **Smart Feature**                            | University Advisor Bot: conversational assistant that answers campus questions, suggests courses and events, and guides through university services. |
| **User Authentication**                      | Secure login & registration flows with form validation and session management via Supabase.                                                       |
| **Use of External Services**                 | Supabase backend integration managing SQL tables for events, user locations and analytics.                                                         |

## Features for Sprint 3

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
| Filter by Name   | Allows filtering the list of items based on a search query for the name field. When users type in the search box, the items are filtered in real-time, showing only those whose name or title matches the query                         
| Save Favorites     | Allows to save and remove their favorite items (such as buildings) within the application                   

## Features for Sprint 4

| Feature            | Description                                                                                                                                         |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Filters            | Fully implemented filters to facilitate the search for specific buildings, services, faculties, or other campus-related items.                      |
| Services           | New screen showcasing all services offered by the university within the campus, organized for easy navigation.                                      |
| Faculties          | New screen displaying the university's faculties along with the corresponding departments under each one.                                           |
| User Image Profile | New functionality allowing users to personalize their session by uploading and displaying a profile image of their choice.                         |
| Notifications for Favorite Events | New feature that schedules and displays local notifications for users’ favorite events, including reminders one day before upcoming events and immediate alerts for past events.|

---

# 🌟 Value Proposition – Sprint 4

ExplorAndes enhances the campus experience by providing a centralized mobile platform where students, visitors, and staff can effortlessly navigate university spaces and access relevant information. The app integrates a dynamic map feature that allows users to explore various campus components—such as academic buildings, libraries, service centers, and event locations—while also offering curated lists of upcoming cultural, academic, and social events. ExplorAndes ensures users can discover and access key university resources that were previously underutilized or difficult to locate.

To deliver this value, ExplorAndes includes features like the “See All” section for categorized exploration, a smart event calendar, real-time route calculation, and a chatbot for on-demand assistance. Business questions implemented during development—such as identifying the most viewed services, the most searched content types, and peak times for feature usage—have guided the design toward a more personalized and efficient user experience. The proposed revenue model, which involves advertising placements for local businesses and campus departments within the app, aligns monetization with the platform’s ecosystem without compromising usability. With its focus on accessibility, interactivity, and data-driven refinement, ExplorAndes offers a powerful and scalable tool to improve campus life holistically.

---

# 🎯 Implemented Features (IF) – Global Overview

| **Feature** | **Description** |
|-------------|-----------------|
| ![Imagen de WhatsApp 2025-05-23 a las 17 12 23_92a3e8e8](https://github.com/user-attachments/assets/75c05efb-2938-4516-a349-7e191d3f5dbb) | New screen showcasing all services offered by the university within the campus, organized for easy navigation. Data is locally stored using `SharedPreferences`, and information from Supabase is fetched using multithreading to avoid blocking the main UI thread. Images are cached to allow fast loading and offline access. |
| ![Imagen de WhatsApp 2025-05-23 a las 17 12 23_ea3315f5](https://github.com/user-attachments/assets/a30b26cd-358f-4c69-a053-c45d4639603e) | New screen displaying the university's faculties along with the corresponding departments under each one. It uses local storage (`SharedPreferences`) and fetches data from Supabase through multithreading to ensure smooth UI performance. Images are also cached for better performance and offline support. |
| ![Imagen de WhatsApp 2025-05-23 a las 17 12 22_65c86bff](https://github.com/user-attachments/assets/6cee5811-7a99-4091-949b-00a99f4e408b) | New functionality allowing users to personalize their session by uploading and displaying a profile image of their choice. The selected image is saved locally on the device, ensuring persistence between sessions and visibility even without internet connectivity. |
| ![Imagen de WhatsApp 2025-05-23 a las 17 51 18_8118aa4e](https://github.com/user-attachments/assets/8de25df4-b5cf-4a26-a9a6-33067835ec52) | New functionality that allows users to filter the displayed items for most entities in the "See All" view by clicking the button to the right of the search bar. Users can filter by building or block for most entities, and by date for events, making it easier to find relevant information quickly. |
| ![favorites events](https://github.com/user-attachments/assets/44ba58c2-6690-41c4-8975-23e9448b414a) | New functionality that allows users to receive local notifications for their favorite events. Notifications are scheduled to remind users one day before upcoming events and immediately notify them if an event has already passed. Since favorites are stored locally using SQLite, notifications will work reliably even without an internet connection, ensuring users stay informed at all times. This enhances the user experience by providing timely reminders based on locally saved data. |

**Additionally**, both the *Services* and *Faculties* features include their corresponding detail views:

- **Services Detail View:** When a user selects a specific service, they are taken to a dedicated screen that provides more detailed information.
- **Faculties Detail View:** Selecting a faculty opens a detailed screen showing extended information, including the list of departments under that faculty.



---

# 📌 Business Questions (BQ)

## Sprint 2

| Type | Question | Objective |
|------|----------|-----------|
| 2 – Direct User Experience Improvement | What are the most consulted university events within the application? | Improve user experience by identifying the most relevant events and highlighting them more effectively. |
| 2 – Direct User Experience Improvement | Which types of events (academic, cultural, sports, social) have the lowest attendance rates? | Identify underperforming event types to optimize event offerings and increase engagement. |
| 2 – Direct User Experience Improvement | Which campus locations are searched for most frequently in the navigation feature? | Optimize campus navigation by improving access to the most searched locations and streamlining the UI for faster discovery. |

## Sprint 3

| Type | Question | Objective |
|------|----------|-----------|
| 1 – App's Telemetry | How many unique users started the app each week? | Track weekly active users to assess retention and app growth, ensuring user engagement and stability. |
| 2 – Direct User Experience Improvement | What time of day do users most frequently check university events? | Identify peak engagement times to improve visibility and timing of event notifications. |
| 3 – Features Analysis | What features do users interact with the most in the last month? | Discover the most used features to inform development priorities and enhance the user experience. |


## Sprint 4

| Type | Question | Objective |
|------|----------|-----------|
| 2 – Direct User Experience Improvement | Which content type are searched for most frequently in the see all feature? | Identify the most sought-after content types to prioritize and improve content curation and display. |
| 5 – (2/4): User Experience & Business Value | What are the most consulted services within the application? | Determine which services are most valuable to users to guide both UX optimization and strategic content prioritization aligned with university service goals. |
| 3 – Features Analysis | What time of day do users most frequently calculate route between locations? | Understand usage patterns of the route feature to assess performance demand and inform decisions on interface responsiveness or suggested use times. |


---

# 🛠️ Micro-Optimizations

## HomeScreen View

During this sprint, micro-optimizations were applied to improve the performance of the **HomeScreen View**, as performance profiling revealed noticeable UI jank (slow frames) that affected the overall app smoothness.

### 🧪 Initial Performance Evaluation

Using **Flutter DevTools**, several frames were identified with a `Build` time exceeding the 16.6 ms threshold required to maintain 60 FPS. One particular frame reached **25.7 ms in the Build phase** and **4.2 ms in the Raster phase**, triggering visible jank.

![Imagen de WhatsApp 2025-05-22 a las 21 21 02_11040c5a](https://github.com/user-attachments/assets/f588d404-7153-4596-8584-7554df57c349)

### 🔧 Optimization Implementation

The following commit includes all changes made to optimize the performance:

🔗 [[Commit](https://github.com/ISIS3510-G12/Dart-G12/commit/3564e83a435115a5d8f5c2ed633ec6013c82371c)](https://github.com/ISIS3510-G12/Dart-G12/commit/3564e83a435115a5d8f5c2ed633ec6013c82371c)

Key improvements included:

* ✅ **Optimizing `PlaceCards`**: Removed redundant logic inside build methods, reduced unnecessary `setState()` calls, and prevented rebuilding of static widgets by using `const` constructors wherever possible.

* ✅ **Improving `OvalsPainterHome`**: This custom painter was simplified to minimize heavy calculations and avoid unnecessary paint operations. Local caching and simpler canvas logic were implemented.

* ✅ **Refactoring `MainScreen`**: The widget tree was reorganized to avoid excessive rebuilds. *Widget hoisting* was applied so that widgets unaffected by state changes do not get rebuilt on each render.

### 🧪 Post-Optimization Evaluation

Initially, the first full build of the screen took around 25.7 ms, causing noticeable delays and fluidity issues. After optimizations, this time was reduced to 20.5 ms, showing a significant improvement.

Furthermore, subsequent operations, such as drawing PlaceCards and running OvalsPainterHome, show an even more noticeable improvement in build and rendering, as they now consistently remain below the critical threshold of 16.6 ms. This ensures much smoother, jank-free performance.

![Imagen de WhatsApp 2025-05-22 a las 21 35 11_a2befc6c](https://github.com/user-attachments/assets/1dae80ac-bd7f-4e14-8031-65dc9f9bd2f0)

---

## RegisterPage View

Micro-optimizations were applied to improve the performance of the **RegisterPage** view. Initial profiling analysis indicated layout overflow issues and unnecessary widget rebuilds that negatively impacted rendering performance and responsiveness.

### 🧪 Initial Performance Evaluation

Using **Flutter DevTools**, a `RenderFlex overflow` warning was detected in the widget tree. This issue caused visual layout bugs and inefficient layout computation. The inspector showed a bottom overflow of **5.3 pixels**, meaning the content exceeded the available viewport height, triggering a layout pass failure.

Additionally, several `Text`, `SizedBox`, and `Padding` widgets were not optimized for rebuilds, and some widgets missed `const` declarations, contributing to inefficient UI performance.

📷 **Initial profiling screenshot**:
![Imagen de WhatsApp 2025-05-22 a las 21 43 30_dc3cf451](https://github.com/user-attachments/assets/b1f4abba-45ee-4242-9539-05ab1408388e)

### 🔧 Optimization Implementation

The following commit includes all the changes made to optimize the performance:

🔗 [[Commit](https://github.com/ISIS3510-G12/Dart-G12/commit/11ffdf71e2e86a378eddbc826721d19d36c565d0)](https://github.com/ISIS3510-G12/Dart-G12/commit/11ffdf71e2e86a378eddbc826721d19d36c565d0)

Key improvements included:

✅ **Resolved RenderFlex overflow**: Reorganized the layout by embedding the `Column` inside a `SingleChildScrollView` to ensure all children fit inside the screen without overflowing vertically.

✅ **Const optimization**: Converted multiple static widgets (like `Text("Create Your Account")`) to `const`, ensuring they are not rebuilt unnecessarily on each render.

✅ **Padding simplification**: Merged redundant `Padding` and `Container` usage, streamlining the widget tree and reducing layout computation time.

✅ **Improved widget tree structure**: Extracted subcomponents that rely on the `RegisterViewModel` into separate widgets to avoid full rebuilds when only a small part of the state changes.

### 🧪 Post-Optimization Evaluation

After applying the optimizations, a second round of profiling was conducted using Flutter DevTools.

The layout overflow issue was resolved, and the view now renders completely within bounds. The widget tree became shallower and more efficient. Build times per frame were reduced, and no frames exceeded the 16.6 ms threshold during scrolling or text input.

📷 **Post-optimization screenshot**:

![Imagen de WhatsApp 2025-05-22 a las 21 45 07_458c4c46](https://github.com/user-attachments/assets/8390822b-d16d-4b31-b9de-f9ef8bac6a74)

## See all  View

Micro-optimizations were applied to improve the performance of the **SeeAll** search bar. Every keystroke triggered an immediate list filtering and full widget-tree rebuild. Profiling showed rapid, repeated rebuilds caused frequent UI and raster jank.

### 🧪 Initial Performance Evaluation

Using **Flutter DevTools**, consecutive frames with **Build > 27 ms** and **Raster > 25 ms**, producing multiple red “slow-frame” bars and an average of ~53 FPS—well below the 60 FPS target.  

📷 **Initial profiling screenshot**:
![cap1](https://github.com/user-attachments/assets/e47c4601-e1ea-4172-8f03-3fc45c11e825)

### 🔧 Optimization Implementation

The following commit includes all the changes made to optimize the performance:

🔗 [[Commit](https://github.com/ISIS3510-G12/Dart-G12/commit/2154751a2be739af53e6b07387375c3702aa7c60)](https://github.com/ISIS3510-G12/Dart-G12/commit/2154751a2be739af53e6b07387375c3702aa7c60)

Key improvements included:

✅ **Debounced search**: Added a `Timer`-based debounce (`350 ms`) in `_onSearchChanged`, so filtering only occurs when the user pauses typing.

✅ **Timer cleanup**: Cancelled the active timer in `dispose()` to prevent memory leaks.

### 🧪 Post-Optimization Evaluation

After applying the optimizations, a second round of profiling was conducted using Flutter DevTools.

Jank frames dropped from dozens to a single outlier. The debounced filter eliminates unnecessary computations, reduces widget rebuilds, and restores a fluid, jank-free user experience on SeeAllScreen.

📷 **Post-optimization screenshot**:

![cap2](https://github.com/user-attachments/assets/9e949b2b-52b7-4218-8657-b3289ae4a202)

---


# 🌐 Eventual Connectivity – Sprint 4 Features

## EC-1 - Cache then Network 

Attribute | Details
-- | --
Title/ID | EC-1 Cache then Network
Event Description | The user requests data (e.g., libraries, buildings, events). The app immediately returns cached results while performing a background fetch to Supabase to refresh the data
System Response | Instantly returns cached JSON data from SharedPreferences. Then it asynchronously fetches from Supabase. Once the response is received, it updates the cache and optionally notifies any UI listeners
Possible Antipatterns | - Stale UI: The interface might show outdated data.- Silent failures: The background fetch might fail without notifying the user.- Broken images: Image URLs may no longer be valid, leading to blank or broken image displays
Caching and Retrieving Strategy | Cache then Network (stale-while-revalidate):1. Attempt to read from SharedPreferences using a unique key.2. Return the parsed list of maps immediately.3. Trigger a background fetch to Supabase.4. If successful, update the cache and optionally refresh the UI
Storage Type | SharedPreferences (local key-value storage)
Stored Data Type | List<Map<String, dynamic>> stored as a JSON string. Each map corresponds to a row from Supabase
Use Case | Ideal for subsequent app sessions. Ensures quick UI response even if data might be slightly outdated

## EC-2 - Network First 
Attribute | Details
-- | --
Title/ID | EC-2 Network First (Cold Start)
Event Description | The user opens the app for the first time, or no cache is present. The app fetches data directly from Supabase to ensure freshness
System Response | Checks for existing cache in SharedPreferences. If none is found, it performs a network request to Supabase. On success, it stores the data and updates the UI. On failure, it displays an empty view or error message
Possible Antipatterns | - Slow initial load: Users may see loading spinners during the first request.- No fallback: If there's no network, nothing can be displayed.- Poor offline experience: No asset fallback or default data provided
Caching and Retrieving Strategy | Network First:1. Check for existing cache.2. If none, perform a fetch from Supabase.3. If successful, save to SharedPreferences and update the UI.4. If it fails, show an error or empty state
Storage Type | SharedPreferences (used after initial network fetch)
Stored Data Type | List<Map<String, dynamic>> as a JSON string
Use Case | Ideal for first-time app launches or when guaranteed up-to-date data is required

---

# 💾 Local Storage Strategy – Sprint 4

We selected SharedPreferences, SQLite, and Hive as part of our local storage strategy to provide a balance between performance, flexibility, and data integrity. SharedPreferences offers a lightweight solution ideal for storing small, structured datasets that need to be accessed quickly, especially during app startup or in offline conditions. Hive brings high-speed data access and is well-suited for handling structured but schema-flexible content, making it perfect for scenarios that demand quick read/write cycles and efficient state persistence. SQLite, on the other hand, provides robust support for relational data and complex queries, which is essential when working with structured records, logs, or data models that benefit from indexing and transactional consistency. Together, these technologies allow for fast access to frequently used data, seamless user experiences during connectivity changes, and the ability to handle both simple preferences and more sophisticated datasets within the same architecture.

---

# 🧵 Multi-Threading & Concurrency – Sprint 4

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

# ⚡ Caching Strategy – Sprint 4

In our project, we implemented CachedNetworkImage alongside an LRU (Least Recently Used) cache strategy to optimize image handling in an application rich in visual content. This combined approach enhances performance by ensuring that frequently accessed images—such as those representing laboratories, classrooms, and other campus spaces—are stored locally and loaded instantly on repeated views. CachedNetworkImage simplifies this by automatically caching images after the first download and managing storage with minimal setup, while the LRU cache adds an extra layer of efficiency by maintaining only the most recently used and relevant images in memory. This is particularly valuable in resource-constrained environments, as it prevents memory overload and accelerates UI rendering without manual intervention. Additionally, both solutions contribute to better connectivity resilience and data efficiency: users can access previously viewed content even in low or no-network conditions, and redundant image downloads are avoided, reducing mobile data usage. Together, these caching mechanisms ensure a seamless, fluid, and reliable visual experience across the application.

---

# Ethics Component

[Ethics Component](https://youtu.be/gCshsSZSJXQ)

---
# Link to repository and APK

[ExplorAndes Repository](https://github.com/ISIS3510-G12/Dart-G12)

[App distribution](https://appdistribution.firebase.google.com/testerapps/1:461812428617:android:bf4a702ceb3ecc69f1b498/releases/1l89hfdhd9r6o?utm_source=firebase-console)

---

# Contribution Report

> **Note:** This project was developed through a strong collaborative effort.  
> All team members were involved in building the core components, ensuring consistency and cohesion throughout the implementation.  
> While specific areas had designated leads, every contribution was collectively reviewed, tested, and refined.  
>  
> This approach allowed us to maintain a unified vision and high-quality output across the board.

# Laura Carretero's Contributions:

- Record ethics video
- Identify and analyze micro-optimizations
- Implement the View All Faculties feature, including integration of network caching, local storage, and multi-threading strategies
- Implement the ability to view a faculty with its information, including integration of network caching, local storage, and multithreading strategies.

# Juan Rios's Contributions:

- Record ethics video
- Identify and analyze micro-optimizations
- Implement the View All Services feature, including integration of network caching, local storage, and multi-threading strategies
- Implement the ability to view a service with its information, including integration of network caching, local storage, and multithreading strategies.
- Implementing user image customization.

# Samuel Hernandez's Contributions:

- Record ethics video
- Identify and analyze micro-optimizations
- Implement the correct functioning of the filters