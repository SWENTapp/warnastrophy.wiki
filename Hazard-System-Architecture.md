This page describes the complete architecture of Warnastrophy's hazard management system, including periodic fetching from the GDACS API, position tracking, and detection of dangerous areas.

## Overview

The Hazards system consists of several layers that work together:
- **Data fetching**: Periodic retrieval from the GDACS API
- **Position tracking**: Monitoring of user movements
- **Geofencing**: Detection of entry into dangerous areas
- **Alerting**: Notifying the user in case of danger

## Global architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   StateManagerService                       │
│  ┌────────────────────────────────────────────────┐         │
│  │    activeHazardFlow: StateFlow<Hazard?>        │         │
│  │    (Current user alert)                        │         │
│  └────────────────────────────────────────────────┘         │
└──────────────┬──────────────────────┬───────────────────────┘
               │                      │
               ▼                      ▼
    ┌──────────────────┐   ┌──────────────────────┐
    │ HazardsService   │   │ HazardCheckerService │
    │  (Fetching)      │   │   (Geofencing)       │
    └─────────┬────────┘   └──────────┬───────────┘
              │                       │
              ▼                       ▼
    ┌──────────────────┐   ┌──────────────────────┐
    │ HazardsRepository│   │    JTS Library       │
    │   (API Calls)    │   │  (Point-in-Polygon)  │
    └─────────┬────────┘   └──────────────────────┘
              │
              ▼
    ┌──────────────────┐
    │   GDACS API      │
    │  (GeoJSON data)  │
    └──────────────────┘
```

## Hazard data model

```kotlin
data class Hazard(
    val id: Int? = null,                    // Unique ID of the event
    val type: String? = null,               // Type: “EQ,” “DR,” “TC,” etc.
    val description: String? = null,        // Narrative description
    val country: String? = null,            // Affected country
    val date: String? = null,               // Date of event
    val bbox: List<Double>? = null,         // [minLon, minLat, maxLon, maxLat]
    val severity: Double? = null,           // Magnitude/intensity
    val severityUnit: String? = null,       // Unit (e.g., “M” for Magnitude)
    val severityText: String? = null,       // Descriptive text
    val articleUrl: String? = null,         // Article URL
    val alertLevel: Double? = null,         // Priority score
    val centroid: Geometry? = null,         // Center point (JTS)
    val affectedZone: Geometry? = null      // Affected zone (JTS Polygon/MultiPolygon)
)
```

**JTS Geometry** : 
- `centroid` : Point representing the hazard center
- `affectedZone` : `Polygon` or `MultiPolygon` representing the dangerous zone

## 1. `HazardsServcice` - Periodic fetching

### Responsabilities

- Periodically fetches hazards from the GDACS API
- Calculates the geographical area to monitor around the user
- Parses GeoJSON data into Hazard objects
- Gradually completes the detailed data
- Exposes the status via `StateFlow<FetcherState>`

### Service state

```kotlin
data class FetcherState(
    val hazards: List<Hazard> = emptyList(),
    val isLoading: Boolean = false
)
```

### Fetching cycle

```
Init
  │
  ▼
┌───────────────────────────────────────┐
│  While service is active:             │
│                                       │
│  1. Get current GPS position          │
│  2. Calculate polygon around user     │
│  3. Fetch partial hazards             │
│  4. Update state with partial data    │
│  5. Complete each hazard sequentially │
│  6. Update state incrementally        │
│  7. Wait for fetch delay              │
│  8. Loop back to step 1               │
└───────────────────────────────────────┘
```

### Cycle implementation

```kotlin
init {
    serviceScope.launch {
        while (isActive) {
            // 1. Current position
            val currPosition = Location(
                latitude = gpsService.positionState.value.position.latitude,
                longitude = gpsService.positionState.value.position.longitude
            )
            
            // 2. Compute polygon (20km x 20 km rectangle)
            val polygon = Location.getPolygon(
                currPosition,
                AppConfig.rectangleHazardZone.first,  // 20000.0 m
                AppConfig.rectangleHazardZone.second  // 20000.0 m
            )
            
            // 3. WKT Convert to WKT format
            val wktPolygon = Location.locationsToWktPolygon(polygon)
            
            try {
                val lastFetch = TimeSource.Monotonic.markNow()
                
                // 4. Partial fetching (fast)
                _fetcherState.value = _fetcherState.value.copy(
                    hazards = fetchHazardsForLocation(wktPolygon),
                    isLoading = false
                )
                
                // 5. Sequentially complete (slow)
                val currentHazards = _fetcherState.value.hazards.toMutableList()
                currentHazards.forEachIndexed { index, hazard ->
                    val completed = repository.completeParsingOf(hazard)
                    if (completed != null) {
                        currentHazards[index] = completed
                        _fetcherState.value = _fetcherState.value.copy(
                            hazards = currentHazards.toList()
                        )
                    }
                }
                
                errorHandler.clearErrorFromScreen(
                    ErrorType.HAZARD_FETCHING_ERROR,
                    Screen.Map
                )
                
                // 6. Wait until next fetch
                delay(AppConfig.gdacsFetchDelay - lastFetch.elapsedNow())
                
            } catch (e: Exception) {
                Log.e("HazardsService", "Error fetching hazards", e)
                errorHandler.addErrorToScreen(
                    ErrorType.HAZARD_FETCHING_ERROR,
                    Screen.Map
                )
                _fetcherState.value = _fetcherState.value.copy(isLoading = false)
            }
        }
    }
}
```

**Progressive update strategy:**
1. Immediate partial fetch → Responsive UI
2. Incremental completion → UI gradually refines itself

### Configuration

```kotlin
object AppConfig {
    val gdacsFetchDelay = 10.minutes        // Delay between fetches
    val gdacsThrottleDelay = 1.seconds      // Throttle between requests
    val rectangleHazardZone = Pair(20000.0, 20000.0)  // 20km x 20km
    val priorDaysFetch = "4"                // 4 days of history
    const val HTTP_TIMEOUT = 15000          // 15s timeout
}
```

## 2. `HazardsRepository` - API access

### GDACS endpoints

```kotlin
object Endpoints {
    // List of events in a geographic area
    const val EVENTS_BY_AREA = 
        “https://www.gdacs.org/gdacsapi/api/Events/geteventlist/eventsbyarea”
    
    // Detailed geometry of an event
    const val GET_GEOMETRY = 
        “https://www.gdacs.org/gdacsapi/api/polygons/getgeometry”
    
    // Related news articles
    const val EMM_NEWS_BY_KEY = 
        “https://www.gdacs.org/gdacsapi/api/Emm/getemmnewsbykey”
}
```

### Two-phase fetching

#### Phase 1 : Partial fetch (fast)

```kotlin
override suspend fun getPartialAreaHazards(
    geometry: String,
    days: String
): List<Hazard> {
    val url = buildUrlAreaHazards(geometry, days)
    val response = httpGet(url)
    
    if (response == null || response.isBlank()) {
        return emptyList()
    }
    
    val jsonObject = JSONObject(response)
    val jsonHazards = jsonObject.getJSONArray("features")
    
    return (0 until jsonHazards.length()).mapNotNull { i ->
        val hazardJson = jsonHazards.getJSONObject(i)
        parsePartialHazard(hazardJson)
    }
}
```

**Retrieved data** : 
- ID, type, description
- Country, date
- Centroid (central point)
- Severity, alertLevel
- ❌ **NO** : affectedZone, bbox, articleUrl

#### Phase 2 : Completion (slow)

```kotlin
override suspend fun completeParsingOf(hazard: Hazard): Hazard? {
    return try {
        // 1. Fetch detailed geometry
        val geometryUrl = 
            "${Endpoints.GET_GEOMETRY}?eventtype=${hazard.type}&eventid=${hazard.id}"
        val geometryRes = httpGet(geometryUrl)
        
        // 2. Fetch article URL
        val articleUrl = getHazardArticleUrl(hazard)
        
        // 3. Parse bbox and affectedZone
        val bbox = geometryRes?.let { getBbox(it) }
        val affectedZone = geometryRes?.let { getAffectedZone(it) }
        
        // 4. Return complete hazard
        hazard.copy(
            articleUrl = articleUrl,
            affectedZone = affectedZone,
            bbox = bbox
        )
    } catch (e: Exception) {
        Log.e("HazardsRepository", "Error completing hazard parsing", e)
        null
    }
}
```