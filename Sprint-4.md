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



# 🌟 Value Proposition – Sprint 4

Lorem

---

# 🎯 Implemented Features (IF) – Global Overview


Feature | Descripción
-- | --
![Imagen de WhatsApp 2025-05-23 a las 17 12 23_92a3e8e8](https://github.com/user-attachments/assets/75c05efb-2938-4516-a349-7e191d3f5dbb) | New screen showcasing all services offered by the university within the campus, organized for easy navigation.
![Imagen de WhatsApp 2025-05-23 a las 17 12 23_ea3315f5](https://github.com/user-attachments/assets/a30b26cd-358f-4c69-a053-c45d4639603e) | New screen displaying the university's faculties along with the corresponding departments under each one.
![Imagen de WhatsApp 2025-05-23 a las 17 12 22_65c86bff](https://github.com/user-attachments/assets/6cee5811-7a99-4091-949b-00a99f4e408b)| New functionality allowing users to personalize their session by uploading and displaying a profile image of their choice.

Additionally, both the Services and Faculties features include their corresponding detail views:

Services Detail View: When a user selects a specific service, they are taken to a dedicated screen that provides more detailed information.

Faculties Detail View: Selecting a faculty opens a detailed screen showing extended information, including the list of departments under that faculty.

---

# 📌 Business Questions (BQ)

Lorem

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


# 🌐 Eventual Connectivity – Sprint 4 Features

Lorem

---

# 💾 Local Storage Strategy – Sprint 4

Lorem

---

# 🧵 Multi-Threading & Concurrency – Sprint 4

Lorem

---

# ⚡ Caching Strategy – Sprint 4

Lorem

---

# Ethics Component

Video link

---
# Link to repository and APK

[ExplorAndes Repository](https://github.com/ISIS3510-G12/Dart-G12)

APK link

---

# Contribution Report

> **Note:** This project was developed through a strong collaborative effort.  
> All team members were involved in building the core components, ensuring consistency and cohesion throughout the implementation.  
> While specific areas had designated leads, every contribution was collectively reviewed, tested, and refined.  
>  
> This approach allowed us to maintain a unified vision and high-quality output across the board.

# Laura Carretero's Contributions:

- Lorem

# Juan Rios's Contributions:

- Lorem

# Samuel Hernandez's Contributions:

- Lorem