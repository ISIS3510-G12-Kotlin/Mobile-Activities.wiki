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

### 1. Session Token Persistence

- **Component**: `SessionManager.kt`
- We persist the authentication token and user info using `SharedPreferences`.
- **Benefit**: If the app restarts without connectivity, the user session is still restored locally.

```kotlin
sessionManager.getToken()
sessionManager.getUserId()
```

---

### 2. Retrofit Resilience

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

### 3. Event Caching with Room (Planned)

- **Component**: Planned `EventDao` + Room database
- **Planned enhancement**: Cache events locally after first fetch.
- If user loses internet, the app will still show a usable event list.
- **Benefit**: Seamless experience during network transitions or when opening the app offline.

---

### 4. UI Feedback for Connectivity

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

# Item 3 ( Business Questions BQ)

# Ethics Component
[Ethics Component](https://youtu.be/Ldk1ABCKS6c)