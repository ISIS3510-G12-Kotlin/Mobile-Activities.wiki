# Business Questions Implemented

## Type 2 – Direct User Experience Improvement
- What are the most consulted university events within the application? 

Rationale:
By tracking which events are most frequently viewed, we can improve content personalization and recommendations. This data can help university departments optimize event promotion and scheduling, ensuring higher attendance and relevance. It also supports better user engagement by surfacing trending or popular activities directly on the app's home screen.

- Which campus locations are searched for most frequently in the navigation feature?

Rationale:
Identifying the most searched locations enables the app to offer faster shortcuts or suggest those destinations upfront. It also helps inform the university of which buildings may require better signage or support services. Moreover, heatmaps of popular locations can help improve campus planning and accessibility.

- What is the overall usage frequency of event and building information in the application?

Rationale:
Understanding how often users interact with events and building information allows us to prioritize the content and features that are most valuable to them.
This insight helps improve the app’s user experience by optimizing layouts, highlighting popular sections, and ensuring that key university services and activities are more visible and accessible.
Additionally, it supports future enhancements such as smarter search suggestions, customized home screens, and more intuitive navigation flows.

## Type 3 – Features Analysis
- Which campus zones exhibit the highest engagement with specific application features (e.g., navigation, event calendar), and how do usage patterns differ across these zones?

Rationale:
Understanding where students use certain features most helps tailor the app experience based on location (e.g., show event notifications near auditoriums or offer real-time directions around the parking lot). It also supports infrastructure decisions, such as where to place information screens, QR codes, or app usage prompts. Furthermore, recognizing differences in usage across zones can inform feature updates or enhancements aligned with real-life behavior patterns.

# **Analytics Pipeline (AP)**  

This pipeline extracts, processes, and analyzes user location data recorded by the application's GPS. The data is transformed for analysis and subsequent visualization in a dashboard.  

## **1. Data Extraction (`LocationDataCollector.kt`)**  
The application collects user location data throughout the day using GPS sensors. This information includes:  

- Latitude and longitude.  
- Timestamp.  
- User identifier.  

The data is temporarily stored in the device's memory before being processed.  

## **2. Data Transformation (`DataProcessor.kt`)**  
Once extracted, the data undergoes a transformation process:  

- Erroneous or incomplete location data is removed.  
- Trajectories and distances traveled are calculated.  
- Data is grouped by user and time periods.  

This process structures the data for analysis.  

## **3. Data Loading (`DataExporter.kt`)**  
After processing, the data is stored in CSV files or sent to a centralized database. This step ensures that the data can be used for reports or visualizations.  

## **4. Data Visualization (`AnalyticsDashboard.kt`)**  
Finally, the transformed data is presented in a visual dashboard with metrics such as:  

- Movement heat maps.  
- Most frequently traveled routes.  
- Average time spent in specific locations.  

This provides an interactive interface for location data analysis.  

## Diagram of the Pipeline

![image](https://github.com/user-attachments/assets/36a4ee3c-56b6-4ba2-8489-75409533e5b9)

# Architectural Design - ExplorAndes (Frontend)

## 1. Overview
The **ExplorAndes** application follows the **MVVM (Model-View-ViewModel) architecture**, ensuring a clear separation of concerns, modularity, and testability. The frontend is developed using **Jetpack Compose**, integrating **sensor-based context awareness, authentication, external services, and navigation features**.

---

## 2. Architectural Components

### 2.1. Model (Data Layer)
- Represents the **data and business logic** of the application.
- Includes repositories that interact with **APIs, databases, and local storage**.
- Manages **state persistence and caching**.

### 2.2. ViewModel (Logic Layer)
- Acts as a **bridge between the View and Model**.
- Exposes data to UI components through **StateFlow / LiveData**.
- Handles **user interactions, data transformations, and business rules**.

### 2.3. View (UI Layer)
- Composed of **Jetpack Compose UI elements**.
- Observes **ViewModel’s state** and updates dynamically.
- Implements **navigation and user interaction handling**.

---

## 3. Functional Requirements

### 3.1. Context Awareness
- Uses **light sensors** to adjust screen brightness.
- Can integrate **location-based services** for navigation enhancements.

### 3.2. Authentication
- Supports **user login** with credential validation.
- Manages **session persistence** for seamless access.

### 3.3. External Services Integration
- Connects to **backend APIs** for data synchronization.
- Retrieves **telemetry and analytics data** for user insights.

### 3.4. Navigation & UI Flow
- Implements a **splash screen** with a timed transition.
- Supports **navigation between login and main app screens**.
- Provides **an interactive campus map** for guidance.

---

## 4. Architectural Diagram

![image](https://github.com/user-attachments/assets/7986fa21-1365-4749-8a80-c1f7ae01018d)

---

# Architectural Design - ExplorAndes (Backend)

## 1. Overview  
The **ExplorAndes** backend follows an **MVC (Model-View-Controller)** architecture using **Spring Boot in Kotlin**. It handles authentication, user management, navigation, and data analytics, providing **REST endpoints** for frontend interaction.

## 2. Architectural Components  

### 2.1. Controllers (Presentation Layer)  
- Defines the **endpoints** exposed to the frontend.  
- Handles authentication (`AuthController`) and user management (`UserController`).  
- Processes requests and responses in **JSON**.  

### 2.2. Services (Business Logic Layer)  
- Implements business logic and validation.  
- Manages authentication (`AuthService`), token generation (`JwtUtil`), and CRUD operations for users (`UserService`).  
- Interacts with the persistence layer.  

### 2.3. Models (Data Layer)  
- Defines data entities such as `User` and `AuthRequest`.  
- Represents the database structure.  
- Uses **Spring Data JPA** for persistence in **Cloud SQL (PostgreSQL)**.  

### 2.4. Security Layer  
- Manages authentication with **JWT** (`JwtUtil`).  
- Protects endpoints by validating tokens.  

### 2.5. Database & Persistence  
- Stores data in **Cloud SQL (PostgreSQL)**.  
- Uses **Spring Data JPA** for query management.  
- Implements caching with **Redis** for optimization.  

## 3. Functional Requirements  

### 3.1. Authentication  
- Validates credentials with `AuthService`.  
- Generates and validates **JWT** for secure sessions.  

### 3.2. User Management  
- Supports user creation, updates, and deletion (`UserService`).  
- Manages roles and permissions.  

### 3.3. External Services Integration  
- Interacts with the frontend via **REST APIs**.  
- Connects to external systems for analytics and telemetry.  

### 3.4. Navigation & Data Analytics  
- Stores user events and search queries for analysis.  
- Enables the generation of usage reports. 

## Architectural Diagram

![image](https://github.com/user-attachments/assets/c844ed31-3053-4d74-8047-abdaa68d61ed) 

---

# List of Implemented Features

## 1. Interactive Campus Map
The **ExplorAndes** app provides an **interactive map** that helps users navigate the **Universidad de los Andes** campus. This feature includes:
- **Dynamic Navigation**: added map feature to locate places.

---

## 2. Client Authentication
A **secure authentication system** is implemented using **JWT tokens**, ensuring safe access to the application. The authentication process includes:
- **User Login & Session Management**: Users authenticate with their credentials, and a session token is issued.

---

## 3. Automatic Screen Brightness Adjustment
The application adapts the **screen brightness** based on the **ambient light** detected by the device’s **light sensor**, improving user experience in different lighting conditions:
- **Low Light → Increased Brightness**: Enhances visibility in dark environments.
- **Bright Light → Reduced Brightness**: Saves battery by reducing screen brightness in well-lit areas.

This feature ensures **better usability** and **power efficiency** while using the app in different environments.


# Ethics Component
[Ethics Component](https://www.youtube.com/watch?v=ROkTIAbSdOM)
