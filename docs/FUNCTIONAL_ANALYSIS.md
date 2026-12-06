# MosquitoRisk 2.0 — Functional Analysis

**Scope:** Audited 2.0 project implementation. This is a **retrospective functional model**, not a contemporaneous signed-off specification.  
[Case study](../CASE_STUDY.md) · [Requirements](REQUIREMENTS_2_0.md) · [QA traceability](QA_TRACEABILITY.md)

## 1. Actors and functional modules

| Actor / system | Goal or responsibility | Module |
| --- | --- | --- |
| Local reader | See conditions near the device | Home, location permissions, weather state, scoring |
| Map explorer | Check another city or map point | Map selection, city search, reverse geocoding |
| Prevention reader | Read practical guidance | Prevention guide and external sources |
| Alert recipient | Control high-condition alerts | App preference, iOS permission, local notification policy |
| Weather provider | Supply current weather observations | Server-side Vercel proxy and OpenWeather |
| Apple location/place services | Provide coordinates and place classification | Core Location, MapKit and geocoding |
| Bundled species catalog | Provide geographically scoped historical/contextual records | Local catalog and species sheet |

## 2. Workflow A — Local conditions and recovery

```mermaid
flowchart TD
    Open[Open Home] --> Access{Location permission?}
    Access -->|Denied / restricted| Settings[Explain and offer iOS Settings]
    Access -->|Pending| Wait[Wait for authorization / coordinate]
    Access -->|Granted + coordinate| Fetch[Request weather]
    Wait --> Access
    Settings --> Access
    Fetch -->|Usable response| Result[Show estimate and four weather inputs]
    Fetch -->|Failure / offline| Retry[Show fallback and retry]
    Retry -->|Saved coordinate| Fetch
    Result -->|Pull to refresh| Fetch
```

**Primary behavior**

1. The introduction is recorded locally when dismissed.
2. Home requests when-in-use location access and awaits a usable coordinate.
3. Weather is requested through the app's weather service and server-side proxy.
4. A successful response drives the Low/Medium/High estimate, input cards and navigation to map and prevention.
5. Manual refresh and automatic updates use the same weather service.

**Recovery and edge cases**

- Denied or restricted location leads to a dedicated Settings path.
- Offline and weather-service failures lead to fallback/retry behavior.
- Reconnection can retry with the last known coordinate.
- A latest-request identifier protects published weather from superseded responses.
- The view includes an eight-second startup fallback when weather remains absent; the view model also has a ten-second request timer with different conditions.
- Delayed permission grant, slow first load, stale results and reconnection require device UAT. These are **test targets**, not verified outcomes.

## 3. Workflow B — Map exploration and interpretation

```mermaid
flowchart TD
    Map[Open map] --> Choose{Select another point}
    Choose -->|Search city| Search[Search result]
    Choose -->|Pan / zoom| Center[Settled map center]
    Search --> Query[Request weather and place classification]
    Center --> Query
    Query --> Geo{Geographic applicability}
    Geo -->|Ocean / Antarctic| NA[Not applicable]
    Geo -->|Unknown| Unknown[Show weather if available; estimate unavailable]
    Geo -->|Recognized land| Land[Show weather-based estimate if available]
    Land --> Catalog{Catalog match?}
    Catalog -->|Yes| Scoped[Show species records with geographic scope]
    Catalog -->|No| Missing[Explain missing records]
    NA --> Recenter[Recenter to device location]
    Unknown --> Recenter
    Scoped --> Recenter
    Missing --> Recenter
```

**Selection and timing**

- Search begins at **two trimmed characters**; search and map exploration use a **350 ms debounce**.
- A settled pan at least **500 m** from the previous point triggers a lookup.
- Search differentiates no results from a service failure; the implementation has distinct locality filters for iOS 17 and iOS 18+.
- Weather and geographic lookup resolve **independently**.
- Recenter restores the device's point when a local coordinate exists.

**Geographic state precedence**

1. Latitude at or below **−60°**, or a place classified as Antarctica (AQ) → **not applicable**.
2. Ocean without a land reference → **not applicable**.
3. Unclassified geography with usable weather → **weather shown; estimate unavailable**.
4. Recognized land with usable weather → **estimate available**, regardless of catalog coverage.
5. Weather failure → retry/error path unless an already-known inapplicable geographic state takes precedence.

The bundled catalog is consulted for a recognized land point. It may show a matched municipal, regional or national record, or an explicit **no records available** state. A catalog match is **not proof of presence at the selected point**.

## 4. Workflow C — Local alerts and prevention

**Alert trigger:** a successful **local** weather update, not an arbitrary map lookup.

```text
Local update → score is High? → app alerts enabled?
  → iOS notification permission granted?
  → high episode eligible and cooldown clear?
  → schedule one-shot local alert
```

- A lower reading ends the current in-memory high episode.
- A scheduled high episode does not repeatedly schedule on subsequent high updates.
- A later high episode remains subject to a persisted **30-minute interval** since the last successful schedule.
- An episode blocked by cooldown may become eligible on a later update; the cooldown does not itself schedule a future recheck.
- Turning off the preference clears the app's pending and delivered mosquito alerts.
- Physical-device checks are required to establish actual delivery and behavior across restart.

**Prevention flow:** the Home entry point opens guidance about bite prevention and standing water, with links to WHO source material. External-link behavior and both supported languages require validation.

## 5. Scoring rules

The score is deterministic for the supplied normalized weather inputs. The order of operations matters.

### Step 1 — Base band from temperature and humidity

Humidity boundaries shown below are inclusive unless a strict upper bound is stated. Unlisted combinations start at **Low**.

| Temperature (°C) | Medium base | High base |
| --- | --- | --- |
| 15 to below 20 | Humidity ≥75% | — |
| 20 to below 25 | 60% to below 70% | ≥70% |
| 25 through 32 | 55% to below 65% | ≥65% |
| Above 32 through 38 | ≥70% | — |
| Below 15 or above 38 | — | — |

### Step 2 — Rain adjustment

- **At least 10 mm** in the last hour: raise the score **one band**, capped at High.
- **From 3 mm to below 10 mm:** raise Low to Medium **only if humidity is at least 60%**.
- Otherwise, no rain increase.

### Step 3 — Wind adjustment (applied last)

- **At least 35 km/h:** force **Low**.
- **25 to below 35 km/h:** reduce one band, with Low as the floor.
- **15 to below 25 km/h:** reduce High to Medium only.
- Otherwise, no wind reduction.

**Acceptance fixture:** 25°C, 55% humidity, 10 mm rain, 35 km/h wind → Medium base → High after rain → **Low after wind** (AC-02B).

This model is a weather heuristic. No epidemiological or predictive-accuracy validation was available in the audit.

## 6. Data dependencies, transformations and fallbacks

| Source | Transformation | UI effect and failure behavior |
| --- | --- | --- |
| Core Location / MapKit | Device coordinate, city search or map center. Weather coordinates rounded to two decimals. Place classification resolved separately. | Denial blocks normal Home lookup; failed geocoding can yield unknown coverage; search can return no results or fail. |
| Audited Vercel proxy | GET with finite lat/lon validated against ±90 / ±180; rounded-coordinate cache key; metric weather request to OpenWeather. | Fresh cache under **5 min**; in-flight coalescing; eligible cached fallback under **15 min**; **8 s** upstream timeout; **50** new upstream requests/rolling minute/process. Without eligible cache, failure or throttling can return 502 or 429 respectively. |
| OpenWeather payload | °C and humidity % feed base score; last-hour rain in mm; wind m/s × **3.6** → km/h. Missing rain/wind default to zero; negative rain/wind clamped to zero. | Transport, non-2xx, empty body or decode failure produce unavailable data. An observation timestamp may differ from the last successful refresh time if cached data is reused. |
| Bundled species catalog | Geographic scope matching from placemark attributes; local source descriptions, optional photographs and citations. | Matched records show source/scope; no match shows missing-records state. Catalog availability does not determine the weather estimate. |
| Local preferences / notifications | Introduction completion, app alert preference and last successful alert time persisted; high episode held in memory. | iOS authorization checked before scheduling; restart and device delivery require UAT. |

**Deployment boundary:** a separate preview branch contains a shared Redis quota design. Its production deployment was not verified. The limits above describe the **audited local proxy**, not a confirmed live service-level guarantee.

## 7. Functional invariants and edge-case checklist

| Invariant | Example failure mode to prevent |
| --- | --- |
| Score uses weather, not species catalog presence | “No records” incorrectly forces Low or hides a valid land estimate |
| Ocean/Antarctic do not receive a normal score | Weather arrives first and briefly renders a misleading score |
| Latest selected map point owns its result | An earlier slow response overwrites a newer selection |
| Wind adjustment is applied after rain | A heavy-rain result stays High despite strong wind |
| Denial and service failures have recovery paths | Indefinite spinner or inaccessible retry |
| Map exploration does not schedule local alerts | High score at a searched city triggers a local alert |
| Cooldown survives a new episode | Repeated alert noise after a brief Low reading |
| Cached weather has a distinguishable observation time | Refresh UI implies a new observation when only cache was served |

## 8. Retrospective backlog and validation priority

| Priority (proposed) | Requirement | Primary verification |
| --- | --- | --- |
| P0 | FR-01 | Location denial, grant, retry and slow startup |
| P0 | FR-02 | Boundary fixtures and rain/wind precedence |
| P0 | FR-03 | Map selection, unknown/ocean/Antarctic states |
| P0 | FR-05 | Device alert eligibility, preference and cooldown |
| P0 | FR-07 | Payload validation, provider failure, cache and throttling |
| P1 | FR-04 | Catalog match, source scope and no-records state |
| P1 | FR-06 | Prevention content, links and languages |

Priorities are proposed for portfolio purposes. No original Jira tickets or executed UAT evidence is asserted.

**Next:** [QA scenarios, requirement traceability and release-readiness checklist](QA_TRACEABILITY.md).
