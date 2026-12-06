# MosquitoRisk 2.0 — Retrospective Product Requirements

**Status:** Portfolio artifact reconstructed after implementation, not the original planning PRD.  
**Product:** [MosquitoRisk](https://apps.apple.com/us/app/mosquitorisk/id6751351628)  
**Related:** [Case study](../CASE_STUDY.md) · [Historical 1.1.1 PRD](../README.md) · [Functional analysis](FUNCTIONAL_ANALYSIS.md) · [QA traceability](QA_TRACEABILITY.md)

## 1. Evidence and scope

This document translates the **audited 2.0 working copy**, available repository history and earlier product documentation into a structured functional baseline. It describes **observed source-level behavior** and **proposed acceptance checks**. It does not imply that these requirements were approved before development, that all tests were executed or that the exact audited build reached the public App Store.

MosquitoRisk estimates how favorable current weather conditions are for mosquito activity. It combines a weather-based **Low / Medium / High** label with temperature, humidity, rain and wind. It does **not** measure mosquito presence or predict disease transmission.

### Audience hypotheses

| Audience | User need | Basis |
| --- | --- | --- |
| Local resident | Interpret conditions near the device before going outdoors | Location-first Home workflow |
| Traveler / map explorer | Check another city or map point | City search, map exploration and recenter |
| Prevention-minded reader | Access precautions and control interruptions | Prevention guide and alert preference |

These are product hypotheses inferred from implemented flows, not validated personas from documented user interviews.

## 2. Product objectives

1. Show an understandable local estimate and the weather inputs behind it.
2. Extend exploration beyond Rosario while making geographic applicability explicit.
3. Keep species observation records **separate** from weather estimates and explain record coverage.
4. Provide practical prevention information and opt-in local alerts.
5. Handle permission, network, provider and data-coverage failures predictably.

## 3. Functional requirements

| ID | User story | Acceptance criteria | QA |
| --- | --- | --- | --- |
| **FR-01** Local estimate and recovery | **US-01:** As a local reader, I want my current estimate and a recovery path so I can check conditions near me. | **AC-01A:** Given location access and usable weather, Home shows the estimate and four inputs. **AC-01B:** Denied/restricted access offers Settings. Failed weather offers retry; successful recovery shows weather. | QA-01, QA-02 |
| **FR-02** Weather scoring | **US-02:** As a reader, I want consistent scoring so I can interpret the weather inputs. | **AC-02A:** 25°C, 65% humidity, no rain, no wind → High. **AC-02B:** Apply rain before wind: 25°C, 55% humidity, 10 mm rain, 35 km/h wind → Low. | QA-03, QA-04 |
| **FR-03** Point exploration | **US-03:** As an explorer, I want to select a map point or city so I can check another area. | **AC-03A:** A selected city or a settled map movement of at least 500 m requests that point; recenter restores local weather when available. **AC-03B:** Ocean/Antarctic → not applicable; unclassified geography with weather → weather visible, estimate unavailable. | QA-05, QA-06 |
| **FR-04** Species context | **US-04:** As an explorer, I want sourced records so I understand what observations exist for the area. | **AC-04A:** Matched land records show species information, scope and source. **AC-04B:** No catalog match on land → missing-records message; weather estimate remains independent. | QA-07 |
| **FR-05** Alert control | **US-05:** As a reader, I want eligible high alerts and an off switch so I can control interruptions. | **AC-05A:** With enabled preference, authorization, eligible local high episode and clear cooldown, schedule one alert. A new episode may qualify at 30 minutes. **AC-05B:** Disabling the preference removes app risk alerts; denied system permission prevents new scheduling. | QA-08, QA-09 |
| **FR-06** Prevention | **US-06:** As a reader, I want prevention information so I can take practical precautions. | **AC-06A:** Home prevention entry opens guidance about bites and standing water with WHO links. | QA-10 |
| **FR-07** Weather validity and availability | **US-07:** As a reader, I want usable weather and meaningful failure states. | **AC-07A:** Metric provider payloads yield converted wind and safe defaults for missing rain/wind. Invalid coordinates or undecodable payloads do not yield a new estimate. **AC-07B:** Audited local proxy reuses fresh or in-flight results for matching rounded coordinates; eligible cache backs up upstream failure or process throttling. | QA-11, QA-12 |

Detailed rules and flows: [Functional analysis](FUNCTIONAL_ANALYSIS.md). Complete mapping: [QA traceability](QA_TRACEABILITY.md).

## 4. Primary journeys

### Local check

`Open → first-run introduction → location permission → weather fetch → estimate and four inputs → refresh / map / prevention`.

**Alternatives:** denied or restricted location → Settings; failed request or offline → fallback and retry; reconnection with saved coordinate → retry.

### Explore another place

`Open map → search city or move map → fetch weather and classify geography → show applicable / unavailable / not applicable state → optional species sheet → recenter`.

**Alternatives:** no search results, search-service error, rapidly changing map points, unknown geography, ocean, Antarctic, recognized land without species records, weather failure.

### Control alerts

`Successful local weather update → check high episode → check app preference and system authorization → check cooldown → schedule one eligible local alert`.

A lower reading resets the in-memory episode. A cooldown does not imply a scheduled future background recheck.

## 5. Business rules and precedence

### Weather scoring

1. Derive a base band from temperature and humidity.
2. Apply **recent rainfall** adjustment.
3. Apply **wind** adjustment **last**; wind of at least 35 km/h forces Low.

The exact threshold table and boundary examples are in [Functional analysis](FUNCTIONAL_ANALYSIS.md#5-scoring-rules).

### Geographic interpretation

- Latitude at or below −60° or a place marked Antarctic → not applicable.
- Ocean without recognized land reference → not applicable.
- Unclassified geography with weather → weather visible, estimate unavailable.
- Recognized land → estimate can be shown if weather is available, independent of catalog coverage.

### Species records

Bundled species records are selected by documented geographic scope. A country- or region-level record is **context**, not point-level confirmation. Missing records mean **no catalog match**, not absence of mosquitoes.

### Alerts

Eligibility is limited to successful local weather updates with an eligible coordinate, enabled app preference, granted iOS authorization, a high episode and a persisted 30-minute cooldown. Map exploration alone does not establish alert eligibility.

## 6. Dependencies and non-functional considerations

| Area | Audited implementation / acceptance concern |
| --- | --- |
| iOS | App target configured for iOS 17.6+. Spanish/English assets exist; language behavior requires execution checks. |
| Weather | Server-side proxy to OpenWeather; metric provider data; wind converted to km/h; missing rain/wind handled. |
| Location and search | Apple location/geocoding/search services; 350 ms search/exploration debounce; 500 m map movement threshold. |
| Reliability | Local proxy: fresh cache under 5 min, stale eligible fallback under 15 min, in-flight coalescing, 8 s upstream timeout, 50 new upstream requests/rolling minute/process. |
| Notification quality | High episode suppression and 30 min cooldown; device-level permission and delivery validation needed. |
| Data integrity | Weather applicability and species-record coverage are independent. |
| Privacy and trust | Avoid asserting precise mosquito presence, disease risk or predictive validation. |

A separate preview branch contains a shared Redis quota design; **production deployment of that mode is not established by this document**. The listed timings and limits are code/configuration observations, not measured SLAs.

## 7. Prioritization and follow-up

**Proposed retrospective regression priority:**

- **P0:** FR-01 local recovery, FR-02 scoring, FR-03 geographic applicability, FR-05 alert control, FR-07 provider validity and fallback.
- **P1:** FR-04 species context and FR-06 prevention guidance.

These priorities are **proposed portfolio analysis**, not historical Jira tickets or sprint commitments.

**Suggested release verification:** capture the app/build SHA, backend revision, XCTest results, device-based permission and notification checks, map/geography UAT, provider-failure fixtures, language/source review and distribution evidence.

## 8. Explicitly out of scope

- Crowdsourced reporting and moderation.
- Confirmed mosquito detection or epidemiological forecasting.
- Guaranteed background monitoring or push notifications.
- Unverified analytics, adoption metrics or cost savings.
- A claim that every audited 2.0 behavior is live in the public build.

---

**Evidence basis:** audited 2.0 working copy, historical repository milestones, original public 1.1.1 PRD and retrospective product documentation. The private application source and test artifacts are not published in this documentation repository.
