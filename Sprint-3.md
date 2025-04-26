# Item 2 (solutions with eventual connectivity strategies)

## Eventual Connectivity Design

In Sprint 3, we designed mechanisms to handle eventual connectivity scenarios, ensuring that the user experience remains fluid even when network conditions are unreliable or temporarily unavailable. Below, we describe our strategy and rationale for managing offline-first or poor-connectivity use cases in the ExplorAndes app.

---

## Scope of Connectivity Scenarios

We identified and addressed the following **eventual connectivity** scenarios in our app:

| Scenario | Description | Impact |
|----------|-------------|--------|
| 1. App starts with no internet | The app is launched in a disconnected environment | Affects login, data fetching |
| 2. User logs in, loses connection | The user signs in successfully, but the network drops later | Affects dynamic data like events |
| 3. User opens Events section without connectivity | User tries to view events while offline | Affects user experience & UI feedback |
| 4. Flaky or slow network | Partial timeouts or delayed server responses | Affects API calls and loading indicators |

---

## Design Decisions

### a. Session Token Persistence

- **Component**: `SessionManager.kt`
- We persist the authentication token and user info using `SharedPreferences`.
- **Benefit**: If the app restarts without connectivity, the user session is still restored locally.

```kotlin
sessionManager.getToken()
sessionManager.getUserId()
```

---

### b. Retrofit Resilience

- **Component**: `ApiClient.kt`
- We configure `OkHttpClient` with `retryOnConnectionFailure(true)` and appropriate timeouts:

```kotlin
OkHttpClient.Builder()
    .retryOnConnectionFailure(true)
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .build()
```

- **Benefit**: Helps gracefully retry requests when the network drops briefly.

---

### c. Event Caching with Room (Planned)

- **Component**: Planned `EventDao` + Room database
- **Planned enhancement**: Cache events locally after first fetch.
- If user loses internet, the app will still show a usable event list.
- **Benefit**: Seamless experience during network transitions or when opening the app offline.

---

### d. UI Feedback for Connectivity

- **Component**: Will use `ConnectivityManager` + UI logic
- **Behavior**:
  - Show `Toast` if login or event fetch fails
  - Disable/gray-out buttons while offline
  - Show cached data if possible

---

## App Behavior Summary

| Scenario | App Behavior |
|----------|--------------|
| App opens without internet | If user is logged in → goes to `HomeActivity`; else, stays in login and shows error on attempt |
| User logs in then loses internet | Already-fetched data (like username) stays visible; new fetches fail with message |
| User opens Events with no internet | Currently: error shown. Future: display last cached events |
| Flaky network during login or register | Shows loading state and handles timeouts gracefully; fails with informative error |

---

## Future Enhancements

| Feature | Description |
|--------|-------------|
| Room-based caching | To store events and places for offline access |
| Local queueing | Queue user actions (e.g., marking favorites) and sync later |
| Sync manager | Background sync when internet resumes (WorkManager) |

---

## Why This Approach?

- **User-centric**: avoids dead screens or crashes due to network failure.
- **Progressive**: allows for graceful degradation based on connectivity state.
- **Maintainable**: isolates networking, session and persistence layers cleanly.
- **Expandable**: easily integrates Room, WorkManager, and LiveData for full offline support.

---

## Conclusion

We designed the ExplorAndes app to handle real-world connectivity limitations through local session persistence, resilient networking, and plans for caching and sync. This ensures the app remains usable, informative and consistent even when connectivity is lost, providing a solid offline-aware foundation.

# Item 3 (Business Questions BQ)
## Type 1 – App’s Telemetry
- **What is the failure rate of the navigation system across different device types and operating systems?**

  **Rationale:**  
  Measuring failure rate by device type and OS highlights platform-specific stability issues. This enables the development team to prioritize bug fixes for the most problematic combinations, improving overall reliability. It also informs QA testing strategies (e.g., adding more test coverage on high-failure configurations) and supports product decisions such as dropping support for outdated OS versions with disproportionately high error rates.

- **What is the average recovery time when a navigation error occurs?**

  **Rationale:**  
  Tracking how long it takes for the app to recover from a navigation error (for example by rerouting or restarting the feature) provides a direct measure of user impact. Faster recovery times correlate with smoother experiences and lower abandonment. By benchmarking recovery across versions, teams can assess whether recent code changes improve resilience, and set performance SLAs to maintain a responsive user journey.

## Type 2 – Direct user experience improvement
- **Which navigation difficulties or problems with current features do users report most frequently?**

  **Rationale:**  
  Analyzing user-reported issues (through in-app feedback, support tickets, or crash logs) uncovers the most common pain points in the navigation experience. This qualitative data complements telemetry metrics by revealing usability gaps—such as confusing UI flows, map rendering glitches, or inaccurate floor transitions—that raw failure rates won’t show. Prioritizing fixes based on frequency of user reports maximizes impact on user satisfaction and retention.

# Item 9 (Functionalities & Design details List)
## a. All Features List
- **Interactive Campus Map:** The ExplorAndes app provides an interactive map that helps users navigate the Universidad de los Andes campus. 
- **Client Authentication:** A secure authentication system is implemented using JWT tokens, ensuring safe access to the application. 
- **Automatic Screen Brightness Adjustment:** The application adapts the screen brightness based on the ambient light detected by the device’s 

## b. BQs Sprint 3
- What is the failure rate of the navigation system across different device types and operating systems?
- What is the average recovery time when a navigation error occurs?
- Which navigation difficulties or problems with current features do users report most frequently?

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