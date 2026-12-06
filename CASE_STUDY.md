# MosquitoRisk — Product Case Study

**An independently built iOS product: from a local weather-based mosquito activity estimate to broader geographic exploration.**

**Role:** Independent product creator and iOS developer — product scope, workflow design, implementation, functional validation planning and release preparation  
**Platform:** iOS (Swift / SwiftUI)  
**Product:** [MosquitoRisk on the App Store](https://apps.apple.com/us/app/mosquitorisk/id6751351628)  
**Documentation:** [Original product requirements document](README.md) · [2.0 requirements](docs/REQUIREMENTS_2_0.md) · [Functional analysis](docs/FUNCTIONAL_ANALYSIS.md) · [QA traceability](docs/QA_TRACEABILITY.md)

> **Evidence boundary.** MosquitoRisk is a published app. This case study describes the original Rosario experience and a separately audited **2.0 project implementation**. The audited working copy was configured as 2.0 build 2; the exact public distribution of that build was not established by the portfolio audit. Requirements and QA matrices linked here were reconstructed **retrospectively** from implementation and repository history, not presented as an original approved PRD or executed test report. No adoption, performance or business-impact metrics are claimed.

## 1. The problem

People planning time outdoors may have weather information but no simple way to interpret how temperature, humidity, rain and wind relate to conditions favorable for mosquito activity.

The initial product question was deliberately narrow:

**Can someone open an app and quickly understand what the current conditions suggest, without having to interpret several weather measurements themselves?**

The challenge was not to predict mosquito counts or disease transmission. It was to make a **weather-based heuristic** understandable, useful and appropriately qualified.

### Audience hypotheses

| Audience | Situation | Product need |
| --- | --- | --- |
| Local resident | Planning outdoor activity near home | Fast estimate with the factors behind it |
| Person checking another location | Considering a different city or destination | Search or map-based lookup with a clear way to return home |
| Prevention-minded reader | Looking for practical precautions | Guidance and optional, controlled alerts |

These audiences are inferred from the product's workflows. They were **not validated through documented interviews or measured user research**.

## 2. Product approach and first release

I built MosquitoRisk independently as a native iOS app. The original experience centered on **Rosario, Argentina**:

1. Request when-in-use location permission.
2. Retrieve weather for the current coordinates.
3. Translate temperature, humidity, recent rainfall and wind into a **Low / Medium / High** estimate.
4. Display the estimate **alongside the weather inputs**, rather than hiding the reasoning.
5. Offer a Rosario-focused map with parks and island zones, information about the estimate and optional local alerts.

This was an MVP built around a short path from opening the app to understanding conditions. The score is a rule-based estimate of **conditions favorable for mosquito activity**, not a measurement of mosquito presence, a disease-risk model or an epidemiologically validated prediction.

### A consequential scope decision: remove community reports

Early repository history included a user-reporting feature. Commit `908847b` records its removal and a refocus on the map. The historical change is documented; the following product rationale is **my retrospective interpretation**:

- Weather-based lookup could deliver value without first building a reporting community.
- Reports would introduce additional data quality, moderation and coverage questions.
- A simpler core flow reduced the number of dependencies for the initial product.

The trade-off was giving up a potential source of local observations in exchange for a more focused, immediately usable product. It is an example of **scope reduction**, not evidence of a formally measured prioritization exercise.

## 3. Evolving the product: the 2.0 implementation

A Rosario-specific experience was useful locally but limited exploration. The 2.0 project expands the workflow without changing what the underlying estimate can legitimately claim.

| Dimension | Earlier Rosario experience | Audited 2.0 implementation |
| --- | --- | --- |
| Geographic entry point | Local location and predefined park/island zones | Local location, city search and selectable map points |
| Navigation | City-focused risk map | Pan/zoom, point lookup and recenter to current location |
| Interpretation | Weather score and inputs | Score and inputs plus explicit applicability and unavailable states |
| Context | Local zones | Bundled species-record context with geographic scope and sources |
| Guidance | Risk explanation | Expanded prevention information and source links |
| Alerts | Local high-risk notifications | High-episode eligibility, opt-in preference and 30-minute cooldown |
| Reliability | Weather request and fallback paths | Additional request reuse, proxy controls and more explicit recovery cases |

### Decision 1 — Broaden access, not scientific claims

City search and map-point exploration make the product usable for more locations. But geographic coverage is not equivalent to validated accuracy everywhere.

The interface therefore distinguishes:

- **Recognized land:** weather may support a heuristic estimate.
- **Ocean or Antarctic point:** the estimate is **not applicable**.
- **Unclassified geography:** weather may still be shown, but the estimate is **unavailable**.
- **Missing species records:** a lack of catalog coverage is explained separately; it does not automatically suppress a weather estimate on recognized land.

The core product decision was to make uncertainty visible instead of displaying a confident-looking score in every situation.

### Decision 2 — Separate weather from species records

The bundled species catalog supplies contextual information with a stated geographic scope and source references. It is **not a live species-detection service**.

A record covering a country or region does not establish that a species is present at the exact map point. Conversely, an area without a catalog match does not prove that mosquitoes are absent.

Keeping the two data types independent avoids conflating a weather heuristic with historical or geographically scoped observation records. Bundling records also avoids a live catalog API dependency, at the cost of updates being tied to app releases.

### Decision 3 — Design for interruptions and provider limits

The audited implementation uses several controls with clear intended purposes:

- **350 ms debounce** for city search and settled map exploration.
- A map movement threshold of **500 m** before a new point lookup.
- Rounded-coordinate weather request reuse, in-flight request coalescing and a **5-minute fresh cache** in the local proxy.
- Eligible cached fallback data under **15 minutes**, an **8-second upstream timeout** and a **50-new-upstream-requests-per-rolling-minute, per-process** local limit.
- Local alerts gated by authorization, the app preference, a high episode and a persisted **30-minute cooldown**.

These are **implementation characteristics and design controls**, not measured latency improvements, cost savings or service-level results. A separate preview branch contains shared-quota work; its deployment was **not verified**.

## 4. Core user journeys

### Journey A — Check local conditions

```text
Open app
  → Introduction / location permission
  → Receive coordinates
  → Request weather
  → Show Low / Medium / High + temperature, humidity, rain and wind
  → Refresh, open map or read prevention guidance
```

**Alternative paths:** denied/restricted location offers iOS Settings; weather or connectivity failure offers recovery/retry; slow startup and reconnection need device-level validation.

### Journey B — Explore another place

```text
Open map
  → Search for city OR move map to another point
  → Resolve weather and geographic applicability independently
  → Show estimate / unavailable / not applicable
  → Optionally inspect geographically scoped species records
  → Recenter to current location
```

**Edge cases:** no search result versus service error; changing points quickly; weather arriving before geocoding; ocean/Antarctic coordinates; land with no catalog match.

### Journey C — Control high-condition alerts

```text
Successful local weather update
  → High-condition eligibility check
  → App preference + iOS permission + cooldown check
  → Schedule one eligible local alert
  → A lower reading ends the current in-memory high episode
```

Turning the preference off removes the app's pending and delivered mosquito alerts. This is **local notification behavior during eligible app updates**, not a claim of continuous background monitoring or server push.

See the [functional analysis](docs/FUNCTIONAL_ANALYSIS.md) for actors, detailed states and scoring precedence.

## 5. Turning behavior into requirements and acceptance criteria

For portfolio and interview use, I reconstructed the 2.0 scope into **seven functional requirements (FR-01–FR-07)** with user stories, acceptance criteria and traceability. This is a retrospective specification of the observed implementation.

| Requirement | Representative acceptance criterion | Validation scenario |
| --- | --- | --- |
| **FR-01 — Local estimate and recovery** | Given permission and usable weather, show estimate and four inputs; denial offers Settings and failed requests offer retry | QA-01 / QA-02 |
| **FR-02 — Consistent scoring** | At 25°C, 55% humidity, 10 mm rain and 35 km/h wind, show **Low** because wind is applied after rain | QA-03 / QA-04 |
| **FR-03 — Geographic exploration** | City selection or a settled map move of at least 500 m updates the point; ocean/Antarctic show not applicable | QA-05 / QA-06 |
| **FR-04 — Species context** | A recognized land point without catalog coverage shows a missing-records message, independently of weather | QA-07 |
| **FR-05 — Alert control** | One eligible alert per high episode, subject to permissions and cooldown; disabling alerts clears them | QA-08 / QA-09 |
| **FR-06 — Prevention** | The prevention entry point opens bite/standing-water guidance with source links | QA-10 |
| **FR-07 — Weather validity and availability** | Invalid input does not produce a new estimate; cache reuse and fallback follow the audited proxy rules | QA-11 / QA-12 |

**Why this matters:** a statement such as “the map handles missing data” becomes testable only when it specifies **which data is missing, what still displays and which state takes precedence**.

Detailed artifacts: [2.0 requirements](docs/REQUIREMENTS_2_0.md) · [business rules and flows](docs/FUNCTIONAL_ANALYSIS.md) · [QA matrix](docs/QA_TRACEABILITY.md).

## 6. QA thinking and release discipline

The audited app project contains XCTest **source** covering scoring boundaries, weather presentation and notification-policy rules. Source presence is not evidence that the tests passed.

I mapped the seven requirements to **12 documented QA scenarios**, including existing-test references and proposed UAT/integration checks. The highest-risk areas are:

1. Permission denial, delayed grant, offline/online transitions and recovery from slow or failed weather loads.
2. Threshold precedence and provider-unit conversion, especially rain followed by strong wind.
3. Rapid map changes, geographic classification and missing species-record states.
4. Notification eligibility across repeated highs, new episodes, cooldown, denied authorization and preference changes.
5. Cache TTL, throttling, upstream failures and stale-data behavior.
6. Language, prevention links and source attribution.

**Execution status:** no test-result bundle or completed device/integration UAT evidence was available for this audit. The matrix is a **validation plan and source-level traceability artifact**, not a claim of 12 passed tests.

The [release-readiness checklist](docs/QA_TRACEABILITY.md#6-release-readiness-checklist) specifies the evidence that should accompany a promoted build: app and proxy revisions, test results, supported OS/device coverage, known issues and distribution verification.

## 7. Delivery timeline and evidence boundaries

| Milestone | What the available evidence establishes |
| --- | --- |
| Initial project | A 1.0 project baseline and early reporting capability existed |
| Scope reduction | Commit `908847b` removed reporting and refocused the experience |
| 1.1.1 documentation | Local weather, Rosario parks/islands and notification flows were documented |
| 2.0 transition | Commits `3eb53c4` and `be5bb32` introduced prevention and broader map exploration |
| Audited 2.0 working copy | City search, expanded catalog, refined alert rules, localization and proxy controls were observed |
| Public distribution | App Store publication is independently visible; the exact 2.0 build and backend deployment were **not verified by the audit** |

This distinction is deliberate: **a source revision proves what was implemented in that revision; a release or deployment record proves what users actually received**.

## 8. Outcomes, limitations and what I learned

### Demonstrated outcomes

- Delivered an independent iOS app with a public App Store listing.
- Evolved a city-specific concept into a more general exploration workflow in the audited 2.0 project.
- Exposed uncertainty explicitly through distinct geographic and data-coverage states.
- Defined business rules, acceptance criteria and a traceable regression plan across UI, scoring, notifications and weather integration.
- Connected product choices to operating constraints: provider availability, cache reuse, interruption control and data interpretation.

### Not claimed

- Measured adoption, retention, engagement, cost reduction or performance improvement.
- Clinical, epidemiological or point-level mosquito-presence accuracy.
- Conducted user interviews, formal stakeholder approval or management of a delivery team.
- Executed UAT, passing test suites or a production rollout of every audited 2.0 feature.

### Lessons

**Keep the product promise narrower than the available evidence.** Geographic reach can expand without expanding scientific certainty. **Specify negative paths early.** Denied permissions, unknown geography and missing records are first-class product states, not incidental errors. **Treat delivery evidence separately.** Requirements, source code, executed tests and public distribution answer different questions.

## 9. What this demonstrates professionally

- **Business / Functional Analysis:** requirements decomposition, workflow mapping, rule precedence, edge cases and acceptance criteria.
- **Product Ownership:** MVP scope, feature trade-offs, prioritization and product evolution.
- **Product Operations:** dependency mapping, data-quality states, integration constraints and recovery paths.
- **Product Delivery:** increment tracking, QA traceability, regression planning and release-readiness evidence.

This is **independent product ownership and hands-on delivery**, not a claim of holding these corporate job titles.

---

### Explore the evidence

- [Try the published app](https://apps.apple.com/us/app/mosquitorisk/id6751351628)
- [Read the original historical PRD (1.1.1)](README.md)
- [Read the retrospective 2.0 requirements](docs/REQUIREMENTS_2_0.md)
- [Inspect workflows, scoring and data dependencies](docs/FUNCTIONAL_ANALYSIS.md)
- [Inspect QA scenarios and traceability](docs/QA_TRACEABILITY.md)

**Documentation basis:** the existing public 1.1.1 PRD; the independent product's audited 2.0 working copy and Git history; retrospective product, functional and QA documentation prepared from that audit. Private source code, credentials and unpublished screenshots are not included here.
