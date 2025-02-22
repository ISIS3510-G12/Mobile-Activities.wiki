# Sprint 1 – Solution Context and Design  

## Problem Definition and Value Proposition 

**Problem Description**  
Students and visitors face difficulties navigating the campus, locating key buildings, learning about historical landmarks, and staying updated on campus events. These challenges lead to confusion, delays, and missed opportunities for engagement.

**Proposed Solution**  
The Campus Map App offers an interactive and user-friendly platform that helps students and visitors navigate the campus efficiently. It enables users to discover important buildings and landmarks and stay informed about upcoming events through real-time notifications and personalized recommendations.

**Revenue Model**  
• Advertisements: Local businesses (cafeterias, bookstores) can advertise within the app, targeting users based on their navigation data.  
• Partnerships: Collaborations with campus services for promoting events and facilities.

## Problem Analysis Using PAS Structure  
| **Problem** | **Alternative** | **Solution** |
|-------------|-----------------|--------------|
| Students struggle to locate buildings, classrooms, libraries, cafeterias, and other key points within the university campus, especially if they are new or if the layout is complex. | They ask security guards, professors, or other students, which can lead to confusion if the information is inaccurate or unclear. They may also check physical or online maps, but these are often general and do not provide real-time, detailed directions. | A smart navigation app that provides precise guidance within the campus. It would include an indoor GPS system with interactive maps and optimized routes, offering real-time directions to classrooms, events, cafeterias, and other important locations. Additionally, it could integrate notifications about events, classroom changes, and campus transportation schedules. |
| **Problem** | **Current Alternative** | **Proposed Solution** |  
|-------------|------------------------|-------------------------|  
| Students often miss important events that match their interests, academic needs, or social activities due to a lack of effective communication. | They rely on emails, social media, or word of mouth, which can be scattered, inconsistent, and easy to overlook. Information is often lost in inbox clutter or multiple platforms. | A centralized event hub that aggregates all campus events in one place, offering personalized recommendations and real-time notifications based on student interests, location, and academic schedule. |

| Users can't easily access campus history. | Searching printed materials or online articles. | An interactive map highlighting historical landmarks with engaging facts. |
| Students don't know about well-being spaces. | Using printed maps without specific well-being zones. | An interactive map showing libraries, green spaces, and rest areas with filters for preferences. |
| Difficulty finding essential facilities (restrooms, elevators, etc.). | Relying on word-of-mouth or incomplete directories. | A searchable map with geolocation and accessibility routes. |
| Confusion locating event venues on campus. | Using generic instructions from emails/social media. | Step-by-step navigation to event locations with access points and floor details. |
| Missing event schedule changes. | Emails or social media updates that students may miss. | Real-time notifications for schedule/location changes within the app. |
| Accessibility challenges for disabled students. | Asking for directions, often inaccurate or incomplete. | Optimized routes showing ramps, elevators, and avoiding stairs. |
| Overcrowding during peak hours. | Guessing the best routes or times. | Dynamic route suggestions based on real-time crowd data. |
| Visitors unfamiliar with campus struggle to navigate. | Printed maps or asking for directions. | A visitor-friendly mode highlighting key spots and guided tours. |
| Students unaware of campus services (bookstores, cafeterias). | Random exploration or word-of-mouth. | Highlight services on the map with reviews and current offers. |
| International students face language barriers. | Relying on limited English resources. | Multi-language support within the app for better accessibility. |

## Context Canvas  
![image](https://github.com/user-attachments/assets/8cee6383-7445-4670-ae69-b3cdca0dd069)


## Personas Development

## Prospective personas

### Person who wants to know about the campus events

![Personas Sprint1-Ana drawio](https://github.com/user-attachments/assets/b58dab5e-0a4d-4824-8755-0a901e202157)

### Person who wants to know about places on and off campus

![Personas Sprint1-Andrea drawio](https://github.com/user-attachments/assets/22550f05-2319-4b0d-8ddf-07db323336d8)

### Person who does not know the campus
  
![Persona drawio](https://github.com/user-attachments/assets/ebb70136-7642-4690-920b-613d2f9b2cf5)

## Analytics personas

![Persona (1)](https://github.com/user-attachments/assets/dc3ac208-05e0-47c7-a086-cf453af70606)

## Empathy Maps  

### Person having difficulty navigating the campus 
![Empathy map Template_1_page-0001](https://github.com/user-attachments/assets/a0d33fa4-8160-4533-960c-34d83fad7020)

### Person fascinated by the historical landmarks and unique curiosities of the campus.
![Empathy map Template_2_page-0001](https://github.com/user-attachments/assets/4816a24c-ded2-4dbd-a7c7-abb1bc7d46c6)

### Person enthusiastic about university events but not receiving all relevant notifications.
![Copy of Empathy map Template_2025-02-22_01-51-37_page-0001](https://github.com/user-attachments/assets/770b6b82-847c-4772-a5ef-f2a5e2d94409)

### Person with mobility challenges who relies on accessible routes and facilities to navigate the campus.
![Copy of Empathy map Template_2025-02-22_02-07-06_page-0001](https://github.com/user-attachments/assets/c71fa172-3f3e-4034-9a98-061660892911)


## Business Questions
### Type1 App's Telemetry:
* What is the failure rate of the navigation system across different device types and operating systems?
* What is the average recovery time when a navigation error occurs?

### Type2 Direct user experience improvement:
* What are the most consulted university events within the application?
* Which types of events (academic, cultural, sports, social) have the lowest attendance rates?
* Which campus locations are searched for most frequently in the navigation feature?
* Which navigation difficulties or problems with current features do users report most frequently?

### Type3 - Features analysis:
* Which campus zones exhibit the highest engagement with specific application features (e.g., navigation, event calendar), and how do usage patterns differ across these zones? 
* Which navigation feature (multi-floor guidance, guided tours, standard GPS routing) has the lowest usage rate, and what is its abandonment rate after activation?
* What percentage of users complete a full guided historical tour without exiting the app?
* Which specific sub-features within the navigation tool (e.g., reference point, step-by-step directions, real-time congestion alerts) are most frequently used during peak hours?

### Type4 - Benefits from data:
* Which university locations experience the highest user traffic based on app navigation data, and how can this data be monetized with campus businesses (cafeterias, bookstores, student services)?
* How does analysis of app usage during different times of day correlate with campus events and foot traffic, and what potential partnerships or marketing strategies can be developed based on these insights?

### Type5:
* How does the engagement rate of the event calendar feature compare across different student demographics? (Type 2 and Type 3)
* What is the retention rate of users who interact with the event calendar feature, and how does it vary by demographic factors? (Type 2 and Type 3)

## VD Map  
![Diagrama en blanco (2)](https://github.com/user-attachments/assets/b160f71e-5a34-487f-a624-8a06d8dcad6a)


## Functional Scenarios (FS)  

| Scenario                                             | User Story                                                                                                                                   | Persona & Context                                                                                                                                                                                                                                                                                  | System Reaction                                                                                                                                                                                                                                                                                   |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Student Navigates to a Building                      | As a new student, I want to get directions to my building so that I arrive on time.                                                       | **Juliana**, a new student at University, launches the app on her phone and looks for a route to the building                                                                                                                                                                      | The app calculates the optimal walking route and displays step-by-step directions                                                                                                        |
| Discover Historical Landmark Information             | I want to learn about the significance of campus landmarks so that I feel connected to the university's heritage.                             | **Juan**, a second-year student, is walking near a campus statue during his free period and decides to explore its background                                                                                                                                                              | The app shows the location on the map and displays detailed historical data and interesting facts about the landmark                                                                                                                        |
| View Upcoming Campus Events                          | As an active student, I want to view a list of upcoming events so that I can plan my campus activities.                                        | **Ana**, an engaged student, checks the "Events" section on the app                                                                                                                                                                                                      | The app presents a list of upcoming events with details such as event name, time, location, and a description                                                                                                           |
| Receive Event Notification                           | As a student, I want to receive notifications about campus events so that I don't miss out on opportunities.                              | **Ana** is on her way to class when she receives a push notification on her phone                                                                                                                                                                                                          | The app sends a push notification with event details and a button that directs her to the event’s detailed page                                                                                                                         |
| Save a Favorite Landmark                             | As a campus explorer, I want to save interesting landmarks so that I can revisit them later.                                                    | **Juan** spots a historic building he finds fascinating and taps the "Save" icon on its detail page                                                                                                                                                                        | The app adds the landmark to his favorites list, updating his user profile and making it easily accessible from the home screen for future reference                                                                                     |
| Reroute Due to Campus Construction                  | As a student, I want to receive an alternative route if my usual path is blocked by construction so that I can still reach my destination on time. | **Juliana** is following her usual route when she notices construction blocking her path to class                                                                                                                                                                                        | The app recalculates an alternative route, displays updated directions with highlighted detours                                                                                                                            |
| Explore Events by Type                               | As an active student, I want to filter and explore events by type (e.g., academic, social, recreational) so that I can find what fits my interests. | **Ana** wants to attend events related to her academic interests, so she opens the "Events" section and selects the filter for "Academic"                                                                                                                                           | The app applies the selected filter and updates the event listings, displaying only those relevant to the user's preferences                                                                                                            |
| Offline Map Access                                   | As a student in an area with poor connectivity, I want to access the map data so that I can still navigate and view landmark information offline. | **Juliana** finds herself in a part of campus with weak cellular reception but had previously cached the map data on her Android phone                                                                                                                                                              | The app loads the offline map along with pre-saved landmark details, ensuring she can navigate and access important details even without live data                                                                                                  |
| Show List of Historical Points of Interest           | As a student, I want to see a list of all the historical landmarks on campus, separate from the map, to easily explore specific locations. | **Juan** is interested in visiting historical landmarks across campus and opens the app to browse a list of points of interest.                                                                                                                                                                | The app displays a list of historical landmarks with descriptions, sorted by category (e.g., architectural style, historical period) for easy browsing.                                                                                                  |
| Searches for Historical Points by Theme      | As a student, I want to filter campus landmarks by historical period or architectural style so that I can focus on those relevant to my research. | **Juan** uses the app's search and filter function on his phone to narrow down landmarks by "Architectural Significance."                                                                                                                                           | The app applies the selected filters and updates the map view to display only the relevant landmarks.                                                                                                                                     |
| Save Routes Between Buildings                        | As a student, I want to save routes between different buildings so that I can quickly access them later.                                         | **Juliana** is walking from her dorm to a classroom and saves the route for easy access the next time she needs to travel the same path.                                                                                                                                         | The app saves the route and allows her to access it later through a "Saved Routes" section, displaying the path and providing quick navigation options.                                                                 |
| Set a Reminder for an Event                          | As a student, I want to receive a notification for a specific event on the day it takes place so that I can attend it.                           | **Ana** saves an event she's interested in and sets a reminder to receive a notification.                                                                                                                                                     | The app sends a reminder notification on the day of the event with event details and location.                                                                                           |


## Quality Scenarios QS

| **Scenario Name**                             | **Quality Attributes**                       | **App Status and Context**                                                                                                                                                   | **Changes in the Context**                                                                                                    | **System Reaction**                                                                                                                                                                             |
|-----------------------------------------------|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Low Memory Condition during Navigation        | Performance, Usability           | The app is running on a smartphone with limited available memory while a user is actively using the navigation feature to find a parking spot.                             | Background processes consume additional memory, pushing the device into a low-memory state.                                  | The app reduces resource consumption (e.g., lowering refresh rates), notifies the user to close unnecessary apps, and maintains core functions at a degraded level.                          |
| Low Battery Alert during Real-Time Updates      | Energy Efficiency, Performance, Usability    | The app is actively displaying real-time parking availability while the user’s phone battery is critically low.                                                              | The battery level falls below 10% during active use.                                                                         | The app switches to low-power mode by reducing update frequency and background tasks, and displays a notification with energy-saving tips.                                                      |
| Poor Network Connectivity                       | Resilience, Availability, Usability          | The user is on campus in an area with weak or intermittent internet connectivity while using real-time parking data.                                                          | Network signals become unstable due to moving between buildings.                                                           | The app caches the last known data, shows a visual indicator of connectivity issues, and automatically attempts reconnection at regular intervals.                                           |
| High Data Traffic Load                          | Scalability, Performance, Availability       | During peak hours, many users simultaneously access parking availability and reservation features.                                                                         | A surge in requests leads to increased server load and potential latency.                                                    | The backend scales dynamically using cloud services, and the app displays a loading indicator with an estimated delay message to manage user expectations.                                  |
| Extreme Ambient Light Conditions                | Usability, Accessibility, GUI Responsiveness   | The user is outdoors under bright sunlight, which can reduce screen readability.                                                                                             | High ambient light makes the default interface hard to read.                                                                 | The app automatically switches to a high-contrast or dark mode optimized for bright conditions, ensuring text and graphics remain legible.                                                     |
| Rapid Movement and GPS Drift                    | Performance, Accuracy, Usability               | A user is driving or biking while using the app to locate an available parking spot.                                                                                        | Rapid movement causes fluctuations and inaccuracies in GPS data.                                                             | The app applies smoothing algorithms to stabilize location readings and warns the user when GPS signal quality is compromised.                                                                   |
| Server Downtime During Peak Hours               | Availability, Resilience, Scalability          | The app is in use during a high-demand period when an unexpected server outage occurs.                                                                                      | The central server becomes unreachable.                                                                                      | The app switches to offline mode using cached data, displays an informative outage message, and periodically attempts reconnection while logging the incident for backend review.              |
| Security Breach Attempt                         | Security, Availability                         | The app processes sensitive user data such as payment details for parking reservations during normal operation.                                                             | Suspicious activities such as multiple failed login attempts are detected.                                                   | Enhanced security protocols are triggered, requiring additional authentication, alerting the user of potential risks, and logging the event for further security analysis.                   |
| Language Switch        | Internationalization, Usability                | An international student, whose native language is not Spanish, accesses the app and opts for an English interface.                                                            | The user switches the app’s language setting mid-session.                                                                    | The app seamlessly updates all content to English, ensuring consistent terminology and layout without interrupting the user experience.                                                        |
| Switch Between Features           | Usability, GUI Responsiveness, Performance       | A user quickly toggles between the navigation and reservation features while deciding on a parking spot.                                                                     | Rapid switching results in multiple overlapping data requests.                                                              | The app maintains a fluid UI, quickly loads feature data, and prioritizes background tasks to ensure seamless transitions without noticeable lag.                                            |
| App Usage in Offline Mode                       | Availability, Resilience                       | A user is en route to the parking lot when network connectivity is suddenly lost.                                                                                           | The mobile device loses internet access due to environmental factors.                                                        | The app transitions to an offline mode that provides cached data and basic navigation instructions while continuously attempting to reconnect in the background.                              |
| Handling High Volume of Notifications           | Usability, Scalability            | During a high-traffic period, the app sends multiple push notifications about parking spot availability and event reminders.                                                  | The user becomes overwhelmed by an excessive number of notifications.                                                      | The system aggregates non-critical notifications, prioritizes urgent alerts, and allows users to customize notification settings to reduce distraction while ensuring important updates are received. |

