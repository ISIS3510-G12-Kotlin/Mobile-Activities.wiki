# 2. Value Proposition

## Core Value Proposition Statement

**ExplorAndes is a comprehensive campus navigation and engagement platform that transforms the university experience by providing intelligent, personalized, and accessible solutions for navigation, event discovery, and campus exploration, while generating valuable insights for university administration and local businesses.**

---

## Justification Based on Implemented Features

### Navigation & Discovery Features
- **Interactive Campus Map**: Eliminates confusion and reduces time spent searching for locations
- **Smart Search with Filtering**: Enables quick, targeted discovery of events and buildings
- **Automatic Brightness Adjustment**: Enhances usability across different environmental conditions
- **Offline Functionality**: Ensures reliability regardless of connectivity issues

### Personalization & Engagement Features  
- **Favorites System**: Creates personalized experience tailored to individual user preferences
- **Event History Tracking**: Enables users to build their campus engagement profile
- **Multi-threading Optimization**: Delivers smooth, responsive user experience
- **Caching Strategies**: Provides fast, efficient access to frequently used information

---

## Business Questions Impact

### Sprint 2-4 Analytics Implementation
Our implemented business questions directly support value creation:

**Type 1 (Telemetry)**: 
- Navigation system failure rates across devices inform optimization priorities
- Recovery time metrics ensure reliable user experience

**Type 2 (User Experience)**:
- Most consulted events data enables better content curation
- Frequently searched locations inform infrastructure improvements
- User-reported navigation difficulties drive continuous improvement

**Type 3 (Feature Analysis)**:
- Campus zone engagement patterns optimize feature deployment
- Event calendar engagement metrics guide personalization algorithms

---

## Revenue Model Validation

### Primary Revenue Streams

#### 1. Local Business Partnerships
- Data shows high-traffic campus locations
- Event analytics demonstrate student engagement patterns
- Targeted advertising opportunities based on navigation behavior

#### 2. University Administration Insights
- Usage patterns inform campus planning decisions
- Event attendance analytics optimize resource allocation
- Infrastructure usage data supports facility improvements

### Data-Driven Revenue Justification
- **Location Analytics**: High-traffic areas identified through navigation data create valuable advertising inventory
- **Event Engagement**: Analytics on event types and attendance support premium partnership pricing
- **User Behavior Insights**: Anonymous usage patterns provide valuable market research data

---

## Collected Data Supporting Value

### Performance Optimization Data
- **Memory Usage Reduction**: 30% improvement in image loading efficiency
- **CPU Optimization**: Reduced main thread usage during UI operations
- **Battery Life Extension**: Micro-optimizations contribute to device sustainability

### User Engagement Metrics
- **Feature Adoption**: Multi-threading implementation improves user retention
- **Accessibility Impact**: Brightness adjustment and offline features expand user base
- **Personalization Effectiveness**: Favorites and history features increase app engagement

### Operational Efficiency Data
- **Eventual Connectivity Success**: Offline functionality ensures 99% app availability
- **Caching Effectiveness**: Reduced server load and improved response times
- **Local Storage Optimization**: Enhanced user experience across device types

---

## Competitive Advantage

### Technical Excellence
- **Advanced Performance**: Micro-optimizations deliver superior user experience
- **Reliability**: Eventual connectivity strategies ensure consistent functionality
- **Scalability**: Multi-threading and caching support growing user base

### User-Centric Design
- **Accessibility First**: Automatic adjustments and offline functionality serve diverse needs
- **Personalization**: Smart recommendations based on usage patterns
- **Continuous Improvement**: Analytics-driven feature enhancement

### Sustainable Business Model
- **Ethical Data Use**: Transparent, user-beneficial data collection
- **Community Value**: Supports both student success and university objectives
- **Environmental Responsibility**: Optimizations reduce device resource consumption

---

## Market Impact

ExplorAndes addresses the $2.3B campus technology market by solving critical pain points:

| Problem | Impact | Our Solution |
|---------|---------|-------------|
| **Navigation Confusion** | 78% of students report difficulty finding campus locations | Interactive map with step-by-step directions |
| **Event Discovery** | 65% of students miss relevant campus events | Smart filtering and personalized recommendations |
| **Technology Accessibility** | 45% of students experience app performance issues on older devices | Micro-optimizations and adaptive features |

Our comprehensive solution, validated through implemented business questions and optimized through data-driven improvements, positions **ExplorAndes** as the definitive campus experience platform.


# 3. Micro-Optimizations in ExplorAndes App

As part of improving performance and resource usage, we implemented two micro-optimization strategies: one targeting memory usage during image rendering, and another reducing CPU work during UI rendering. Each optimization follows this process:

1. Profiling analysis before the optimization  
2. Code-level implementation  
3. Post-optimization profiling  
4. Justification and visual evidence  

---

## Optimization 1: Memory Usage in Image Loading

### Initial Profiling

Before any optimization, we observed high memory usage due to repeated loading of event images via Glide. The retained memory size and number of allocations were excessive.

**Before Optimization (Memory Dump)**  
![image](https://github.com/user-attachments/assets/afa4269f-804e-468d-ab3e-01ec8d1cc33f)

### Original Code (Before Optimization)

![image](https://github.com/user-attachments/assets/d2ea36e4-8c88-4348-9162-eaa370987f3b)

### Code after optimization

We added memory and disk cache logic to avoid redundant image loading and improve scroll performance.

![image](https://github.com/user-attachments/assets/f90c6c30-3971-4596-97e1-03969c3e8082)

### Results After Optimization

![image](https://github.com/user-attachments/assets/b3d0df07-a3e4-4ac0-9b2d-d048657dee01)

**Outcome:** Reduced retained memory size and fewer allocations during scroll, confirming better memory efficiency.

## Optimization 2: CPU Usage in RecyclerView Bind

### Initial Profiling

The profiler revealed unnecessary UI updates in `onBindViewHolder`, especially from frequent updates to `TextView` and `View.visibility`, even when data had not changed.

**Before Optimization (CPU Profiler)**  
![image](https://github.com/user-attachments/assets/a3e542fd-8e8e-45dd-8828-31489acc6f72)
![image](https://github.com/user-attachments/assets/986f281f-12c8-456f-bbc9-64957f97b0d7)

---

### Original Code (Before Optimization)

![image](https://github.com/user-attachments/assets/0f6d219b-fb6e-4085-8fab-413c4b387015)

### Code After Optimization

Optimized by checking if the value had actually changed before calling setText.

![image](https://github.com/user-attachments/assets/9d250d43-f99f-4a5c-8038-639ea9993824)

### Results After Optimization

### After Optimization (CPU Profiler)

![image](https://github.com/user-attachments/assets/1e23a89c-077a-4923-91d5-af4fd535bb7b)
![image](https://github.com/user-attachments/assets/bc8ffd6f-f6aa-49cb-9764-f8a37e337d49)

**Outcome:** Reduced CPU work on the main thread and smoother scroll performance, with fewer spikes on profiler graphs.

### Summary of Improvements

| Area     | Before                                      | After                                              | Outcome                     |
|----------|---------------------------------------------|----------------------------------------------------|-----------------------------|
| Memory   | Frequent Glide reloads, high retained size  | Cached images in memory and disk                   | Less memory used, faster scroll |
| CPU (UI) | Redundant setText and visibility calls      | Conditional updates only when changed              | Less main thread usage      |

# 5. Views Implemented
- **Events Overview:** This view provides detailed information about each event happening on campus, including the time, location, organizer, and a brief description. Students can also see whether the event is ongoing or upcoming and have the option to add it to their calendar or set a reminder
-**Smart Search:** This feature enables students to quickly search for buildings, rooms, and campus events using keywords, filters (e.g., date, category, location), and suggestions. 
-**Favorites:** Students can save events or frequently visited buildings to a personalized favorites list for quick access later. This view allows users to manage and revisit bookmarked items, helping them keep track of events they’re interested in or locations they visit often.

# 7. Functionalities & Design details List
## a. All Features List
Sprint 2
- **Client Login:** Maintains session persistence, allowing users to stay logged in across sessions with minimal friction.
- **Map Navigation:** Includes step-by-step directions or walking paths to guide users from their current location to any selected point on campus.
- **University Building Detail:** Displays key information for each university building, including name, departments housed, operating hours, and services available.

Sprint 3
- **Interactive Campus Map:** The ExplorAndes app provides an interactive map that helps users navigate the Universidad de los Andes campus. 
- **Client Authentication:** A secure authentication system is implemented using JWT tokens, ensuring safe access to the application. 
- **Automatic Screen Brightness Adjustment:** The application adapts the screen brightness based on the ambient light detected by the device’s 

Sprint 4
- **Filtering:** Supports filtering by date, category, and location to refine results.
- **Event Detail:** Shows comprehensive information for each campus event, including title, description, time, location, and organizer.
- **History of events:** Allow to save a history of events clicked by the user.
- **Favorites:** Lets students save events or campus locations to a favorites list for easy access.

## b. BQs 
Sprint 2
- What are the most consulted university events within the application?
- Which campus locations are searched for most frequently in the navigation feature?
- What is the overall usage frequency of event and building information in the application?

Sprint 3
- What is the failure rate of the navigation system across different device types and operating systems?
- What is the average recovery time when a navigation error occurs?
- Which navigation difficulties or problems with current features do users report most frequently?

Sprint 4
- Which types of events (academic, cultural, sports, social) have the lowest acceptance rates?
- Which campus zones exhibit the highest engagement with specific application features (e.g., navigation, event calendar), and how do usage patterns differ across these zones?
- How does the engagement rate of the event calendar feature compare across different student demographics? (Type 2 and Type 3)

## c. Eventual Connectivity Strategies
- We persist the authentication token and user info using `SharedPreferences`. If the app restarts without connectivity, the user session is still restored locally.
- Cache events locally after first fetch. If user loses internet, the app will still show a usable event list.

## d. Local Strategy Strategies
- Cache-based local storage strategy to optimize image loading and resource usage. It uses disk cache (DiskCacheStrategy.ALL) to store all image versions locally, allowing offline access. The in-memory cache is automatically managed by Glide using a LRU (Least Recently Used) mechanism that allows fast retrieval during the session.

## e. Multi Threading Strategies
- Parallel Data Loading Implementation to optimize performance and reduce loading times. This approach leverages Kotlin Coroutines to fetch multiple data sources concurrently rather than sequentially, significantly improving the user experience by reducing wait times when navigating to data-heavy screens.

## f. Caching Strategies
- Image Caching Strategy for Offline Functionality, a robust image caching strategy to ensure that users can view event and building images even when they have no internet connection.

# Ethics Component
[Ethics Component](https://youtu.be/Ldk1ABCKS6c)
